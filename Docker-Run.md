Build
- `docker build --no-cache -t data_pipeline:v1.15 -f data_pipeline.dockerfile .` <br>

Run
- `docker run --name data_pipeline_container_v1.14 data_pipeline:v1.14`

Tag
- `docker tag data_pipeline:v1.14 gryai/data_pipeline:v1.14`

Push
- `docker push gryai/data_pipeline:v1.14`