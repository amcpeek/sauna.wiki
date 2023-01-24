In Kanban board format: only need 2 to pass, then can do the other ones in any order, but I will need 4 CRUD for greenlight
Projects: CRUD (req) (only project owner can CRUD)
Tasks: CRUD (req) (any logged in user can CRUD)
Teams: CRD (many-to-many relationships with projects and users) (req for greenlight)
V2 add in relationship 
Comments: CRUD (req for greenlight)
In List format:
Add drag and drop for Kanban board (first just do drop down)
Add List version of the Kanban board
Add functionality for start and end times and length of task
Add dependency feature: Tasks cannot move to next stage until previous task finishes
Customer facing read only of timeline
