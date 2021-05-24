Data Groups represent either a standardized set of demographic data or a Test Instrument. The data in any study can be represented with a combination combination of one or more data groups. You'll need at least one instrument or one set of demographic data to get started. If you have already created the data groups you need when setting up a previous study, you're in good shape. If not, you'll need to create the data groups.

You can create new DataGroups using a SQL Editor such as MYSQL Workbench as documented below:

# Parameters
* **DataGroupType:** This will be one of the following text values:
    * 'Demographic'
    * 'Test Instrument'
* **Name:** The unique name you want to give your datagroup
# Example Procedure Call
`Call CreateDataGroup('Demographic', 'TEST Education');`
# Example Results
|DataGroupType|Name|
|-|-|
|Demographic|TEST Education|
# Example Errors
|errornumber|returnedsqlstate|message|
|-|-|-|
|1062|23000|Duplicate entry 'TEST Education' for key 'datagroup.datagroup_un'|

|errornumber|returnedsqlstate|message|
|-|-|-|
|1048|23000|Column 'DataGroupTypeId' cannot be null|