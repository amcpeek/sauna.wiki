## V1: 
Display projects in Kanban board format 

# Users:
* CR

# Projects: 
* CRUD
* only project owner can do CRUD

# Tasks: 
* CRUD 
* In V1 any logged in user can do task CRUD on any project
* Tasks can move between the predefined stages of "in coming request", "in progress", "completed" through a drop down menu that automatically moves tasks to their new stage

## V2: 
Add in relationships and commenting
# Teams: 
* CRD 
* Many-to-many relationships with projects and users
* In V2 users can only CRUD on tasks for projects they are part of
* Any user can join any project
* Tasks can be assigned to individual team members
 
# Comments: 
* Team members of a project and write comments on tasks they own 

## V3: 
Improve display features and expand task dependencies
* Side bar to view teams and projects
* Add drag and drop for Kanban board
* Add list display format of the Kanban board
* Add functionality for start and end times and length of task
* Add dependency feature: Tasks cannot move to next stage until previous task finishes
* Customer facing read only of list format
