DockerFile
```
FROM apache/airflow:2.6.3-python3.9

ENV AIRFLOW_HOME=/opt/airflow

COPY ./CarValueProRepo/ $AIRFLOW_HOME/
COPY ./CarValueProRepo/requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN mkdir -p $AIRFLOW_HOME/dags \
    && cp -r $AIRFLOW_HOME/src/data_pipeline/airflow/dags/* $AIRFLOW_HOME/dags/

EXPOSE 8080

CMD ["bash", "-c", "airflow db init && airflow scheduler & airflow webserver"]

```

Basic Python DAG
```
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta
from data_pipeline.orchestrator import run_pipeline  # Assuming your orchestrator is imported from the appropriate path
import os
from dotenv import load_dotenv

# Load environment variables
load_dotenv()

# Define default arguments for the DAG
default_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'start_date': datetime(2023, 9, 18),  # Update with the appropriate start date
    'email_on_failure': False,
    'email_on_retry': False,
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

# Define the Airflow DAG
with DAG(
    'car_value_pipeline',
    default_args=default_args,
    description='Run the car value pipeline',
    schedule_interval=timedelta(days=1),  # Adjust as needed
    catchup=False,
) as dag:

    # Define the task to run the existing pipeline
    run_pipeline_task = PythonOperator(
        task_id='run_pipeline',
        python_callable=run_pipeline,
        op_kwargs={
            'entrypoint': os.getenv("CHROMEBROWSER_URL_ENTRY"),
            'is_incremental': True,
            'to_skip': 500,
        },
    )

    # Define the DAG structure (in this case, just one task)
    run_pipeline_task

```


Advanced Python DAG
```
from airflow import DAG
from airflow.operators.python import PythonOperator
from datetime import datetime, timedelta
import os
from dotenv import load_dotenv
from data_pipeline.extract import extract
from data_pipeline.transform import transform
from data_pipeline.load import extract_to_staging, transform_to_prod


# Load environment variables
load_dotenv()

# Define default arguments for the DAG
default_args = {
    'owner': 'airflow',
    'depends_on_past': False,
    'start_date': datetime(2024, 1, 1),  # Adjust to your desired start date
    'email_on_failure': False,
    'email_on_retry': False,
    'retries': 1,
    'retry_delay': timedelta(minutes=5),
}

# Define the Airflow DAG
with DAG(
    'car_value_pipeline',
    default_args=default_args,
    description='Run the car value pipeline',
    schedule_interval=timedelta(days=1),  # Adjust as needed
    catchup=False,
) as dag:

    # Define tasks
    extract_task = PythonOperator(
        task_id='extract',
        python_callable=extract,
        op_kwargs={
            'entrypoint': os.getenv("CHROMEBROWSER_URL_ENTRY"),
            'is_incremental': True,
            'to_skip': 500,
        },
    )

    load_staging_task = PythonOperator(
        task_id='load_staging',
        python_callable=load_staging_task,
        op_kwargs={
            'data': '{{ task_instance.xcom_pull(task_ids="extract") }}',  # Pull data from extract task
            'ui_DB_NAME_STG': "staging",
            'ui_TBL_NAME_STG': 'raw_incremental_load',
            'is_incremental': True,
        },
    )

    transform_task = PythonOperator(
        task_id='transform',
        python_callable=transform_task,
        op_kwargs={
            'ui_DB_NAME_STG': "staging",
            'ui_TBL_NAME_STG': 'raw_incremental_load',
            'is_incremental': True,
        },
    )

    load_prod_task = PythonOperator(
        task_id='load_prod',
        python_callable=load_prod_task,
        op_kwargs={
            'data': '{{ task_instance.xcom_pull(task_ids="transform") }}',  # Pull data from transform task
            'ui_DB_NAME_PRD': "production",
            'ui_TBL_NAME_PRD': 'vehicle_data_prd',
            'is_incremental': True,
        },
    )

    # Set task dependencies
    extract_task >> load_staging_task >> transform_task >> load_prod_task
```