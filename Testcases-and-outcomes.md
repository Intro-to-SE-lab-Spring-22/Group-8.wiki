Each of the test was written in Cypress and automated through CircleCI.

Each unique deliverables has two test written for it and below documents and explained what happens in each testcases.

### 1. Login page Test
1. Login Failed
Automatically login using a wrong login credentials.
Username and password was auto filled to check if the user will login into user page after login page. Then after those credentials was filled in it submits and reload the webpage. Which passes the test.
1. Login Failed
Automatically fills in login in form with another set of incorrect user data. After that incorrect data was filled in, the page is submitted then reloads to the login page again.
Which passes the test.

### 2. Register page test
1. Register with incorrect credentials.
Automatically puts in wrong credentials and tries to register. This won't let the user register and the reloads into the register page again.
Which passes the test.
1. Register with someone's else credentials.
Automatically puts in a valid credential but it is already in use. This won't let the user register and the page reloads into the register page again.
Which passes the test.



![image](https://user-images.githubusercontent.com/98436712/162554698-286c689c-5e04-4462-a38a-c88efbdc6463.png)
