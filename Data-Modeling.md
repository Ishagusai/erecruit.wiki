### Table 1 : Users
| Columns        | Type           |   |
| ------------- |:-------------:| -----:|
| userid      | varchar(255) | PrimaryKey |
| name      | varchar(255)      |    |

### Table 2 : Openings

| Columns        | Type           |   |
| ------------- |:-------------:| -----:|
| openingid      | varchar(255) | PrimaryKey |
| summary      | varchar(255)      |    |
| vacancy      | int      |    |
| primaryskill      | varchar(255)      |    |
| secskill1      | varchar(255)      |    |
| secskill2      | varchar(255)      |    |
| designation      | varchar(255)      |    |
| experience      | int      |    |
| state      | varchar(255)      |    |
| createdby      | varchar(255)      |    |

### Table 3 : Jobapplications

 Columns        | Type           |   |
| ------------- |:-------------:| -----:|
| jobapplicationid      | varchar(255) | PrimaryKey |
| userid      | varchar(255)      |  ForeignKey  |
| openingid      | varchar(255)      |  ForeignKey  |
| applicationdate      |date      |    |
| status      | varchar(255)      |    |
|comments      | varchar(255)      |    |
|timestamp      |time      |    |
|latestdoj      |date      |    |
|editedby     |String     |    |


### Table 4 : Applicants

Columns        | Type           |   |
| ------------- |:-------------:| -----:|
|userid      |varchar(255) | PrimaryKey |
|primaryskill      | varchar(255)      |   |
|secskill1      |varchar(255)      |   |
| secskill2      |varchar(255)     |    |
| experience      |int      |    |
|registrationdate      |date      |    |
|noticeperiod     |int     |    |
|linkedinurl     |varchar(255)     |    |




