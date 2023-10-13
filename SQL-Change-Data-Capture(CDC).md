1. Overview
   1. CDC keeps changes of transactions Tables
   2. CDC will be enabled at the DB level. Which will create a couple of system table prefixes cdc.
   3. After that CDC will be enabled at Table level. It will create tablename_CT table to tracket the change. This SP takes a couple inputs like table name, column which requires CDC etc.
   4. You can verify and Sys DB as well as Tables the flag related to CDC.
   5. For SQL server, which has SQL server agent takes care of syncing this information for the table.
   6. It has built-in functions to read those CDC tables 
   