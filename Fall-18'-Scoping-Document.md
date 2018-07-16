# Coffeehouse Scoping Statement

## Overview
The Coffeehouse Shift Scheduler simplifies the process of scheduling employees during a set of time slots with constraints on how many employees need to be scheduled, the availabilities of the employees, and whether an employee was previously scheduled during the day. It provides an interface for employees to select their availabilities during the day, and an interface for a manager to use this information to schedule employees in an efficient and satisfactory manner. Moving forward, the Coffeehouse Shift Scheduler will eventually schedule employees autonomously using an efficient algorithm, and will connect to employees’ Google Calendars to set their schedules where they are most likely to see them.

## Problem Statement
Currently, Coffeehouse uses an Excel document for scheduling employees. This leads to a unpleasing process of selecting availabilities for employees, a time-consuming effort for the manager to schedule employees, an inefficient outcome for the schedule in many cases due to the visual clutter of the interface, and an overall sense of confusion for all parties involved.

### Project Problems
This semester, our product foresees a number of obstacles — chiefly amongst them are the familiarization of the team with the new workflow of RiceApps as well as the new stack. Another obstacle is setting boundaries and expectations with the stakeholder — we need better two-way communication, and an improved vetting process for features. One final problem for this fall semester will be in regards to google calendar integration, as most of the team is inexperienced in this area and so research will be necessary for solving that issue.

## Mission
We aim to solve this problem by building a shift scheduling application that organizes and simplifies the process with the given constraints. Later on down the line, we hope to add features which would supercharge the scheduling process, including third-party integration with employee calendars and more. Our long term mission is to remove the need for a dedicated personnel manager, and automate the process of scheduling employees through efficient scheduling algorithms and a robust set of features that would do more than a human could. 

## Goals
1. Build a web application with modern, developed technologies including GraphQL, ReactJS, and Express/NodeJS
2. Implement a visually-pleasing and easy-to-understand user interface using SASS and Material-UI v1
3. Implement same functionalities of excel document in our web application
4. Use analytics to determine user pain points and most-used features
5. Using third-party integrations to benefit users
6. Using algorithms to efficiently schedule users
7. Add Multiple Calendar functionality

### Deliverables (Already Completed)
* MVP Built with core functionalities equivalent to excel document (1 & 3)

### Deliverables (2018-19 Season)
* Implementation of SASS & Material-UI (2)
* Add analytics to platform (4)
* Google Calendar Integration (5)
* Semi-Autonomous Scheduling (6) 
* Multiple Calendars (7)

## Risk Assessment (High Level)
* Learning curve to codebase (GraphQL)
* Coffeehouse not respecting our OLA, design freeze, or roadmap system
* Coffeehouse not keeping us in the loop on major scheduling decisions
* Scalability of app in its current implementation (using NoSQL)

## Functional Requirements
### MVP
* Ability of employees to...
	* Select availability for all time slots with a preference of 1-4
	* Select their ideal hours & maximum hours
* Ability of manager to...
	* Schedule users to shifts while seeing their availability & preferences side-by-side

### Fall Semester
* Multiple Calendars
	* Ability of manager to create new schedule for a week
	* Ability of manager to edit schedule for a week
	* Ability of employees to view their schedule on multiple calendars
* Google Calendar Integration
	* Ability of employees to link their Google Account to our application
	* Ability of application to push individual schedules to individual Google Accounts
* Admin Panel
	* Ability of manager to set user roles
	* Ability of manager to set all user ideal hours, max hours
	* Ability of manager to finalize an individual schedule
	* Ability of manager to lock schedule


## Team Organization and Responsibilities
**Project Leads:** Will Mundy, Jeffrey Wang.  
_Responsibilities:_ Plan roadmap and vision for product, guide team according to roadmap, plan scrums & sprints, perform code review, manage the Zenhub board for epics, make high-level decisions on product, settle decisions when disagreement occurs on execution.  
**Scrum Master:** _Will change each week_.     
_Responsibilities:_ Takes notes at scrum, remembers what everyone’s tasks are for sprint, manage the Zenhub board for the scrum & sprint (stories).   
**Project Members:** Josh Dunning, Jamie Tan, Will Mundy, Jeffrey Wang, _Unidentified others_.   
_Responsibilities:_ Code, provide ideas which supplement the features laid out in the vision and roadmap, provide insights, feedback, and questions pertaining to product and overall vision, come up with user stories to improve product, make decisions on execution of features.  