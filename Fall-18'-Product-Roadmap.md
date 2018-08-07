# Coffeehouse Scheduler Roadmap

| Theme | Epics | Stories | Deadline | Target |
| -- | -- | -- | -- | -- |
| Onboarding Team\* | Familiarizing with the Stack | Introducing GraphQL | First Scrum/Sprint | EA
| | | Creating a resolver on the backend | First Sprint |
| | | Building a feature through ARC method on frontend | First Sprint |
| | Familiarizing with the Workflow | Adding a Github Issue | First Scrum |
| | | Using the Zenhub Board | First Scrum |
| | | Using branches and merging with Git | First Scrum |
| [Multi Calendar Support](#multi-calendar-support) | [Managing Multiple Calendars](#managing-multiple-calendars) | [Creating Calendars](#creating-calendars)| | EA |
|  | | [Deleting calendars](#deleting-calendars) | | EA |
|  | | [Editing calendars](#editing-calendars) | | EA |
|  | | [Toggling/Viewing Between calendars](#toggling/viewing-between-calendars) | | EA |
|  | [Scheduling Multiple Calendars](#scheduling-multiple-calendars) | [Scheduling/Unscheduling Employees](#scheduling/unscheduling-employees)
|  |  | [Adjusting Number of Needed Employees](#adjusting-number-of-needed-employees) |  |  |  |  |
|  | [Inputing Availability for Multiple Calendars](#inputing-availability-for-multiple-calendars) | [Inputting availabilities into calendar](#inputting-availabilities-into-calendar) | deadline | EA
| | | [Copy Availabilities between Calendars](#copy-availabilities-between-calendars) | deadline | EA
| [Enhance UX](#enhance-ux) | [Enhance Admin Functionalities](#enhance-admin-functionalities) | [Indicate if User is Already Scheduled on Day](#indicate-if-user-is-already-scheduled-on-day) | deadline | EA
| | | [Set User Role](#set-user-role) | deadline | EA
| | | [Indicate Shift Fullness](#indicate-shift-fullness) | deadline | EA
| | [Enhance Employee UX](#enhance-employee-ux) | [View Personal Schedule](#view-personal-schedule) | Early November | EA
| Third Party Integrations | Google Calendar | Connecting Google Account to User Account | deadline | GA |
|  |  | Creating Google Calendar Events |  |  |  |  |
|  |  | Deleting Google Calendar Events |  |  |  |  |
| Autonomous Scheduling | Semi-Autonomous Scheduling | | deadline | GA
\* Intended for team rather than product

# Functional Requirements:

## Multi-Calendar Support
### Managing Multiple Calendars
#### Creating Calendars
Manager should be able to create a new calendar using the UI and have that reflected on our back-end routing and database. 

Target: EA
Acceptance Criteria:

  * Create Backend resolver that creates new schedule objects
  * Create GraphQL mutation that is correctly handled by resolver which creates new schedule objects
  * Create supporting action and reducer which send mutation to backend and update frontend with new schedule object
  * Creating supporting Calendar UI component that allows manager to create a new calendar

#### Deleting Calendars
Manager should be able to delete a calendar using the UI and have that reflected on our back-end routing and database.

Target: EA
Acceptance Criteria:

  * Create backend resolver that deletes schedule objects
  * Create GraphQL mutation that is correctly handled by resolver which deletes schedule objects
  * Create supporting action and reducer which send mutation to backend and update frontend to reflect change
  * Creating supporting Calendar UI component that allows manager to delete a calendar
  * Creating supporting alert UI component that warns manager before deleting a calendar

#### Editing Calendars
Manager should be able to edit properties of a calendar using the UI and have that reflected on our back-end routing and database.

Target: EA
Acceptance Criteria:

  * Create backend resolver that allows calendar object properties to be edited
  * Create GraphQL mutation that is correctly handled by resolver which edits the properties of a calendar object
  * Create supporting action and reducer which sends mutation to backend and updates the frontend to reflect changes to calendar properties
  * Creating supporting Calendar UI component that allows manager to edit a calendar's properties

#### Toggling/Viewing Between Calendars
Manager should be able to toggle between viewing different calendars using the UI.

Target: EA
Acceptance Criteria:

  * Create backend resolver that queries calendar objects
  * Create GraphQL query that is correctly handled by resolver which fetches data for a calendar
  * Create supporting action and reducer which sends query to backend and updates frontend with new calendar view
  * Create supporting Calendar UI component that allows manager to toggle between calendars

### Scheduling Multiple Calendars
#### Scheduling Employees
A manager should be able to schedule and unschedule users for a given shift, and these changes should be reflected in the backend.

Target: EA
Acceptance Criteria:

  * Create backend resolver which schedules employee for a given shift
  * Create backend resolver which unschedules employee for a given shift
  * Create GraphQL mutation that is correctly handled by resolver which schedules user
  * Create GraphQL mutation that is correctly handled by resolver which unschedules user
  * Create supporting actions and reducers which update frontend state of scheduled/unscheduled users
  * Create supporting actions and reducers which send mutations to backend upon save of changes
  * Create supporting Calendar UI component that allows manager to schedule and unschedule users on frontend and save their changes to backend separately

#### Adjusting Number of Needed Employees
A manager should be able to adjust the number of employees needed for a given shift, and these changes should be reflected in the backend.

Target: EA
Acceptance Criteria:

  * Create Backend resolver which mutates number of employees needed for shift
  * Update GraphQL query that fetches calendar to include number of employees needed for each shift
  * Create GraphQL mutation that is correctly handled by resolver which adjusts number of employees needed for a shift
  * Create supporting actions and reducers which send mutation to backend and update frontend to reflect change
  * Create supporting Calendar UI component that allows manager to update number of employees needed for a shift

### Inputing Availability for Multiple Calendars
#### Inputting Availabilities into Calendar
An employee should be able to set their availabilities for a week and have that be reflected in the backend.

Target: EA
Acceptance Criteria:

  * Create backend resolver that updates an employee's availability for a given shift
  * Create GraphQL mutation that is correctly handled by resolver which updates employee availability
  * Create Supporting actions and reducers which send mutation to backend and update frontend to reflect change in availability
  * Create supporting Calendar UI component that allows employee to visually update their availability

#### Copying Availabilities of Employee
An employee should be able to copy their availabilities from another calendar to a different calendar.

Target: EA
Acceptance Criteria:

  * Create backend resolver that copies availabilities of a user from one calendar into a different calendar
  * Create GraphQL mutation that is correctly handled by resolver which copies employee availabilities
  * Create Supporting actions and reducers which send mutation to backend and update frontend to reflect copy
  * Create supporting Calendar UI component that allows employee to visually copy their availability from one calendar to another

## Enhance UX
### Enhance Admin Functionalities
#### Indicate if User is Already Scheduled on Day
Manager should be visually warned if a user is already scheduled on a given day.

Target: EA
Acceptance Criteria:
  * Create property in backend schema that tracks if a user is scheduled on a given day
  * Create backend resolver that queries which users are scheduled on a given day
  * Update GraphQL query for schedule to also fetch users scheduled on a given day
  * Create supporting reducer state which holds users scheduled for a given day
  * Create supporting Calendar UI component that allows manager to be visually alerted if an employee is already scheduled on a given day
 
#### Set User Role
Managers should be able to set the role of a user using the UI and have changes reflected on the backend.

Target: EA
Acceptance Criteria:
  * Create property in backend schema for role of user with default value
  * Create backend resolver that updates role of a user
  * Create GraphQL mutation that correctly hits resolver which updates role of user
  * Create supporting action and reducer to mutate role of user
  * Create supporting Calendar UI component that allows manager to update role of user

#### Indicate Fullness of Shift
Manager should be visually aware of the fullness of a given shift.

Target: EA
Acceptance Criteria:
  * Create state in frontend reducer which tracks whether a given shift is full or not based on its needed amount of employees
  * Create legend component which indicates the varying levels of fullness to manager and insert component next to Calendar
  * Update supporting Calendar UI component to indicate fullness of shift through color
 
### Enhance Employee UX
#### View Personal Schedule
Employees should be able to view their personal schedule on their employee page.

Target: EA
Acceptance Criteria:

  * Create GraphQL query to fetch shifts in which employee is scheduled during for a given calendar
  * Create action and reducer to toggle state of employee calendar, allow for toggle between availability calendar and calendar displaying shifts in which employee is scheduled
  * Create supporting Employee Calendar component which displays schedule for employee
