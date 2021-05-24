Data items represent the demographic or test instrument questions for a given study. There are different procedures for entering data items depending on the primitive data type of the values you want to collect. They are:
* CreateDataItemBit
* CreateDataItemDate
* CreateDataItemDecimal
* CreateDataItemInteger
* CreateDataItemText

You can create new DataItems using a SQL Editor such as MYSQL Workbench as documented below:

# Common Parameters
The following parameters are common to all CreateDataItem... procedures:

* **DataGroupName:** the name of the data group that this item belongs to (e.g. 'GAD-7')
* **DataItemName:** the name of the data item is question or category of information that's being asked.
* **Ordinal:** The position within the group that this data item appears for sorting purposes. Note that this value must be at least one and cannot exceed the total number of items currently in the list +1. The +1 accounts for the fact that we're creating a new item and count+1 will put the item at the end of the list.
* **AllowNulls:** indicates whether you wish to allow null responses for this data item. The default value is 1.
    * 1 = allow nulls
    * 0 = do NOT allow nulls. this makes the data item a required field

# CreateDataItemBit

## Parameters
_No additional parameters_

## Example Procedure Call
`CALL CreateDataItemBit(@DataItemGroupName, 'I participated in post-residency treatment through outpatient counseling', 1, 1);`

# CreateDataItemDate

## Parameters
* **MinDate:** Sets the minimum acceptable date value for the dataitem
* **MaxDate:** Sets the maximum acceptable date value for the dataitem

## Example Procedure Call
`CALL CreateDataItemDate(@DataItemGroupName, 'Response Date', 1, 1, '2000-01-01 00:00:00', null);`

# CreateDataItemDecimal

## Parameters
* **Precision:** This is the total number of significant digits that can be represented by the data item
* **Scale:** The number of places after the decimal point that will be represented by the data item
* **IsCalculated:** indicates whether the value is calculated.
    * 1 = a calculated value
    * 0 = NOT a calculated value

## Example Procedure Call
`CALL CreateDataItemDecimal(@DataItemGroupName, 'Average Ethanol level in Residency (%)', 1, 1, 5, 3, 1);`

# CreateDataItemInteger

## Parameters
* **IsCalculated:** indicates whether the value is calculated.
    * 1 = a calculated value
    * 0 = NOT a calculated value
* **MinValue:** the minimum accepted value.
* **MaxValue:** the maximum accepted value.

## Example Procedure Call
`CALL CreateDataItemInteger(@DataItemGroupName, 'Worrying too much about different things', 3, 1, 0, 0, 3);`

# CreateDataItemText

## Parameters
* **MaxLength:** the maximum number of text characters you are willing to accept for this data item
* **AllowTruncation:** If true, responses that exceed max length will be truncated and still be submitted. If false, an error will be returned and the response will not be submitted.
    * 1 = Allow Truncation
    * 0 = Do NOT Allow Truncation

## Example Procedure Call
`CALL `CreateDataItemText`(@DataItemGroupName, 'List any withdrawal symptoms you experienced post residential treatment', 1, 1, 2000, 1);`

# Example Results
|DataItemId|DataItemTypeId|DataGroupId|Text|Ordinal|AllowNulls|MinDate|MaxDate|Precision|Scale|IsCalculated|MinValue|MaxValue|MaxLength|AllowTruncation|
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
|135|2|6|Feeling nervous, anxious or on edge|1|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|
|136|2|6|Not being able to stop or control worrying|2|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|
|141|2|6|Worrying too much about different things|3|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|
|137|2|6|Trouble relaxing|4|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|
|138|2|6|Being so restless that it is hard to sit still|5|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|
|139|2|6|Becoming easily annoyed or irritable|6|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|
|140|2|6|Feeling afraid as if something awful might happen|7|1|NULL|NULL|NULL|NULL|0|0|3|NULL|NULL|

# Example Errors
`CALL CreateDataItemInteger(@DataItemGroupName, 'ordinal too high', 4, 1, 0, 0, 3);`
|errornumber|returnedsqlstate|message|
|-|-|-|
|1644|45000|The ordinal value for a new data item cannot exceed the total number of dataitems in the datagroup.|

`CALL CreateDataItemInteger(@DataItemGroupName, 'ordinal too low', 0, 1, 0, 0, 3);`
|errornumber|returnedsqlstate|message|
|-|-|-|
|1644|45000|The ordinal value for a new item must be >= 1.|

`CALL CreateDataItemInteger('==INVALID_DATA_ITEM_GROUP_NAME==', '==INVALID_DATA_ITEM_NAME==', null, 1, 0, 0, 3);`
|errornumber|returnedsqlstate|message|
|-|-|-|
|1048|23000|Column 'DataGroupId' cannot be null|
