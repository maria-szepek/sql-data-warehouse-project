# sql-data-warehouse-project
Building a modern data warehouse with SQL Server, including ETL processes, data modeling, and data analytics.
# welcome message and what the project is about 
# .... min 1:06 in https://www.youtube.com/watch?v=9GVqKuTVANE


# raw data directory created locally: 

'''
# Create the directory
sudo mkdir -p /srv/mssql/datasets

# Assign ownership to Maria and group to mssql
sudo chown -R maria:mssql /srv/mssql

# Grant the owner full access and everyone else read access
sudo chmod -R 755 /srv/mssql

mv .../01_datasets/* \
    /srv/mssql/datasets/de_engineering_project/

# Test 
sudo -u mssql head /srv/mssql/datasets/de_engineering_project/source_crm/cust_info.csv
'''
