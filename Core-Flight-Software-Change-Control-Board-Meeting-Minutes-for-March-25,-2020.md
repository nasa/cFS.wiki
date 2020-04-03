# Milestone Tentative Dates

* “End-of-Summer Release”, 2019
  * OSAL Apache 2.0 software release pending OPC approval
    * Approved 5.0 with NOSA, requested re-evaluation for Apache 2.0
  * Rest of the framework (aka “cFE”) released as Apache 2.0
  * Draft VDD Complete
* cfe 7.0.0 – Winter 2020 (really CCB choice)
  * Update date Sometime between after Summer 2020
* “Certifiable framework” - focus for delivery Summer 2020
  * TBD open tickets

## Other topics:

* Shared folder for meeting notes?
  * Not an issue if we are not posting any sensitive/ITAR data/info
  * Action to look into Github as an option
* Removing task list at the end of the agenda.
  * Action - CCB members to review list to check for relevance (Due date ?)
    * Please email Gerardo with any items that should be converted to issues in Github.
  * By and large the group thinks that most of the items are no longer relevant.
* Data call: https://form.jotform.com/200561554287052 
* Github project: https://github.com/orgs/nasa/projects/4

## Tickets needing CCB action/notification

1. Closed: 
* cFS Bundle - https://github.com/nasa/cFS/pull/57
* cFE - https://github.com/nasa/cFE/pull/563
* PSP - https://github.com/nasa/PSP/pull/142

2. Integration Candidate 20200318

* cFS Bundle - https://github.com/nasa/cFS/pull/57
* cFE - https://github.com/nasa/cFE/pull/566 
* OSAL - https://github.com/nasa/OSAL/pull/375 
* sample_app - https://github.com/nasa/sample_app/pull/49
* sample_lib - https://github.com/nasa/sample_lib/pull/16
* cFS-Ground_System - https://github.com/nasa/cFS-GroundSystem/pull/64
* ci_lab - https://github.com/nasa/ci_lab/pull/44

3. Review PRs:
* cFE 
  * Link CFE core with OSAL BSP (Fix #533) https://github.com/nasa/cFE/pull/533 - REVIEWED / APPROVED
* sample_app
  * Release TableAddress (Fix #19) https://github.com/nasa/sample_app/pull/48 - REVIEWED / APPROVED		

4. Review issues
* cFE 
  * App exit failure (#480) https://github.com/nasa/cFE/issues/480
  * cFE_ES_RunLoop ExecutionCounter https://github.com/nasa/cFE/issues/567

    Discussed if we should have CFE_ES_RunLoop invoke CFE_ES_IncrementTaskCounter and increment the counter of the task that called it or just update the documentation to say not to call Runloop from a childtask.
    1. General concensus was to do both.  
      a. Will remove a race condition
      b. Simplify code 
      c. Ensure users to do attempt to call CFE_ES_RunLoop from a child task.
    2. Action to update CFE Developers Guide to clarify use cases for both CFE_ES_RunLoop & CFE_ES_IncrementTaskCounter
	
* osal
  * OS_Socket Accept Fails (#349) https://github.com/nasa/osal/issues/349 - APPROVED
  * Unit Test for OSAL network code (#373) https://github.com/nasa/osal/issues/373 - APPROVED

ADDED ISSUE - vxworks osapi.c OS_Milli2Ticks() problems #104
https://github.com/nasa/osal/issues/104 - APPROVED

General Discussion:
1. Talked about coming up with a “update checklist” for API developers:
  a. UTs
  b. Functional Tests
  c. Coverage Test
  d. Requirements
  e. Documentation
2. Jake is going to submit a pull request to deprecate several issues.  I wasn’t fast enough to grab all of the issue numbers but it looked like you commented on all the applicable ones.
3. There was a lengthy discussion about an email chain…I jumped off before they finished.

***

## Invite list

| Name        | Role      | Tickets  | Org      | Present |
|-------------|-----------|----------|----------|---------|
| Leor Bleier | Developer | [556](https://github.com/nasa/cFE/issues/556); [559](https://github.com/nasa/cFE/issues/559) | GSFC\582 | x       |

Name	Role	Tickets	Org	Present
* GSFC
  * Jacob Hageman (cFS Framework Lead) x
  * Jonathan Wilmot (cFS Architect)
  * Alan Cudmore (cFS Architect) x
  * Gerardo Cruz-Ortiz (cFS Management) x
  * Dan Knutsen (cFS Developer) x
  * Jay Czarnecki (Software Process Imp) x
  * Beth Timmons (GSFC Apps) x
  * Dwaine Molock (Project Developer) x
  * Anhelina Yurkova (cFS Test Automation)
* JSC
  * Steve Duran	(PSP, OSAL Developer)
  * Ron Maglothin (Lunar CATALYST Developer)
  * Allen Brown	(AES Developer)
  * Thomas Brain (AES Integration)
  * Tam Ngo	AES Lead			x
  * Carrejo, Daniel	Systems			
  * Schlesinger, Adam	Avionics and Software			
  * Thad Flemming
* ARC
  * Chris Knight (SBN Developer & Research) x
  * Joseph (Pat) Castle				
  * Michael Scott				
  * Craig Pires				
* LaRC
  * Chris Thames (Lead/FSW Management) x
  * Noah Ryan (Software Developer)
* MSFC
  * Deanna Whitehead
  * Stefanie Justice
  * Lisa Vanderaar (Software lead)
* GRC
  * Joe Hickey (cFS Developer) x
* IV&V
  * Matt Grubb (SmallSat baseline, build testing)
* JHU/APL
  * Chris Monaco
* Guest
  * Dave McComas (GSFC)