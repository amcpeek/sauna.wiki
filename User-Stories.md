
# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/` page to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on the `/` page:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying projects.


##

### Create Project

* As a logged in user, I want to be able to create new projects.
  * When I'm on the `/teams/:teamId' page:
    * I can create and submit a new project to the team's page:
      * So that other users can find my project and join the associated team to work on tasks on it.

### Viewing Projects

* As a logged in/out user, I want to be able to view projects available for me to chose to join the associated team.
  * When I'm on the `/teams/:teamId` page:
    * I can view all of the projects associated with that team I can join if I join the parent team:
      * So that I can select one and work on tasks on it.

* As a logged in/out user, I want to be able to view a single project and its tasks.
  * When I'm on the `/projects/:projectId` page:
    * I can view the content of the Project, as well as the associated tasks.
      * So that I can read the project details and edit details or assign the task to a team member.

### Updating Projects

* As a logged in user, I want to be able to edit my own Projects by clicking an Edit button associated with the Project.
  * When I'm on the `/project/:projectId`:
    * I can click "Edit" to make permanent changes to Project I have posted.
      * So that I can fix any errors I make in my Project or update it.

### Deleting Project

* As a logged in user, I want to be able to delete my Project by clicking a Delete button associated with the Project.
  * When I'm on the `/project/:projectId`:
    * I can click "Delete" to permanently delete a Project I have posted, and any associated tasks.
      * So that when I realize my project is not longer in use.

##


### Create Tasks

* As a logged in user, I want to be able to create new tasks to other users projects or my own projects.
  * When I'm on the `/project/:projectId` page:
    * I can create and submit a new task to the project page:
      * So that I be part of the productivity of the task


### Viewing Tasks

* As a logged in user, I want to be able to view all the tasks associated with the project I am viewing.
  * When I'm on the `/project/:projectId` page:
    * I can view all of the tasks connected to this project, and what stage in the project life cycle they are at (to do, in progress, completed)
      * So that I can read and interact with all of the tasks listed.


### Updating Tasks

* As a logged in user, I want to be able to edit my tasks by clicking an Edit button associated with the task connected to the project.
  * When I'm on the `/project/:projectId`:
    * I can click "Edit" to make permanent changes to one task associated with this project, even if I did not create the task.
    * I can change the stage of the project life cycle a task is at in a drop down (to do, in progress, completed)
      * So that I can update any changes to that particular task.
    * I can assign tasks to my self or my team mates.



### Deleting Tasks

* As a logged in user, I want to be able to delete a task by clicking a Delete button associated with the task connected with the project.
  * When I'm on the `/project/:projectId`:
    * I can click "Delete" to permanently delete a task only if I am the project owner
      * So that if I realize this task does not need be to done.

##


### Create Team

* As a logged in user, I want to be able to create new team on a task.
  * When I'm on the `/teams` page, or on any page via the drop down menu:
    * I can create anew team:
      * So my company mates can join my team, and work on projects and tasks with me


### Viewing Teams

* As a logged in user, I want to be able to view all the teams available to pick one to join
  * When I'm on the `/teams/:teamId` page:
    * I can view a team and click "join team" if I want to join the team
      * So that I can read and interact with all of the projects and tasks
  * When I'm on the `/teams` page:
    * I can view all the teams and learn more about them
      * So I can decide which one to join



### Updating Teams

* As a logged in user, I want to be able to edit my teams by clicking an Edit button associated with the team.
  * When I'm on the `/teams/:teamId`:
    * I can click "Edit" to make permanent changes to the team.
      * So that I can update any changes.

### Deleting Teams

* As a logged in user, I want to be able to delete a team I created by clicking a Delete button associated with the team connected with the task.
  * When I'm on the `/teams/:teamId`:
    * I can click "Delete" to permanently delete a team and the associated projects, tasks, and memberships.
      * If the team is no longer in use.

##


### Create Team Membership

* As a logged in user, if I want to work on projects and tasks, I need to join a team before being able to interact with the tasks.
  * When I'm on the `/teams/:teamId` page:
    * I can join any team, there are not restrictions on which teams I can join, I do not need anyone's permission to join a team:
      * So that I can interact with tasks within the project.


### Viewing Teams Members

* As a logged in user, I want to view all of my teammates working on a project
  * When I'm on the `/project/:projectId`, `/teams`, or `/teams/:teamId` page:
    * I can view all of the team members
      * So that I can get to know my team I am working with and who is working on other teams.


### Assigning Tasks to Team Members
* As a logged in user and member of a team, I can assign tasks to team members on my project
  * When I'm on the `/project/:projectId` page:
    * I can select a team member for a task from a drop down list if they are a member of the associated team
      * So that I can be productive with my team and split tasks effectively.


### Deleting Your Team Membership

* As a logged in user, if I decide I no longer want to be part of a team, I can leave the team
  * When I'm on the `/profile`:
    * I can click "Leave Team" to lose access to team membership of that project.
      * If I realize I do not want to be part of that team

##


