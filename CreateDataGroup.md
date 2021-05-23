Data Groups represent either a standardized set of demographic data or a Test Instrument. The data in any study can be represented with a combination combination of one or more data groups. 

You'll need at least one instrument and one set of demographic data to move forward. If the data groups already exist from a separate study, you're in good shape. If not, you'll need to create the data groups. Below is how you'll create a datagroup using a SQL Editor such as MYSQL Workbench:

# Parameters
* DataGroupType: This will be one of the following text values:
    * 'Demographic'
    * 'Test Instrument'
* Name: The unique name you want to give your datagroup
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