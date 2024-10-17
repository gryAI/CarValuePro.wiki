# Welcome to the CarValuePro Wiki Page!

### Please refer to the outline below and the corresponding links for more details:
1. Project Setup 
   - Create GitHub Repo
   - Clone repo in the local directory
      > _Add wiki page here with the ff details:_ <br>
        _Command line scripts to clone repo from github website_
   - Create and activate a virtual environment in the project repo
      > _Add wiki page here with the ff details:_ <br>
      > _Command line scripts to create a virtual environment_ <br>
        _Command line script to add a PYTHONPATH in the virtual environment to easily manage and import user-defined modules_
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

3. [NOT YET IMPLEMENTED] Create an Airflow Pipeline

4. [NOT YET IMPLEMENTED] Deploy in Docker
5. Alternative to 3 and 4 -- Deployed in Render using a Cron Service. 1 Cron Service For each pipeline (incremental and full)

5. Deploy Docker in Render

 
