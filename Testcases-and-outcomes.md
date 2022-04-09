Each of the test was written in Cypress and automated through CircleCI.

Each unique deliverables has two test written for it and below documents and explained what happens in each testcases.

### 1. Login page Test
1. Login Passed
Automatically login using a wrong login credentials.
Username and password was auto filled to check if the user will login into user page after login page. Then after those credentials was filled in it submits and reload the webpage. Which passes the test.
1. Login Failed
Automatically fills in login in form with another set of incorrect user data. After that incorrect data was filled in, the page is submitted then reloads to the login page again.