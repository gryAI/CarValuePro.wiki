# Welcome to the CarValuePro wiki!

## Steps to create this project:
1. Project Setup 
   - Create GitHub Repo
   - Clone repo in the local directory
   - Create a virtual environment in the project repo
   - Setup PostgreSQL Database in Render

2. Create the ETL Pipeline
   - Extraction: Web Scraping using Selenium 
   - Transformation: Transform and cleanse the extracted data in an analysis-ready format
   - Load: Load the data in the staging (after extraction) table and production (after transformation) table

3. [NOT YET IMPLEMENTED] Create an Airflow Pipeline

4. [NOT YET IMPLEMENTED] Deploy in Docker
5. Alternative to 3 and 4 -- Deployed in Render using a Cron Service. 1 Cron Service For each pipeline (incremental and full)

5. Deploy Docker in Render

 
