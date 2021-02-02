# Workforce Profile Tool Data Dictionary

### Common concepts

#### `Ministry_Key` columns

Each ministry has a unique `Ministry_Key`. This key is a string, to a maximum of 4 characters long.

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

[Full 2018 data file](https://github.com/bcgov/workforce-profile-tool/blob/master/public/data/2018/WP2018_EmpCounts.csv)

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

[Full 2018 data file](https://github.com/bcgov/workforce-profile-tool/blob/master/public/data/2018/WP2018_MinistryKey.csv)

```
Ministry_Key,Ministry_Title
BCPS,BC Public Service
AEST,"Advanced Education, Skills and Training"
...
``` 
