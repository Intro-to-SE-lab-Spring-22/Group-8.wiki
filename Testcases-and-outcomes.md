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
![image](https://user-images.githubusercontent.com/98436712/162554981-29652773-9615-49bb-980a-9e1edf005fbb.png)

### 3. View post and Test post test
1. Automatically logs in and view all the additional post from the users. This allows to see if the user can log in and if the user can view all the post that has been made. Which then passes the test.
1. Automatically logs in and then tries to make a post which the test case will make post for the user. This allows to see if the user can log in and then if the user can make a post to the website. Which then passes the test.
![image](https://user-images.githubusercontent.com/98436712/166089750-c33057d7-a2f4-4cbf-83d1-4b2a20f33a49.png)

