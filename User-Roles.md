# Role: ViewStudyData
**Description:**
* This role is able to view study data in statistical programs using ODBC (e.g. SPSS, STADA)
* This role can run view-only queries on study data using a database management tool (e.g. DBeaver, MySQL Workbench)
* This role can run queries on structural data (e.g. to determine how study data should be structured in Excel/CSV files prior to ingestion to the CNL database.

**Purpose:**
* To execute ODBC queries from within statistical programs for data analysis
* to run the neceessary queries to determine how data files should be formatted for Excel/CSV submission

**Recommendations:**
* This is the base level permission for the system
* Anyone with a legitimate need to access the CNL database data should be granted this role
* If the need to submit data or administer accounts is later deemed necessary, assign one of the other roles below

# Role: InsertStudyData
**Description:**
* This role has all of the permissions granted to the roles above
* This role also permits a user to run a procedure that enables ingesting Excel/CSV files
* This role grants access to diagnostic data related to running the ingestion procedure (e.g. ingestion audit logs)

**Purpose:**
* Perform all tasks from the roles above
* Run the procedure that ingests/inserts study data from Excel/CSV files
* Complete diagnostic tasks related to 

**Recommendations:**
* Assign to anyone who needs to insert data to the CNL databgase
* You may be tempted to grant everyone this access but I would urge caution here and suggest the following criteria:
    * Users with this role should have a mid-to-long term association with the lab
    * They should also have used the ViewStudyData role effectively for a significant period of time (say one semester) to demonstrate an understanding of both how the database works and the need for preserving data integrity.

# Role: AdministerStudyStructure
**Description:**
* This role has all of the permissions granted to the roles above
* This role has (nearly) all administrator rights. 
* This role is also capable of performing all tasks that the other roles can perform

**Purpose:**
* create/modify study structures/definitions
* perform light administrative tassks, such as resetting passwords
* correct problems with study data when errors are found

**Recommendations:**
* Assign to system administrators.
* I recommend 2 or 3 at the most with this access level.
* This should be restricted to key stakeholders for the lab (e.g. marsha, jen, and tony)