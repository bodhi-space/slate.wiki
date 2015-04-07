# README #


### What is this repository for? ###

* This code is to integrate data from the RDS Databases to Bodhi API.
* Version 0.2.0 is ready for importing data and the part 2 update/insert/delete changes from MS SQL CDC

### How do I get set up? ###

* running job_start in vertx runs all scripts.  Alternately, you can run the scripts from job_import.py and job_import_cdc.py
* the _config file can be modified to change the server or logging
* Dependencies: Python 2.7.5, datetime, sqlite3, requests, json, pymssql, pickle, and freeTDS
* In order to access the RDS database, it will be required to VPN into the atl-secure domain_

### File Documentation
* __cookiedump Automatically generated pickle to store session.

* __dbLSNStore.db Automatically generated SQLite database to store "bookmark" information regarding latest records processed.  This will probably have to be reworked as we convert the process to multiple threads. It might be better to log any failures to be revisited after completion of the data migration process.

* _config.py - Global configuration variable storage.

* _tools.py - Global functions used to interact with database, sessions, or string manipulation.

* _tools_<bodhi_data_type>.py - Files named starting with "_tools_" contain the customizable static methods used in conjunction with the job_import.py and job_import_cdc.py scripts to perform the CRUD methods related to the bodhi_data_type for which the file is named.  For example, "_tools_employee.py contains the static methods to do insert/update/delete functions into the "Employee" Bodhi data type.  In the filename, the Bodhi data type name needs to be lower case in order to be found by the job_import script.

* _tools_employee.py - CRUD methods for Bodhi data type "Employee"

* _tools_salesitem.py - CRUD methods for Bodhi data type "SalesItem".  The process contains a subset for adding discounts related to specific "SalesItem" records.

* _tools_salestransaction.py - CRUD methods for Bodhi data type "SalesTransaction".  The process contains a subset for adding discounts and tender information related to specific "SalesTransaction" records.

* _tools_store.py - CRUD methods for Bodhi data type "Store"

* bodhi_<bodhi_data_type>.py - Files named starting with "bodhi_" contain the customizable methods used to convert the RDS XML data to dictionaries mapped to the Bodhi data type for which the file is named.  For example, "bodhi_employee.py" contains the methods to build the dictionary used for the insert/update for the "Employee" Bodhi data type.  In the filename, the Bodhi data type name needs to be lower case in order to be found by the job_import script.

* bodhi_employee.py - Mapping data from RDS.cashiers table to Bodhi.Employee

* bodhi_salesitem.py - Mapping data from RDS.TransactionSaleItem to Bodhi.SalesItem

* bodhi_salesitem_discounts.py - Mapping data from RDS.TransactionDiscount to subset of Bodhi.SalesItem

* bodhi_salestransaction.py - Mapping data from RDS.TransactionSale to Bodhi.SalesTransaction

* bodhi_salestransaction_discount.py - Mapping data from RDS.TransactionDiscount to subset of Bodhi.SalesTransaction

* bodhi_salestransaction_tendered.py - Mapping data from RDS.TransactionTender to subset of Bodhi.SalesTransaction

* bodhi_store.py - Mapping data from RDS.Store to Bodhi.Store

* job_import.py - This file contains methods which use functional programming to reference the proper "_tools_<bodhi_data_type>.py" and "rds_<RDS_Table>.py" files for processing.  Usage is to call "start(<rds_table_name>, <bodhi_datatype>).  Using the passed parameters, the methods find the related files to use to process the script.  For example, calling start("cashiers", "employee") will make the call to the rds_cashiers.py file querying the RDS.Cashiers table for the number of rows specified in the config file (returning XML data) greater than the value of the last id processed (saved in SQLite DB).  This XML data is then passed into the methods in the _tools_employee.py file for conversion to JSON and post to the Bodhi API for the Employee datatype.

* job_import_cdc.py - This file is the job for handling the CDC updates to the RDS database, and is the second part of the overall process to be run once we have imported all the initial data.  The file contains methods which use functional programming to reference the proper "_tools_<bodhi_data_type>.py" and "rds_<RDS_Table>.py" files for processing.  Usage is to call "start(<rds_table_name>, <bodhi_datatype>).  Using the passed parameters, the methods find the related files to use to process the script.  For example, calling start("cashiers", "employee") will make the call to the rds_cashiers.py file querying the RDS.Cashiers CDC (returning XML data) for the rows greater than the value of the last LSN processed (saved in SQLite DB).  This XML data is then passed into the methods in the _tools_employee.py file for conversion to JSON and post to the Bodhi API update (based on external id) for the Employee datatype.

* job_start.py - This is a file set up for vert.x to run the job_import processes.

* rds_<rds_table>.py - The rds_ files contain methods to query the RDS database returning XML to use for data integration.  These files are called as part of the job_import processes.  For example, rds_cashiers.py queries the RDS.cashiers table.

* rds_cashiers.py - The queries for selecting records from the RDS.Cashiers table as well as the RDS.cdc.fn_get_net_changes_dbo_Cashiers CDC records.  Called as part of the job_import.py and job_import_cdc.py process.

* rds_store.py - The queries for selecting records from the RDS.Store table as well as the RDS.cdc.fn_get_net_changes_dbo_Store CDC records.  Called as part of the job_import.py and job_import_cdc.py process.

* rds_transactiondiscount.py - The queries for selecting records from the RDS.TransactionDiscount table as well as the RDS.cdc.fn_get_net_changes_dbo_TransactionDiscount CDC records.  Called as part of the job_import.py and job_import_cdc.py process.

* rds_transactionsale.py - The queries for selecting records from the RDS.TransactionSale table as well as the RDS.cdc.fn_get_net_changes_dbo_TransactionSale CDC records.  Called as part of the job_import.py and job_import_cdc.py process.

* rds_transactionsaleitem.py - The queries for selecting records from the RDS.TransactionSaleItem table as well as the RDS.cdc.fn_get_net_changes_dbo_TransactionSaleItem CDC records.  Called as part of the job_import.py and job_import_cdc.py process.

* rds_transactiontender.py - The queries for selecting records from the RDS.TransactionTender table as well as the RDS.cdc.fn_get_net_changes_dbo_TransactionTender CDC records.  Called as part of the job_import.py and job_import_cdc.py process.

### Contribution guidelines ###

* I am open to any suggestions, but I would prefer that you speak with me before changing any code.

### Who do I talk to? ###

* Developed by Scott Bowers.  Managed by Brian Gaffney