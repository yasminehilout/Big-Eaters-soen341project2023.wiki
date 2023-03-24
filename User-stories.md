## As a User

### #1 As a user I want the user interface to be intuitive and aesthetically pleasing.
- Material UI inspired buttons and text input [Stylize Navbar](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/17) 
- 3 points (We assign 3 points for this task as the developer working on this task has had no previous experience with css, hence make the task more complicated).

- Readable and multi-platform font [Stylize the Job Postings page.](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/18).
- 3 points (We assign 3 points for this task given that the developer has worked with HTML and css previously and needs to develop the majority of the css for the job postings page).

Risks: A potential risk with this user story is if we encounter issues related to code review if the code is repetitive. A solution for this possible encounter would be to refactor our css in order to make it as reusable as possible and avoid duplicate code.

### User story #2 : As a user I want to be able to see only what I am allowed to see because it depends from what I want to do on the website:

[Task #1](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/35):
- As an Employer I want to be able to see the job postings modification options and create buttons but not Apply buttons.
- As a Student I want to be able to see the Apply button but not the Job postings modification options nor the create buttons.
- Done in [Employer/Student user type + user permissions #35
](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/35)
- 3 points (This task requires understanding of the entire project code to understand where to write permissions).

Risk: If the code is faulty, there will be no visible buttons and this will create privacy issues. On the contrary there could also be no buttons making the system unusable.

## As a Student

### As a student I want to be able to browse job postings:
- Sign-in / Register [Setup the user authentication](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/15) .
- 3 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 3 point due to learning curve).

- Generate a list of job postings from database. [Add / Delete / Modify Job Postings](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/16) .
- 0 point (This task is simple given that any user accessing our app will first be brought to the job browsing page. The authorization will affect whether a user can or can’t apply to a job).

- (Extra) Ability to use the search bar (filtering by name)

Risk: This user story is very important due to its potential risks. The job postings will appear whether a user is or isn't signed in, making its functionality imperative as it functions our home page. This originates from the job posting component, making it a larger component than other. A possible countermeasure is to break down this component in order to improve testability and and reduce the risk of the whole application crashing.

### As a student I want to be able to create and modify my profile:
- Profile Information Editing and Saving
- Ability to submit pdf for Resume/CV 
- All are completed in [Create Profile](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/23) 
- 3 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 3 point due to learning curve. This also takes into account developing a pop up).

**Extra:** Profile editing page should be a popup (modal) for more pleasant UX. [User Edit Profile Menu Modal #31](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/31).
- 4 points (this developer has no previous React Experience and this task will challenge him to use components inside a Modal).

### As a student I want to be able to apply to a job by pressing the Apply button because I want to send my information to the interested Employer
- Apply button
- Applications DB linking JP to Student
- Done in [Application System for Students #33](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/33)
- 3 points (This developer has knowledge in DB design so he will find an optimal design for Firebase to store multiple applicants in one job posting.

Risk: Redundancy and incorrect memory location. If the system is designed poorly, there will be a waste of already limited memory (free Firebase version). The database could be corrupted and the information would be flawed (wrong student for wrong job and vice-versa) making the website completely useless. There should be very careful care put in the DB design to make sure that the correct information is stored in the right job. 


## As an Employer

### As an Employer I want to be able to create and modify the job postings.
- Add Job Postings
- Remove Job Postings
- Edit Job Postings
- All are completed in [Add / Delete / Modify Job Postings](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/16).
- 3 points (This developer has previous experience with web development though has never worked with react and firebase, hence making this task a 3 point due to learning curve. Moreover the developer needs to set up the backend in firebase).

Risk: Potential risk would be that the data is mapped incorrectly or that there are inconsistencies with the flow of our data. We can implement some forms of black-box testing in order to ensure that these risks to come to fruition.

### As an Employer I want to be able to see all the applicants to my job postings in a separate menu to not be confused with the info on the main menu.
- Separate menu button that leads to a separate page.
- Done in [Employer Applicants Menu #34](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/34)
- 3 points (This task requires an overwrite of the main App page, and integration of a new dependency: React Web Hooks.)

Risk: Potential risk would be that the menu browsing would be corrupted and both pages would be corrupted. This needs careful planning and integration of the existing main page into webhooks, before starting a new page development





## As an Admin

### As an Admin I want to be able to edit and remove users and job postings.
- Remove Job Postings
- Edit Job Postings
- Remove Users
- Edit Users
- 3 points 

Risk: Potential risk would be that the data is mapped incorrectly or that there are inconsistencies with the flow of our data. We can implement some forms of black-box testing in order to ensure that these risks to come to fruition.

### As an Employer I want to be able to see all the applicants to my job postings in a separate menu to not be confused with the info on the main menu.
- Separate menu button that leads to a separate page.
- Done in [Employer Applicants Menu #34](https://github.com/yasminehilout/Big-Eaters-soen341project2023/issues/34)
- 3 points (This task requires an overwrite of the main App page, and integration of a new dependency: React Web Hooks.)

Risk: Potential risk would be that the menu browsing would be corrupted and both pages would be corrupted. This needs careful planning and integration of the existing main page into webhooks, before starting a new page development