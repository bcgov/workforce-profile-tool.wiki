# Workforce Profile Tool Data Dictionary

### Common concepts

#### `Ministry_Key` columns

Each ministry has a unique `Ministry_Key`. This key is a string, to a maximum of 4 characters long. The BCPS as a whole is represented by `BCPS`.

#### `Employee_Type` columns

There are three possible values for the `Employee_Type`:

* `REG`: Regular employees
* `AUX`: Auxiliary employees
* `ALL`: All employees (`REG` + `AUX`)

Note that the value for `ALL`, even though it could be calculated from `REG` and `AUX`, is included in the data sets. This is primarily for the sake of ease of ingestion of data into the app.

#### `Des_Grp` columns

There are (as of the 2018 data) 4 possible values for the `Des_Grp` (designated group) column:

* `IND`: Indigenous
* `DIS`: Persons with Disabilities
* `VM`: Visible Minority
* `WOM`: Women

## Employee Counts

This file contains employee counts across government, by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Employee_Type`|String|A valid Employee Type|
|`Employee_Count`|Integer|The count of employees of the specified type in the specified ministry|

### Sample data

```
Ministry_Key,Employee_Type,Employee_Count
AEST,ALL,357
AEST,AUX,22
AEST,REG,335
AG,ALL,3283
AG,AUX,161
AG,REG,3122
...
``` 

## Ministry Keys

This file contains full names of each of the ministries.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Ministry_Title`|String|The full name (for display in-app) of the ministry|

### Sample data

```
Ministry_Key,Ministry_Title
BCPS,BC Public Service
AEST,"Advanced Education, Skills and Training"
...
``` 

## Comparison

This file compares the proportions of members of designated group in the province as a whole, in the available workforce, and in the specified ministry, broken down by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Employees_BC_Population`|String|The proportion of the population of BC that is a member of the designated group|
|`Available_Workforce_BCPS`|String|The proportion of the workforce available to work in the specified ministry that is a member of the designated group|
|`Employees_BCPS`|String|The proportion of employees in the specified ministry that is a member of the designated group|

### Sample data

```
Ministry_Key,Des_Grp,Employee_Type,Employees_BC_Population,Available_Workforce_BCPS,Employees_BCPS
BCPS,IND,ALL,5.9,5.1,4.3
BCPS,DIS,ALL,5.6,5.1,5
BCPS,VM,ALL,30.3,19.1,17
BCPS,WOM,ALL,51,60.9,62.1
BCPS,IND,REG,5.9,5.1,4.2
BCPS,DIS,REG,5.6,5.1,5
BCPS,VM,REG,30.3,19,16.9
BCPS,WOM,REG,51,60.3,61.7
BCPS,IND,AUX,5.9,4.8,4.5
BCPS,DIS,AUX,5.6,5.2,3.8
BCPS,VM,AUX,30.3,21.2,14.2
BCPS,WOM,AUX,51,69.5,42.2
...
``` 

## Indicators of Progress

This file shows how the proportion of members of designated groups in ministries and employee types changed between survey years.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`2015_pc`|String|The proportion of employees in the designated group in 2015|
|`2018_pc`|String|The proportion of employees in the designated group in 2018|
|`2018_hired_ct`|String|The number of employees in the designated group hired in 2018|

### Sample data

```
Ministry_Key,Des_Grp,Employee_Type,2015_pc,2018_pc,2018_hired_ct
BCPS,DIS,ALL,4.1,5.0,378
BCPS,DIS,AUX,3.6,6.8,75
BCPS,DIS,REG,4.2,5.0,303
BCPS,IND,ALL,3.3,4.3,384
BCPS,IND,AUX,4.5,7.4,84
BCPS,IND,REG,3.3,4.2,300
BCPS,VM,ALL,14.8,17.0,1564
BCPS,VM,AUX,15.3,18.9,202
BCPS,VM,REG,14.8,16.9,1362
BCPS,WOM,ALL,61.6,62.1,5783
BCPS,WOM,AUX,69.3,68.3,848
BCPS,WOM,REG,61.2,61.7,4935
...
``` 

## Ministry Name Mapping

This file maps Ministry Keys to the full name of the ministry.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Ministry_Title`|String|The full name of the ministry|

### Sample data

```
Ministry_Key,Ministry_Title
BCPS,BC Public Service
AEST,"Advanced Education, Skills and Training"
AG,Attorney General
AGRI,Agriculture
...
``` 