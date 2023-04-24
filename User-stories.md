## As a User

### User Story #1: As a user I want the user interface to be intuitive and aesthetically pleasing.
- Material UI inspired buttons and text input [Stylize Navbar](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/17) 
- 3 points (We assign 3 points for this task as the developer working on this task has had no previous experience with css, hence make the task more complicated).

- Readable and multi-platform font [Stylize the Job Postings page.](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/18).
- 3 points (We assign 3 points for this task given that the developer has worked with HTML and css previously and needs to develop the majority of the css for the job postings page).

- Logo design and integration [Design and Integrate Website Logo](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/104)
- 3 Points (We assign 3 points for this task given that the developed has no previous experience with graphic design or css.

### Tasks for User Story #1:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/17) - Stylize Navbar (1 Points)
* [Task 2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/18) - Stylize the Job Postings page (1 Points)
* [Task 3](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/74) - Stylize the Job Postings page (1 Points)
* [Task 4](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/104) - Create and Implement Website Logo (3 Points)

**Risks**: A potential risk with this user story is if we encounter issues related to code review if the code is repetitive. A solution for this possible encounter would be to refactor our css in order to make it as reusable as possible and avoid duplicate code.

### User story #2: As a user I want to be able to see only what I am allowed to see because it depends from what I want to do on the website:

- As an Employer I want to be able to see the job postings modification options and create buttons but not Apply buttons.
- As a Student I want to be able to see the Apply button but not the Job postings modification options nor the create buttons.
- Done in [Employer/Student user type + user permissions #35](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/35)

### Tasks for User Story #2:
* [Task #0](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/10) - Adding REDUX for State management (1 point)
* [Task #1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/35) - User Permissions (3 Points)
* [Task #2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/48) - Two separate Log-in Buttons for Employer and Student (2 Points)
* [Task #3](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/50) - Utilize Redux to transfer user states across components (4 Points)

**Risk**: If the code is faulty, there will be no visible buttons and this will create privacy issues. On the contrary there could also be no buttons making the system unusable.

### User Story #11: As a user I want to be able to use a search bar to filter my searches so I can find jobs faster
- Textfield input
- Change the website state
### Tasks for User Story #11:
* [Task #1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/76) - Integrate a functioning Search bar (3 Points)

**Risk**: Some potential issues that could arise during the development of a search bar for a job browsing website include:

- Difficulty in implementing accurate search algorithms to match user queries with relevant job postings
- Balancing search speed with accuracy to provide a seamless user experience
- Ensuring the search bar is compatible with different devices and screen sizes.


## As a Student

### User Story #3: As a student I want to be able to browse job postings:
- Sign-in / Register [Setup the user authentication + Create Nav bar](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/15) .
- 5 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 5 point due to learning curve).

- Generate a list of job postings from database. [Add / Delete / Modify Job Postings](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/16).
- 5 point (This task is simple given that any user accessing our app will first be brought to the job browsing page. The authorization will affect whether a user can or can’t apply to a job).

- (Extra) Ability to use the search bar (filtering by name)

### Tasks for User Story #3:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/15) - Setup the user authentication + Create Nav bar (6 Points)

**Risk**: This user story is very important due to its potential risks. The job postings will appear whether a user is or isn't signed in, making its functionality imperative as it functions our home page. This originates from the job posting component, making it a larger component than other. A possible countermeasure is to break down this component in order to improve testability and and reduce the risk of the whole application crashing.

### User Story #4: As a student I want to be able to create and modify my profile:
- Profile Information Editing and Saving
- Ability to submit pdf for Resume/CV 
- All are completed in [Student Profile Management](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/23) 
- 3 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 3 point due to learning curve. This also takes into account developing a pop up).

**Extra:** Profile editing page should be a popup (modal) for more pleasant UX. [User Edit Profile Menu Modal #31](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/31).
- 4 points (this developer has no previous React Experience and this task will challenge him to use components inside a Modal).

### Tasks for User Story #4:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/23) - Student Profile Management (5 Points)
* [Task 2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/31) - User Edit Profile Menu Modal (4 Points)

### User Story #5: As a student I want to be able to apply to a job by pressing the Apply button because I want to send my information to the interested Employer
- Apply button
- Applications DB linking JP to Student
- Done in [Application System for Students #33](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/33)
- 5 points (This developer has knowledge in DB design so he will find an optimal design for Firebase to store multiple applicants in one job posting.

### Tasks for User Story #5:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/33) - Application System for Students (5 Points)

**Risk**: Redundancy and incorrect memory location. If the system is designed poorly, there will be a waste of already limited memory (free Firebase version). The database could be corrupted and the information would be flawed (wrong student for wrong job and vice-versa) making the website completely useless. There should be very careful care put in the DB design to make sure that the correct information is stored in the right job. 


## As an Employer

### User Story #6: As an Employer I want to be able to create and modify my job postings.
- Add Job Postings
- Remove Job Postings
- Edit Job Postings
- All are completed in [Add / Delete / Modify Job Postings](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/16).
- 5 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 3 point due to learning curve. Moreover the developer needs to set up the backend in firebase).

### Tasks for User Story #6:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/16) - Add / Delete / Modify Job Postings (5 Points)

**Risk**: Potential risk would be that the data is mapped incorrectly or that there are inconsistencies with the flow of our data. We can implement some forms of black-box testing in order to ensure that these risks to come to fruition.

### User Story #7: As an Employer I want to be able to see all the applicants to my job postings in a separate menu to not be confused with the info on the main menu.
- Separate menu button that leads to a separate page.
- Done in [Employer Applicants Menu #34](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/34)
- 5 points (This task requires an overwrite of the main App page, and integration of a new dependency: React Web Hooks.)

### Tasks for User Story #7:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/34) - Employer Applicants Menu (5 Points)

**Risk**: Potential risk would be that the menu browsing would be corrupted and both pages would be corrupted. This needs careful planning and integration of the existing main page into webhooks, before starting a new page development

### User Story #13: As an Employer I want to be able to edit my personal profile.
- Profile Information Editing and Saving
- Ability to submit company image in profile 
- 3 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 3 point due to learning curve.).

### Tasks for User Story #13:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/85) - Employer Profile Creation (5 Points)
* [Task 2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/86) - Updated Employer Profile Fields (2 Points)

## As an Admin

### User Story #8: As an Admin I want to be able to edit and remove users and job postings.
- Remove Job Postings
- Remove Users
- Edit Users

### Tasks for User Story #8:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/52) - Admin user profile (3 Points)
* [Task 2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/53) - Admin profile delete functionality (2 Points)
* [Task 3](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/55) - Admin job posting edit and delete (2 Points)
* [Task 4](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/87) - Set / Change Admin Status (2 Points)

**Risk**: Potential risk would be that the data is mapped incorrectly or that there are inconsistencies with the flow of our data. We can implement some forms of black-box testing in order to ensure that these risks to come to fruition.

## As a Developer

### User Story #0: As a developer I want to have a version controller, a host, an authenticator and a database for my Website

### Tasks for User Story #0:
* [task 1] - Setting up Github (3 points)
* [task 2] - Setting up ReadMe (1 point1)
* [task 3](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/11) - Add Firebase for hosting + backend (5 points)
* [task 4](https://github.com/yasminehilout/Big-Eaters-soen341project2023/pull/12) - Setting up Firebase (3 points)


### User Story #9: As a Developer I would like to be able to test my software at each new integration because I want to continuously insure the validity of my code.

### Tasks for User Story #9:
* [Task 1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/32) - Continuous Integration (3 Points)
* [Task 2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/78) - Continuous Integration with CircleCI (5 Points)

**Risk**: Potential risk would be that the tests are written in such a way that it would fail even if the code is valid. This would cause a severe slow down of production.

### User Story #10: As a Web Developer I would like to be able to test each of my Components' performance individually because to assess 

### Tasks for User Story #10:
* [Task #1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/59) - UAT-1 Authentication Component TESTING (3 Points)
* [Task #2](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/63) - UAT-2 NavBar TESTING (1 Points)
* [Task #3](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/64) - UAT-3 StudentProfile TESTING (1 Points)
* [Task #4](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/65) - UAT-4 LogoutMenu TESTING (2 Points)
* [Task #5](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/66) - UAT-5 EmployerProfile TESTING (1 Points)
* [Task #6](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/67) - UAT-6 LoginMenu TESTING (3 Points)
* [Task #7](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/68) - UAT-7 Browsing TESTING (2 Points)
* [Task #8](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/89) - UAT-8 Application TESTING (2 points)
* [Task #9](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/90) - UAT-9 Index TESTING (2 points)
* [Task #10](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/91) - UAT-10 NotificationsButton TESTING (2 points)
* [Task #11](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/92) - UAT-11 UploadFile TESTING (2 points)


**Risk**: Potential risk would be that the tests are written in such a way that it would fail even if the code is valid. This would cause a severe slow down of production.

### User Story #12: As a Web Developer I would like to be able assess the code coverage of my Components' tests because I want to cover at least 60%

### Tasks for User Story #12:
* [Task #1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/81) - Integrate Code Coverage (3 points)


**Risk**: While code coverage is an important metric to measure the quality of tests, over-reliance on coverage can sometimes lead to developers writing tests that only aim to satisfy coverage thresholds, rather than effectively testing the functionality of the code. Additionally, prioritizing coverage above other important factors such as usability, performance, and security can result in a myopic focus on code coverage at the expense of other critical development considerations.

