# Coffeehouse Project Scoping Document

The purpose of this document is to communicate the following:
1. The problem 
2. Problem scope
3. The immediate and extended goals of this project
4. Differentiator from Market Alternatives
5. The functional scope of this scheduler

---

### Table of Contents:
  * [Overview](#Overview) 
  * [Context](#Context)
    * [Coffehouse's Scheduling Problem](#Coffeehouse'sSchedulingProblem)
    * [Problem](#Problem)
    * [Problem Scope](#ProblemScope)
    * [Current Scheduling Process](#CurrentSchedulingProcessforaSemester)
  * [The Coffeehouse Scheduler](#TheCoffeehouseScheduler)
    * [Users](#Users)
    * [Motivation](#Motivation)
    * [Mission](#Mission)
    * [Technical & Functional Scope](#TechnicalandFunctionalScope)

---

## Overview
The Coffeehouse Scheduler simplifies the process for Coffeehouse to schedule employees. The scheduler provides an interface for employees to input their weekly availabilities, and an interface for a manager to use this information to schedule employees in an efficient and satisfactory manner. 

In June, the Coffeehouse Scheduler successfully launched its Alpha testing phase after 10 months of development. Next year, the immediate objective is to build out the scheduler such that it completely replaces the current scheduling process which uses a combination of several Google Sheet documents and disorganized email discussion forum system. 

Overtime, the ultimate goal is to build an autonomous scheduling application that automates at least 90% of the scheduling process, whilst maintaining the correctness and flexbility of Coffeehouse's scheduling process that caters to their heavy logistical demands. Overtime, our team is also looking towards building smart integrations with tools such as Google Calendar to provide a seamless scheduling process for Coffeehouse employees and managers. 


---


## Context
###### *Coffehouse's Scheduling Problem*
Rice Coffeehouse is a student-run business at Rice University that employs over forty employees and serves over 4000 students and faculty. For many at Rice, Coffeehouse serves as a central hub on campus to study, meet friends, and get caffeinated. As a result, Coffeehouse must hire a lot of student employees, formally known as “Keepers of Coffee” (KOC’s, aka baristas), to meet their high demand. 

As a student-run business, student employees often have busy schedules and work part time during the academic year. Given the academic rigor at Rice University, each KOC has a weekly quota of hours that they can work. However, as the 2nd highest grossing coffeeshop in Houston, Coffeehouse has to meet tremendous business demands during peak hours.

Thus, the combination of being a student run business whilst being the 2nd highest grossing coffeeshop adds several layers of complexity to the entire scheduling process -- making it difficult to schedule appropriate shifts for all employees while meeting the required number of employees per hour to keep Coffeehouse running smoothly. 


###### *Problem*

Using a combination of several Google Sheets, Google forms, and email to scheduling employees leads to several issues:

1. Time-consuming and tedious process for the manager to schedule employees
2. Unpleasing process for KOC's to input shift availabilities 
3. Scheduling inefficiencies within the schedule due to visual clutter and rigid data structure of the existing scheduling system 
5. Overall sense of confusion for all parties involved


###### *Problem Scope*

It is important for us to distinguish the difference between the following two problem statements: 

 > 1. How might we create a reliable, flexible, and user-friendly alternative to schedule Coffeehouse employees, while meeting the logistical demands of Coffeehouse's scheduling process? 
 > 
> > **Included in problem scope of Coffeehouse Scheduler**

 > 2. How might we schedule employees such that it caters to the busy academic schedule of KOC's while satisfying the business and logistical demands of Coffeehouse?  
 > 
> > **Excluded in problem scope of Coffeehouse Scheduler**

The first problem is concerned with creating a user-friendly and intuitive alternative to the existing scheduling tools, while the second problem statement is concerned with creating and defining a scheduling process that meets both the business demands of Coffeehouse and the academic schedules of KOC's. 

The problem scope for the Coffeehouse Scheduler will be confined to the first statement. We will be leaving the responsibility and scope of the second problem statement to the Coffeehouse Personnel Manager to define. 

**This tool is not meant to redefine or design a new scheduling process for Coffeehouse. They already have an existing scheduling process that address their problems. They just need a tool to streamline and automate this process.**




---
## The Coffeehouse Scheduler

## Mission and Motivation
We aim to build a reliable, flexible, and user-friendly alternative that streamlines Coffeehouse's complicated and tedious scheduling pipeline into an intuitive 2 step process: collecting employee availability and scheduling employees. 

We approximate that over **45+ hours** is spent on the scheduling process each semester. Our team hopes to reduce this number by **ten-fold** and eventually create an application that automates a large majority of the scheduling process. This way, Coffeehouse can spend more of their time improving campus life and continue contributing towards the unventional and unique culture at Rice University. 

###### Users 
This application is primarily built around the use cases and demands of Coffeehouse's personnel manager. Our secondary end-user would be Coffeehouse employees. 

###### Goals
The immediate objective is to replace Google Sheets as the primary method of scheduling employees via a web application. Later on down the line, we hope to add features which would supercharge the scheduling process, including third-party integration with employee calendars and more. 

Our long term mission is to  automate the process of scheduling employees through efficient scheduling algorithms and a provide robust set of features that would do more than a human could. 

# Market Differentiator
Currently, there exists several market tools that allows organizations to schedule employees, namely
[Sling](https://getsling.com/), [Homebase](https://joinhomebase.com/), Excel, and Google Calendar.

All of these schedulers provide generic, out of the box implementation for scheduling shifts. However, given Coffeehouse's scheduling process, using these tools would require Coffeehouse to design their scheduling process around the set of functionality that these tools provide. The Coffeehouse Scheduler reverses this by designing an application around the set of constraints and functionality of Coffeehouse's scheduling process. In doing so, Coffeehouse doesn't make any compromises in their robust scheduling system and w

## MVP Functionnal Scope

The functional scope of this project and its MVP is focused on streamlining the scheduling pipeline. See [Current Scheduling Process for a Semester](#CurrentSchedulingProcessforaSemester). The goal of the MVP is to replace Google Sheets as a primary tool to collect KOC availability information and schedule KOC's. 

Thus the functional scope of our MVP can be defined and broken down to the following: 

As a KOC, 
* I can input my shift availability 
* I can view my designated shift schedule
* I can view whether other KOC's are available for a shift that I am scheduled for
* I cannot view the availability of other KOC's
* I can trade shifts with other KOC's

As a Coffeehouse Personnel Manager,
* I can view the availabilities of every KOC
* I can view all relevant information to schedule KOC's for a single shift
* I can schedule employees for every shift without violating scheduling rules (overscheduling/underscheduling employees, overscheduling/underscheduling for a shift, etc)
* I can edit the # of employees required for a shift
* I can add and remove employees

## Beyond MVP
In light of Agile principles, this will be TBD when our team reaches this stage. However, you can expect the functional scope to be primarily concerned with automation and third party integrations. 


## Team Organization and Responsibilities

**Product Owner:** Will Mundy & Jeffrey Wang
_Responsibilities:_ 
* Resonsponsible for end to end delivery of this product
* Define roadmap, vision, and strategy for product
* Lead team according to roadmap, plan scrums & sprints, perform code review, make high-level product decisions

**Scrum Master:** Rotational
_Responsibilities:_ 
* Takes notes at scrum
* Responsible for managing the Zenhub board for the scrum & sprint (stories)
* Responsible for removing blockers for team
* Responsible for managing and updating documentation 

**Developers:** Will Mundy, Jeffrey Wang, Jamie Tan, Justin Fan, Danny Andreini
_Responsibilities:_ 
* Code and particpate in all aspects of product planning and implementation
* Provide ideas which supplement the features laid out in the vision and roadmap, provide insights, feedback, and questions pertaining to product and overall vision, come up with user stories to improve product, make decisions on execution of features

**Stakeholders:** Coffeehouse Personnel Manager (Sydney Garrett) and all KOC's

---

# For Reference: 
## *Coffeehouse's Current Scheduling Process for a Semester*

**2 weeks before a semester begins** (15-20 Hours)

1. Data collection
    The personnel manager sends out a long google form for all employees to fill out their availability. The form collects data from each KOC about their preference (1-4) for each shift as well as their weekly working hour quota. 


2. Spreadsheet Set-Up 
    Once all employees submit their availabilities, the personnel transfers the collected data into normalized tables in a seperate Google Sheet document. The collected information is then manually copied onto seperate Google Sheets, each keeping track of different metrics/rules. On the final google sheet document, the personnel manager manually schedules employees for each shift by referencing several google sheets to ensure all rules are followed. 


3. Fine Tuning
    Once a schedule is finalized, it is sent out via email to employees. There, employees reply to the email about shift changes and shift trades. The personnel manager monitors this email discussion forum closely and manually incorporate the changes. The final schedule is sent out. 

**Semester Begins** (4-5 Hours)
    KOC's check their finalized shifts and arrive for their scheduled shifts. KOC's use email to make shift changes as their academic class schedule often change during the first two weeks (adding / dropping classes). During this time, Coffeehouse also conducts interviews for new hires.

**Two week into the semester** (15-20 hours)
By now, most KOC's have finalized their academic schedule and new hires are introduced to the team. The entire scheduling process is repeated. 
