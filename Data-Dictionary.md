# Workforce Profile Tool Data Dictionary

For the most part, the data files correspond to the related graphic or table on the Workforce Profile app itself, so it is recommended to refer to that tool in conjunction with these definitions: https://erap.apps.gov.bc.ca/workforceprofiles

## Common Concepts

### `Ministry_Key` Columns

Each ministry has a unique `Ministry_Key`. This key is a string, to a maximum of 4 characters long. The BCPS as a whole is represented by `BCPS`.

### `Employee_Type` Columns

There are three possible values for the `Employee_Type`:

* `REG`: Regular employees
* `AUX`: Auxiliary employees
* `ALL`: All employees (`REG` + `AUX`)

Note that the value for `ALL`, even though it could be calculated from `REG` and `AUX`, is included in the data sets. This is primarily for the sake of ease of ingestion of data into the app.

### `Des_Grp` Columns

There are (as of the 2024 data) 5 possible values for the `Des_Grp` (designated group) column:

* `IND`: Indigenous
* `DIS`: Persons with Disabilities
* `VM`: Visible Minority
* `WOM`: Women
* `2SLGBTQPLUS` : 2SLGBTQ+

## Data Files

### Comparison

This file compares the proportions of members of designated group in the province as a whole, in the available workforce, and in the specified ministry, broken down by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Employees_BC_Population`| Number |The proportion of the population of BC that is a member of the designated group|
|`Available_Workforce_BCPS`| Number |The proportion of the workforce available to work in the specified ministry that is a member of the designated group|
|`Employees_BCPS`| Number |The proportion of employees in the specified ministry that is a member of the designated group|

#### Sample Data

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

### Employee Counts

This file contains employee counts across government, by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Employee_Type`|String|A valid Employee Type|
|`Employee_Count`| Number |The count of employees of the specified type in the specified ministry|

#### Sample Data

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

### Flow

This file contains data on the representation of designated groups in various staffing actions that occurred between survey years, by employee type, for BCPS overall.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Variable_Type`|String|The type of staffing action; hiring, promotions, or separations|
|`Occupation_Region_Group`|String|A detailed description (for display in-app) of the staffing action, related to the `Variable_Type`|
|`DesGrp_Count_ORG`|Number|The count of people in the designated group|
|`NonDesGrp_Count_ORG`| Number |The count of people not in the designated group|
|`Total_Count_ORG`| Number |The total count of people|
|`DesGrp_Percent_ORG`| Number |The percentage of people in the designated group that underwent the staffing action|
|`NonDesGrp_Percent_ORG`| Number |The percentage of people in the non-designated group that underwent the staffing action|

#### Sample Data

```
Ministry_Key,Des_Grp,Employee_Type,Variable_Type,Display_Type,DesGrp_Count_ORG,NonDesGrp_Count_ORG,Total_Count_ORG,DesGrp_Percent_ORG,NonDesGrp_Percent_ORG
BCPS,DIS,ALL,Hiring,Changed Status from Auxiliary to Regular,210,748,1371,21.9,78.1
BCPS,DIS,ALL,Hiring,Hired from Outside,912,3081,8096,22.8,77.2
BCPS,DIS,ALL,Hiring,Total Hires to Organization,1122,3829,9467,22.7,77.3
BCPS,DIS,ALL,Promotions,Promoted from Other Organization,360,1165,1952,23.6,76.4
BCPS,DIS,ALL,Promotions,Promoted Within Same Organization,1214,5083,8180,19.3,80.7
BCPS,DIS,ALL,Promotions,Total Promotions,1574,6248,10132,20.1,79.9
BCPS,DIS,ALL,Separations,Changed Status from Auxiliary to Regular,210,748,1371,21.9,78.1
BCPS,DIS,ALL,Separations,Left BC Government,129,306,7053,29.7,70.3
BCPS,DIS,ALL,Separations,Total Separations,339,1054,8424,24.3,75.7
...
``` 

### Hiring

This file contains counts of designated groups that have been hired between survey years, by ministry and employee type.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Variable_Type`|String|The type of staffing action (always "Hiring")|
|`Occupation_Region_Group`|String|A detailed description (for display in-app) of the staffing action (always "Total Hires to Organization")|
|`DesGrp_Count_ORG`|Number|The count of people in the designated group|
|`Total_Count_ORG`| Number|The total count of people hired|

#### Sample Data

```
Ministry_Key,Des_Grp,Employee_Type,Variable_Type,Display_Type,DesGrp_Count_ORG,Total_Count_ORG
AEST,DIS,ALL,Hiring,Total Hires to Organization,45,225
AEST,DIS,AUX,Hiring,Total Hires to Organization,12,64
AEST,DIS,REG,Hiring,Total Hires to Organization,33,161
AEST,IND,ALL,Hiring,Total Hires to Organization,7,225
AEST,IND,AUX,Hiring,Total Hires to Organization,3,64
AEST,IND,REG,Hiring,Total Hires to Organization,4,161
AEST,VM,ALL,Hiring,Total Hires to Organization,32,225
AEST,VM,AUX,Hiring,Total Hires to Organization,8,64
AEST,VM,REG,Hiring,Total Hires to Organization,24,161
AEST,WOM,ALL,Hiring,Total Hires to Organization,119,225
AEST,WOM,AUX,Hiring,Total Hires to Organization,27,64
AEST,WOM,REG,Hiring,Total Hires to Organization,92,161
...
```

### Indicators of Progress

This file shows how the proportion of members of designated groups in ministries and employee types changed between survey years. 

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`2015_pc`| Number |The proportion of employees in the designated group in 2015|
|`2018_pc`| Number |The proportion of employees in the designated group in 2018|

#### Sample Data

```
Ministry_Key,Des_Grp,Employee_Type,2015_pc,2018_pc
BCPS,DIS,ALL,4.1,5.0
BCPS,DIS,AUX,3.6,6.8
BCPS,DIS,REG,4.2,5.0
BCPS,IND,ALL,3.3,4.3
BCPS,IND,AUX,4.5,7.4
BCPS,IND,REG,3.3,4.2
BCPS,VM,ALL,14.8,17.0
BCPS,VM,AUX,15.3,18.9
BCPS,VM,REG,14.8,16.9
BCPS,WOM,ALL,61.6,62.1
BCPS,WOM,AUX,69.3,68.3
BCPS,WOM,REG,61.2,61.7
...
``` 

### Leadership

This file contains data on the representation of designated groups in leadership positions, by employee type, for BCPS overall.

|Column|Type|Comment|
|:--|:--|:--|
|`Employee_Type`|String|A valid Employee Type|
|`Des_Grp`|String|A valid Designated Group|
|`Executive`|String|The proportion of employees in the designated group in executive positions|
|`Management_Band`|Number|The proportion of employees in the designated group in management band positions|

#### Sample Data

```
Employee_Type,Des_Grp,Executive,Management_Band
ALL,IND,2.5,3.3
...
```

### Ministry Names

This file contains full names of each of the ministries.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Ministry_Title`|String|The full name (for display in-app) of the ministry|

#### Sample Data

```
Ministry_Key,Ministry_Title
BCPS,BC Public Service
AEST,"Advanced Education, Skills and Training"
...
``` 

### Representation by Occupation and Region

This file breaks down representation of designated groups by occupation and by region, including grand totals.

|Column|Type|Comment|
|:--|:--|:--|
|`Ministry_Key`|String|A valid Ministry Key|
|`Des_Grp`|String|A valid Designated Group|
|`Employee_Type`|String|A valid Employee Type|
|`Variable_Type`|String|The type of the variable; see below|
|`Occupation_Region_Group`|String|If `Variable_Type` is "Occupation", the name of the occupation; if `Variable_Type` is "Region", the name of the region; if `Variable_Type` is "Total", then "Total"|
|`DesGrp_Count_ORG`|Number|The count of people in the designated group|
|`NonDesGrp_Count_ORG`| Number |The count of people not in the designated group|
|`Total_Count_ORG`| Number |The total count of people|
|`DesGrp_Percent_ORG`| Number |The percentage of people in the designated group actually employed in government|
|`DesGrp_Percent_AvailableWorkforce`| Number |The percentage of people in the designated group available in the workforce at large|
|`DesGrp_Count_Expected`| Number |The count of people in the designated group that are expected, based on the available workforce|
|`DesGrp_Count_Shortfall`| Number |The shortfall (if any) between `DesGrp_Count_Expected` and `DesGrp_Count_ORG`; if the shortfall is less than two, empty|

#### Sample Data

```
Ministry_Key,Des_Grp,Employee_Type,Variable_Type,Occupation_Region_Group,DesGrp_Count_ORG,NonDesGrp_Count_ORG,Total_Count_ORG,DesGrp_Percent_ORG,DesGrp_Percent_AvailableWorkforce,DesGrp_Count_Expected,DesGrp_Count_Shortfall
BCPS,IND,ALL,Occupation,Middle and Other Managers,99,2522,2656,3.8,6.1,161,62
BCPS,IND,ALL,Occupation,Professionals,480,10580,11529,4.3,4.4,,
BCPS,IND,ALL,Occupation,"Semi-professionals, Technicians",S,S,1373,S,10.9,,x
BCPS,IND,ALL,Occupation,Senior Managers,S,S,665,S,11.5,,x
BCPS,IND,ALL,Occupation,Supervisors,S,S,636,S,2.3,,
BCPS,IND,ALL,Occupation,Administrative & Senior Clerical,135,3918,4146,3.3,4,167,32
BCPS,IND,ALL,Occupation,Clerical Personnel,205,3387,3836,5.7,4.4,,
BCPS,IND,ALL,Occupation,Crafts and Trades,<3,<3,11,<3,5.9,,
BCPS,IND,ALL,Occupation,Intermediate Sales & Service,S,S,2338,S,5.8,,x
BCPS,IND,ALL,Occupation,Manual Workers,<3,<3,16,<3,14.7,,
BCPS,IND,ALL,Occupation,Other Sales & Service Personnel,<3,<3,14,<3,6.2,,
BCPS,IND,AUX,Occupation,Middle and Other Managers,4,32,36,11.1,6.2,,
BCPS,IND,AUX,Occupation,Professionals,31,443,559,6.5,4.4,,
BCPS,IND,AUX,Occupation,"Semi-professionals, Technicians",<3,<3,64,<3,11.1,,x
BCPS,IND,AUX,Occupation,Senior Managers,<3,<3,3,<3,11.5,,
BCPS,IND,AUX,Occupation,Supervisors,<3,<3,19,<3,2.3,,
BCPS,IND,AUX,Occupation,Administrative & Senior Clerical,5,140,156,3.4,4,,
BCPS,IND,AUX,Occupation,Clerical Personnel,49,461,614,9.6,4.5,,
BCPS,IND,AUX,Occupation,Intermediate Sales & Service,S,S,69,S,6.2,,
BCPS,IND,AUX,Occupation,Manual Workers,<3,<3,7,<3,13.3,,
BCPS,IND,AUX,Occupation,Other Sales & Service Personnel,<3,<3,5,<3,6.2,,
BCPS,IND,REG,Occupation,Middle and Other Managers,95,2490,2620,3.7,6.1,159,64
BCPS,IND,REG,Occupation,Professionals,449,10137,10970,4.2,4.4,484,35
BCPS,IND,REG,Occupation,"Semi-professionals, Technicians",70,1185,1309,5.6,10.9,143,73
BCPS,IND,REG,Occupation,Senior Managers,10,647,662,1.5,11.5,76,66
BCPS,IND,REG,Occupation,Supervisors,28,572,617,4.7,2.3,,
BCPS,IND,REG,Occupation,Administrative & Senior Clerical,130,3778,3990,3.3,4,161,31
BCPS,IND,REG,Occupation,Clerical Personnel,156,2926,3222,5.1,4.4,,
BCPS,IND,REG,Occupation,Crafts and Trades,<3,<3,11,<3,5.9,,
BCPS,IND,REG,Occupation,Intermediate Sales & Service,94,1917,2269,4.7,5.8,131,37
BCPS,IND,REG,Occupation,Manual Workers,<3,<3,9,<3,15.7,,
BCPS,IND,REG,Occupation,Other Sales & Service Personnel,<3,<3,9,<3,6.2,,
BCPS,IND,ALL,Total,Total,1126,24861,27220,4.3,5.1,1386,260
BCPS,IND,AUX,Total,Total,94,1183,1532,7.4,4.8,,
BCPS,IND,REG,Total,Total,1032,23678,25689,4.2,5.1,1312,280
BCPS,IND,ALL,Region,Other B.C. and Not Specified,572,8464,9432,6.3,5.5,,
BCPS,IND,ALL,Region,Vancouver CMA,189,6356,7052,2.9,5.8,406,217
BCPS,IND,ALL,Region,Victoria CMA,365,10041,10736,3.5,4.3,466,101
BCPS,IND,AUX,Region,Other B.C. and Not Specified,29,404,503,6.7,4.7,,
BCPS,IND,AUX,Region,Vancouver CMA,15,309,422,4.6,5.9,25,10
BCPS,IND,AUX,Region,Victoria CMA,50,470,607,9.6,4.2,,
BCPS,IND,REG,Region,Other B.C. and Not Specified,543,8060,8929,6.3,5.5,,
BCPS,IND,REG,Region,Vancouver CMA,174,6047,6630,2.8,5.8,381,207
BCPS,IND,REG,Region,Victoria CMA,315,9571,10129,3.2,4.3,440,125
...
``` 