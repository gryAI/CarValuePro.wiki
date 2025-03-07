# Welcome to the CarValuePro Wiki Page!
> Insert project intro here

### Part 1: Data Pipeline
1. Project Setup 
   - Create GitHub Repo
   - Clone repo in the local directory
      > _Add wiki page here with the ff details:_ <br>
        _Command line scripts to clone repo from github website_
   - Create and activate a virtual environment in the project repo
      > _Add wiki page here with the ff details:_ <br>
      > _Command line scripts to create a virtual environment_ <br>
        _Command line script to add a PYTHONPATH in the virtual environment to easily manage and import user-defined modules_ <br>
           
      - Add this at the end of the Script/activate file: `export PYTHONPATH="C:/Users/GRACE ESTRADA/OneDrive/Desktop/CarValuePro/CarValueProRepo/src"`
   - Setup PostgreSQL Database in Render
      > _Add wiki page here with the ff details:_ <br>
      > _Step by step guide to create a PostgreSQL Database instance in Render_ <br>
      > _Step by step guide to connect the deployed database instance to a local installation of pgAdmin4_ <br>

2. Create the ETL Pipeline
   - Extraction: Web Scraping using Selenium 
      > _Add wiki page here with the ff details:_ <br>
      > _Data extracted_ <br>
      > _Entry and exit point for full and incremental extraction_ <br>
   - Transformation: Transform and cleanse the extracted data in an analysis-ready format
      > _Add wiki page here with the ff details:_ <br>
      > _Data cleansing and transformation applied_ <br>
   - Load: Load the data in the staging (after extraction) table and production (after transformation) table
      > _Add wiki page here with the ff details:_ <br>
      > _Loading logic for full and incremental processing_ <br>
   - Orchestrator
      > _Add wiki page here with the ff details:_ <br>
      > _Logic for Python Scheduler_ <br>

3. Dockerize the Pipeline
   - Create the DockerFile
   - Build a Docker image from the DockerFile
   - Run a container from the built image to execute the pipeline
   - Push the image to DockerHub

4. Deploy the Pipeline
      > _Add wiki page here with a step-by-step guide to deployment_ <br>
   - Pipeline is deployed as a `Background Worker` in Render
   - It automatically runs the pipeline at a scheduled date specified directly on the code
   - To run the full pipeline, go to SSH and run `python scripts/run_full_pipeline.py` 
***

 
### Part 2: Model Development