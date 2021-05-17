# == NOTE: this document is in process ==

# Step 1: Create and/or Select Your Data Groups
At the time of this writing, Data Groups represent either a standardized set of demographic data or a Test Instrument. The data in any study can be represented with a combination combination of one or more data groups. 

Presumably you'll need at least one instrument and one set of demographic data to move forward. If the data groups already exist from a separate study, you're in good shape. If not, you'll need to create the data groups. Below is how you do that along with my recommendations that should allow maximum overlap of data structures between studies.
## Test Instruments
### Defining The Data Group

Test instruments are pretty straightforward as the structure of the instruments are defined by the provider. For purposes of this document, we'll use the [freely available GAD-7](https://www.phqscreeners.com/select-screener). To start the process, here's how we create the data group for it:
```
insert into `datagroup`(DataGroupTypeId, Name) 
	values ((SELECT DataGroupTypeId FROM cnldev.datagrouptype where name = 'Test Instrument'), 'GAD-7');
```
Note that the value assigned to DataGroupTypeId is a SELECT statement from the datagrouptype table. This avoids hardcoding any identifiers that may be different between development and production databases or if the values change due to having to drop and re-create the table.
### Defining Data Items
Since this instrument has seven items on it. Each is represented by an integer value with a range of 0-3. To represent the data items in the database, you'll need to know what data types are available to you:
```
SELECT DataItemTypeId, Name, Description FROM cnldev.dataitemtype;
```
|DataItemTypeId|Name|Description|
|--------------|----|-----------|
|1|text|free-form text that contains max 65K characters|
|2|int|whole numbers|
|3|decimal|fixed decimal point numbers that require precision (i.e. total significant digits - max 65) and scale (i.e. significant digits to right of decimal point - max 30)|
|4|bit|an on/off flag. 1=TRUE and 2=FALSE|
|5|date|a date datatype that does not include time data|
*Results from SELECT ... FROM dataitemtype*

Now we can insert our first item into the DataItems table for the GAD-7. I'll spread this out vertically to make it easier to read but normally I'd make each of these a one or possibly two line query:
```
INSERT INTO cnldev.dataitem (
	DataItemTypeId
	,DataGroupId
	,`Text`
	,Ordinal
	
	,`Precision`
	,`Scale`
	
	,`MinValue`
	,`MaxValue`
	
	,MaxLength
	,AllowTruncation
	
	,MinDate
	,MaxDate
	
	,AllowNulls
	,IsCalculated) 
values(
	(select DataItemTypeId from cnldev.dataitemtype where name = 'int')
	,(select DataGroupId from cnldev.datagroup where name = 'GAD-7')
	,'Feeling nervous, anxious or on edge'
	,1
	
	,null 
	,null
	
	,0
	,3
	
	,null
	,0
		
	,null
	,null
	
	,1
	,0);
```
Let's break this down.

The first two fields tell us what the datatype is (INT) and what the datagroup is (GAD-7). Since both of these are represented in other tables, we use the SELECT statement like we did above to get the correct ID to insert into the table. Note that SQL by default is not case sensitive, so 'int', 'INT', and 'Int' would all work equally well in the WHERE clause.

The next field tells us the text of the data item (in this case, the question 'Feeling nervous, anxious or on edge'. Next is the Ordinal value. This is a number that will come into play once we start uploading our Excel/CSV files. It tells us the column order we expect to find the data that corresponds with this DataGroup/Test Instrument. 

Since this table is intentionally denormalized, the next five groups of columns set validation limits on Decimal, Int, Text, Date, and Bit data respectively. For now, the most important thing to note is that we set a min value of 0 and a max value of 3 to match the range of the test instrument and data type of INT that we selected. 

All of the other group values can and should be set to NULL. The one notable exception is AllowTrunctation for the TEXT type. This should be set to 0 unless using a text type that you suspect may go over the max length of 65K characters and you're OK with discarding any excess data.

The last two columns are general validation rules that apply across data types. We're explicitly setting AllowNulls to the its default value of 1. If AllowNulls is set to 0, rows of data will fail if a value isn't supplied in the source data. IsCalculated is an indicator that the data in this column represents a calculation based on other raw data.

Since all of the validation columns are already set to use default values, we can leave these columns out of the insert query to shorten the amount of typing we need to do. Inserting the remaining six items for the GAD-7 would then look like this:
```
INSERT INTO cnldev.dataitem (DataItemTypeId,DataGroupId,`Text`,Ordinal,`MinValue`,`MaxValue`,AllowNulls,IsCalculated) values((select DataItemTypeId from cnldev.dataitemtype where name = 'int'),(select DataGroupId from cnldev.datagroup where name = 'GAD-7'),'Not being able to stop or control worrying',2,0,3,1,0);
INSERT INTO cnldev.dataitem (DataItemTypeId,DataGroupId,`Text`,Ordinal,`MinValue`,`MaxValue`,AllowNulls,IsCalculated) values((select DataItemTypeId from cnldev.dataitemtype where name = 'int'),(select DataGroupId from cnldev.datagroup where name = 'GAD-7'),'Worrying too much about different things',3,0,3,1,0);
INSERT INTO cnldev.dataitem (DataItemTypeId,DataGroupId,`Text`,Ordinal,`MinValue`,`MaxValue`,AllowNulls,IsCalculated) values((select DataItemTypeId from cnldev.dataitemtype where name = 'int'),(select DataGroupId from cnldev.datagroup where name = 'GAD-7'),'Trouble relaxing',4,0,3,1,0);
INSERT INTO cnldev.dataitem (DataItemTypeId,DataGroupId,`Text`,Ordinal,`MinValue`,`MaxValue`,AllowNulls,IsCalculated) values((select DataItemTypeId from cnldev.dataitemtype where name = 'int'),(select DataGroupId from cnldev.datagroup where name = 'GAD-7'),'Being so restless that it is hard to sit still',5,0,3,1,0);
INSERT INTO cnldev.dataitem (DataItemTypeId,DataGroupId,`Text`,Ordinal,`MinValue`,`MaxValue`,AllowNulls,IsCalculated) values((select DataItemTypeId from cnldev.dataitemtype where name = 'int'),(select DataGroupId from cnldev.datagroup where name = 'GAD-7'),'Becoming easily annoyed or irritable',6,0,3,1,0);
INSERT INTO cnldev.dataitem (DataItemTypeId,DataGroupId,`Text`,Ordinal,`MinValue`,`MaxValue`,AllowNulls,IsCalculated) values((select DataItemTypeId from cnldev.dataitemtype where name = 'int'),(select DataGroupId from cnldev.datagroup where name = 'GAD-7'),'Feeling afraid as if something awful might happen',7,0,3,1,0);
```

So now if we do a select query, on the data items, we should get something like this:
```
SELECT DataItemId
	,DataItemTypeId
	,DataGroupId
	,`Text`
	,Ordinal
	,`Precision`
	,`Scale`
	,`MinValue`
	,`MaxValue`
	,MaxLength
	,MinDate
	,MaxDate
	,AllowNulls
	,AllowTruncation
	,IsCalculated 
FROM cnldev.dataitem;
```
|DataItemId|DataItemTypeId|DataGroupId|Text|Ordinal|Precision|Scale|MinValue|MaxValue|MaxLength|MinDate|MaxDate|AllowNulls|AllowTruncation|IsCalculated|
|----------|--------------|-----------|----|-------|---------|-----|--------|--------|---------|-------|-------|----------|---------------|------------|
|7|2|6|Feeling nervous, anxious or on edge|1|||0|3||||1|0|0|
|10|2|6|Not being able to stop or control worrying|2|||0|3||||1|0|0|
|11|2|6|Worrying too much about different things|3|||0|3||||1|0|0|
|12|2|6|Trouble relaxing|4|||0|3||||1|0|0|
|13|2|6|Being so restless that it is hard to sit still|5|||0|3||||1|0|0|
|14|2|6|Becoming easily annoyed or irritable|6|||0|3||||1|0|0|
|15|2|6|Feeling afraid as if something awful might happen|7|||0|3||||1|0|0|
*Results from SELECT ... FROM dataitem*

Go ahead and pat yourself on the back. You just setup your first test instrument.

## Demographic Data
### Defining Data Groups
Unlike test instruments where there's a clear one-to-one comparison between the test instrument and the data group, demographic data requires more organization. You *could* use a one data-group-per-study approach, but this would give you an apples to oranges comparison between data groups and make finding and comparing like data items such as gender or occupation more difficult. It pays to consider how this data will be represented both within a given study and across studies over time.

Depending on how much your demographic data changes from one study to the next, it can get hairy to do comparisons of data across multiple studies. I'll include a few suggestions on how to set these up to make this process as painless and flexible as possible, though everything amounts to trade-offs of one kind or another.

From an organizational perspective, it makes sense to set up your demographic data into multiple DataGroups. For example, your DataGroups may look something like this:


| Data Group | Data Item |
|--|--|
| Gender  | Female/Male |
| Education  | Participant's Education Level |
| Education  | Participant's Father's Education Level |
| Education  | Participant's Mother's Education Level |
| Occupation  | Participant's Occupation |
| Occupation | Participant's Father's Occupation |
| Occupation | Participant's Mother's Occupation |
*Demographic Data Groups by Type*

A structure like this gives you the flexibility add the datagroups with the needed demographic data to one study and ignore the rest. Where there are matches across studies, you can make statistical inferences. **That said, this flexibility only works if each study that uses these data groups represents the data consistently.** 

Example: 
| Study | Data Group | Data Item | Assigned Values |
|--|--|--|--|
| A | Gender  | Female/Male | 1=Female, 0=Male |
| B | Gender  | Female/Male | 1=Female, 0=Male |
| C | Gender  | Female/Male | 0=Female, 1=Male |

Clearly the data from Studies A & B will work well together but Study C won't. You can make some simple transformations of the data to make this work but **I strongly suggest setting a standard from the beginning what these values should be and never inserting data that doesn't meet the standard.**

Example 2: 
| Study | Data Group | Data Item | Assigned Values |
|--|--|--|--|
| D | Occupation | Participant's Occupation | 1=primary or less, 2=high school, 3=university or more |
| E | Occupation | Participant's Occupation | 1=primary or less, 2=high school, 3=four year degree, 4=graduate degree |
| F | Occupation | Participant's Occupation | 1=primary or less, 2=high school,3=some college, 4=four year degree, 5=graduate degree |

This one's a bit sticker because you can kind of match the data for values 1 and 2 since they're consistent. However, none of the post-highschool scales for education match so you can't compare any of the study data. At best, you could resolve to the lowest common value here and say anything above 2 = some level of university education, but what happens when the  next study data goes in. Again, if possible, I'd recommend setting these standards up ahead of time to make cross-study comparisons easier and to keep your data clean.

If you *do* decide that data transformations are required, I'd strongly recommend against doing so to the data directly. **We can use something called views that allow us to manipulate the data you see without actually changing the underlying data.** Let your tables be your system of record.