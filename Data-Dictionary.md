# Workforce Profile Tool Data Dictionary

For the most part, the data files correspond to the related graphic or table on the Workforce Profile app itself, so it is recommended to refer to that tool in conjunction with these definitions: https://securesurveys.gov.bc.ca/ERAP/workforce-profiles/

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



## Comparison

This file compares the proportions of members of designated group in the province as a whole, in the available workforce, and in the specified ministry, broken down by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Employees_BC_Population`| Number |The proportion of the population of BC that is a member of the designated group|
|`Available_Workforce_BCPS`| Number |The proportion of the workforce available to work in the specified ministry that is a member of the designated group|
|`Employees_BCPS`| Number |The proportion of employees in the specified ministry that is a member of the designated group|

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

## Employee Counts

This file contains employee counts across government, by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Employee_Type`|String|A valid Employee Type|
|`Employee_Count`| Number |The count of employees of the specified type in the specified ministry|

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

## Indicators of Progress

This file shows how the proportion of members of designated groups in ministries and employee types changed between survey years.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`2015_pc`| Number |The proportion of employees in the designated group in 2015|
|`2018_pc`| Number |The proportion of employees in the designated group in 2018|
|`2018_hired_ct`| Number |The number of employees in the designated group hired in 2018|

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

## Leadership

This file contains data on the representation of designated groups in leadership positions.

|Column|Type|Comment|
|:--|:--|:--|
|`Des_Grp`|String|A valid Designated Group|
|`Executive`|String|The proportion of employees in the designated group in executive positions|
|`Management_Band`|Number|The proportion of employees in the designated group in management band positions|
|`Employees_BC_Population`|Number|The proportion of employees in the designated group in the provincial population|
|`ALL_Available_Workforce`|Number|The proportion of employees in the designated group available in the workforce|
|`ALL_BCPS`|Number|The proportion of employees in the designated group in the BCPS|

### Sample data

```
Des_Grp,Executive,Management_Band,Employees_BC_Population,ALL_Available_Workforce,ALL_BCPS
IND,2.5,3.3,5.9,5.1,4.3
...
```

## Ministry Representation

The proportion of people in each designated group, by ministry.

**NB** This file is not super well-designed and the data could conceivably be pulled from other files.

|Column|Type|Comment|
|:--|:--|:--|
|`Des_Grp`|String|A valid Designated Group|
|`BC Population`|String|The percentage (including % sign!) of people in this designated group in the provincial population|
|`Advanced Education, Skills and Training`|String|The percentage of people in this designated group in this ministry|
|...|One column per ministry...|

### Sample data

```CSV
Des_Grp,BC Population,"Advanced Education, Skills and Training",Agriculture,Attorney General,...,Transportation and Infrastructure
IND,5.90%,4.00%,3.50%,3.40%,...,4.10%
...
``` 

## Ministry Names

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

## Representation by Occupation and Region

This file breaks down representation of designated groups by occupation and by region, including subtotal by occupation type and grand totals.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Variable_Type`|String|The type of the variable; see below|
|`Occupation_Type`|String|If `Variable_Type` is "Occupation", the type of the occupation: either "Management", "NonManagement", "SubTotal_Mngt", or "SubTotal_NonMngt"; if `Variable_Type` is "Total", then "Total"; otherwise, empty|
|`Occupation_Region_Group`|String|If `Variable_Type` is "Occupation", the name of the occupation; if `Variable_Type` is "Region", the name of the region; if `Variable_Type` is "Total", then "Total"; otherwise, empty|
|`DesGrp_Count_ORG`|Number|The count of people in the designated group|
|`NonDesGrp_Count_ORG`| Number |The count of people not in the designated group|
|`Total_Count_ORG`| Number |The total count of people|
|`DesGrp_Percent_ORG`| Number |The percentage of people in the designated group actually employed in government|
|`DesGrp_Percent_AvailableWorkforce`| Number |The percentage of people in the designated group available in the workforce at large|
|`DesGrp_Count_Expected`| Number |The count of people in the designated group that are expected, based on the available workforce|
|`DesGrp_Count_Shortfall`| Number |The shortfall (if any) between `DesGrp_Count_Expected` and `DesGrp_Count_ORG`; if the shortfall is zero or less, empty|

### Sample data

```
BCPS,IND,ALL,Occupation,Management,Middle and Other Managers,99,2522,2656,3.8,6.1,161,62
BCPS,IND,ALL,Occupation,Management,Professionals,480,10580,11529,4.3,4.4,,
BCPS,IND,ALL,Occupation,Management,"Semi-professionals, Technicians",S,S,1373,S,10.9,,x
BCPS,IND,ALL,Occupation,Management,Senior Managers,S,S,665,S,11.5,,x
BCPS,IND,ALL,Occupation,Management,Supervisors,S,S,636,S,2.3,,
BCPS,IND,ALL,Occupation,NonManagement,Administrative & Senior Clerical,135,3918,4146,3.3,4,167,32
BCPS,IND,ALL,Occupation,NonManagement,Clerical Personnel,205,3387,3836,5.7,4.4,,
BCPS,IND,ALL,Occupation,NonManagement,Crafts and Trades,<3,<3,11,<3,5.9,,
BCPS,IND,ALL,Occupation,NonManagement,Intermediate Sales & Service,S,S,2338,S,5.8,,x
BCPS,IND,ALL,Occupation,NonManagement,Manual Workers,<3,<3,16,<3,14.7,,
BCPS,IND,ALL,Occupation,NonManagement,Other Sales & Service Personnel,<3,<3,14,<3,6.2,,
BCPS,IND,AUX,Occupation,Management,Middle and Other Managers,4,32,36,11.1,6.2,,
BCPS,IND,AUX,Occupation,Management,Professionals,31,443,559,6.5,4.4,,
BCPS,IND,AUX,Occupation,Management,"Semi-professionals, Technicians",<3,<3,64,<3,11.1,,x
BCPS,IND,AUX,Occupation,Management,Senior Managers,<3,<3,3,<3,11.5,,
BCPS,IND,AUX,Occupation,Management,Supervisors,<3,<3,19,<3,2.3,,
BCPS,IND,AUX,Occupation,NonManagement,Administrative & Senior Clerical,5,140,156,3.4,4,,
BCPS,IND,AUX,Occupation,NonManagement,Clerical Personnel,49,461,614,9.6,4.5,,
BCPS,IND,AUX,Occupation,NonManagement,Intermediate Sales & Service,S,S,69,S,6.2,,
BCPS,IND,AUX,Occupation,NonManagement,Manual Workers,<3,<3,7,<3,13.3,,
BCPS,IND,AUX,Occupation,NonManagement,Other Sales & Service Personnel,<3,<3,5,<3,6.2,,
BCPS,IND,REG,Occupation,Management,Middle and Other Managers,95,2490,2620,3.7,6.1,159,64
BCPS,IND,REG,Occupation,Management,Professionals,449,10137,10970,4.2,4.4,484,35
BCPS,IND,REG,Occupation,Management,"Semi-professionals, Technicians",70,1185,1309,5.6,10.9,143,73
BCPS,IND,REG,Occupation,Management,Senior Managers,10,647,662,1.5,11.5,76,66
BCPS,IND,REG,Occupation,Management,Supervisors,28,572,617,4.7,2.3,,
BCPS,IND,REG,Occupation,NonManagement,Administrative & Senior Clerical,130,3778,3990,3.3,4,161,31
BCPS,IND,REG,Occupation,NonManagement,Clerical Personnel,156,2926,3222,5.1,4.4,,
BCPS,IND,REG,Occupation,NonManagement,Crafts and Trades,<3,<3,11,<3,5.9,,
BCPS,IND,REG,Occupation,NonManagement,Intermediate Sales & Service,94,1917,2269,4.7,5.8,131,37
BCPS,IND,REG,Occupation,NonManagement,Manual Workers,<3,<3,9,<3,15.7,,
BCPS,IND,REG,Occupation,NonManagement,Other Sales & Service Personnel,<3,<3,9,<3,6.2,,
BCPS,IND,ALL,Total,Total,Total,1126,24861,27220,4.3,5.1,1386,260
BCPS,IND,AUX,Occupation,SubTotal_Mngt,Subtotal (Management),37,536,681,6.5,5.1,,
BCPS,IND,AUX,Occupation,SubTotal_NonMngt,Subtotal (Nonmanagement),57,647,851,8.1,4.6,,
BCPS,IND,REG,Occupation,SubTotal_Mngt,Subtotal (Management),652,15031,16178,4.2,5.4,875,223
BCPS,IND,REG,Occupation,SubTotal_NonMngt,Subtotal (Nonmanagement),380,8647,9510,4.2,4.6,437,57
BCPS,IND,ALL,Occupation,SubTotal_Mngt,Subtotal (Management),689,15567,16859,4.2,5.4,910,221
BCPS,IND,ALL,Occupation,SubTotal_NonMngt,Subtotal (Nonmanagement),437,9294,10361,4.5,4.6,476,39
BCPS,IND,AUX,Total,Total,Total,94,1183,1532,7.4,4.8,,
BCPS,IND,REG,Total,Total,Total,1032,23678,25689,4.2,5.1,1312,280
BCPS,IND,ALL,Region,,Other B.C. and Not Specified,572,8464,9432,6.3,5.5,,
BCPS,IND,ALL,Region,,Vancouver CMA,189,6356,7052,2.9,5.8,406,217
BCPS,IND,ALL,Region,,Victoria CMA,365,10041,10736,3.5,4.3,466,101
BCPS,IND,AUX,Region,,Other B.C. and Not Specified,29,404,503,6.7,4.7,,
BCPS,IND,AUX,Region,,Vancouver CMA,15,309,422,4.6,5.9,25,10
BCPS,IND,AUX,Region,,Victoria CMA,50,470,607,9.6,4.2,,
BCPS,IND,REG,Region,,Other B.C. and Not Specified,543,8060,8929,6.3,5.5,,
BCPS,IND,REG,Region,,Vancouver CMA,174,6047,6630,2.8,5.8,381,207
BCPS,IND,REG,Region,,Victoria CMA,315,9571,10129,3.2,4.3,440,125
...
``` 