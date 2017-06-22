# Enterprise Recruitment App:

Job Application Part

(1.) The end user should login using his/her linked-in credentials.

(2.) He can see open vacancies

(3.) He can choose anyone of them and apply

(4.) We should ask him to enter below data:
       a. Primary Skillset
       b. 2 Secondary Skillset
       c. number of yrs of exp
       d. notice period/remaining days in notice period

Job Application Workflow Part
(5.) States: 
        (a.) View, 
        (b.) Shortlisted or Regret - Comments
        (c.) Interview1, - Comments
        (d.) Interview2 or Regret, - Comments
        (e.) Final Interview or Regret, - Comments
        (f.) Offered - Comments
        (g.) Joined - Comments

Hosted in a cloud environment
Heroku etc. etc.

Multitenant in nature
https://something.com/jobs?company=oberthur


Plan of Action
(1.) Requirements - Elaborate - wiki/confluence

(2.) Github  - code repo

(3.) Bug/Ticketing- git

———******———

(4.) Data Modeling - Database (MySQL/MariaDB)

(5.) Java code to Start with CRUD operations on the decided data model

(6.) Java code to expose CRUD operations as RESTFul (json based) webservice)

(7.) Client side code - web based UI application using Angular (consume the RESTful webservice developed in point 6 above).

(8.) We will use maven as build tool for point 5 and 6

(9.) We will use npm/yarn as packaging tool for point 7