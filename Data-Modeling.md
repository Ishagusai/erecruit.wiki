### Table 1 : Users
| Columns        | Type           |   |
| ------------- |:-------------:| -----:|
| userid      | String | PrimaryKey |
| name      | String      |    |

### Table 2 : Openings

| Columns        | Type           |   |
| ------------- |:-------------:| -----:|
| openingid      | String | PrimaryKey |
| summary      | String      |    |
| vacancy      | int      |    |
| primaryskill      | String      |    |
| secskill1      | String      |    |
| secskill2      | String      |    |
| designation      | String      |    |
| experience      | int      |    |
| state      | String      |    |
| createdby      | String      |    |

### Table 3 : Jobapplications

 Columns        | Type           |   |
| ------------- |:-------------:| -----:|
| jobapplicationid      | String | PrimaryKey |
| userid      | String      |  ForeignKey  |
| openingid      | int      |  ForeignKey  |
| applicationdate      |date      |    |
| status      | String      |    |
|comments      | String      |    |
|timestamp      |time      |    |
|latestdoj      |date      |    |
|editedby     |String     |    |


### Table 4 : Applicants

Columns        | Type           |   |
| ------------- |:-------------:| -----:|
|userid      |String | PrimaryKey |
|primaryskill      | String      |   |
|secskill1      |String      |   |
| secskill2      |String     |    |
| experience      |int      |    |
|registrationdate      |date      |    |
|noticeperiod     |int     |    |
|linkedinurl     |String     |    |




