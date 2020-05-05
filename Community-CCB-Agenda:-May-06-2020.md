## New topics

- Limiting the number of items to discuss at the CCB
  - It's important to value our time. If we finish the agenda early then we can pick up any extra topics.
  - This will also force us to Fast Track any trivial challenges
  - Fast track documentation changes? (Straight to `master`?)
> Will continue to discuss.
- Trying to limit cross-repository breaking changes. Can we use something like [feature toggles](https://martinfowler.com/articles/feature-toggles.html)?
- Labels Update: Removed spaces in
  - `CCB-FastTrack`
  - `CCB-YYYYMMDD`
  - `IC-YYYYMMDD`
- Combine Issue and PR sections in agenda?
> This is so we can go on a repo-by-repo basis in the CCB. Will organize agenda that way next week.

### Reminders
- Use draft pull request feature as default
- Use code owners feature: https://github.blog/2017-07-06-introducing-code-owners/

### Relevant Links
- How are you using cFS?: https://form.jotform.com/200561554287052
- GitHub project board: https://github.com/orgs/nasa/projects/4 (only accessible to cFS team members)


## Closed Integration Candidate: 2020-04-15

- cFS Bundle [PR #66](https://github.com/nasa/cFS/pull/)
- cFE [PR #615](https://github.com/nasa/cFE/pull/)
- OSAL [PR #417](https://github.com/nasa/osal/pull/)
- PSP [PR #153](https://github.com/nasa/PSP/pull/)

*Shoutout to Jake and Joe for helping with the conflicts and debugging integration challenges.*

## Closed Integration Candidate: FAST Track
Had to remove Joe's big PR from IC-2020-04-22 due to conflicts. We rebased and merged as [OSAL PR #443](https://github.com/nasa/cFE/pull/443)

[cFS Bundle PR #78](https://github.com/nasa/cFS/pull/78)
[cFE PR #672](https://github.com/nasa/cFE/pull/672)
[OSAL PR #444](https://github.com/nasa/osal/pull/444)

## Closed Integration Candidate: 2020-04-22

- [cFS Bundle PR #74](https://github.com/nasa/cFS/pull/74)
- [cFE PR #635](https://github.com/nasa/cFE/pull/649)  
- [OSAL PR #440](https://github.com/nasa/osal/pull/440)
  - Removed [OSAL PR #427](https://github.com/nasa/osal/pull/427), now included in [FastTracked IC](https://github.com/nasa/cFE/pull/672)
- [sample_app PR #440](https://github.com/nasa/osal/pull/440)
- [sample_lib PR #22](https://github.com/nasa/sample_lib/pull/22)
- [elf2cfetbl PR #40](https://github.com/nasa/elf2cfetbl/pull/40)

## In-progress Integration Candidate: 2020-04-29

- [cFS Bundle PR #TBD](https://github.com/nasa/cFS/pull/)
- [cFE PR #TBD](https://github.com/nasa/cFE/pull/)  
- [OSAL PR #TBD](https://github.com/nasa/osal/pull/)
- [sample_app PR #TBD](https://github.com/nasa/osal/pull/TBD)
- [sample_lib PR #TBD](https://github.com/nasa/sample_lib/pull/TBD)
- [elf2cfetbl PR #TBD](https://github.com/nasa/elf2cfetbl/pull/TBD)

## Review PRs:

### cFE

[PR #653](https://github.com/nasa/cFE/pull/653) Fix #411, rework exception handling in CFE
[PR #660](https://github.com/nasa/cFE/pull/660) Fix #583, ES start table
[PR #662](https://github.com/nasa/cFE/pull/662) Fix #488, Remove compiler added padding in tlm packets
[PR #668](https://github.com/nasa/cFE/pull/668) 
Fix #551, Remove duplicate CFE_TIME_Local1HzISR prototype
[PR #669](https://github.com/nasa/cFE/pull/669) Fix #661 - TBL events update
[PR #670](https://github.com/nasa/cFE/pull/670) Fix #519, Deprecate CFS/FS time conversion APIs


### OSAL

[PR #441](https://github.com/nasa/osal/pull/441) Fix #435, fix string manipulations to avoid warnings

### PSP

[PR #159](https://github.com/nasa/PSP/pull/159) Fix #158, Implement exception storage in PSP #159 

### ci_lab
No new Items

### sch_lab
No new Items

### to_lab
No new Items

### sample_app

[PR #58](https://github.com/nasa/sample_app/pull/58) Fix #45, Refactor to implement command and utility functions in separate files

### sample_lib
No new Items

### elf2cfetbl
No new Items

### cFS-GroundSystem
[PR #84](https://github.com/nasa/cFS-GroundSystem/pull/84) Fix #83, Add event type and ID to message

### cFS Bundle
[PR #80](https://github.com/nasa/cFS/pull/80) Fix #79, Add sleep after script to avoid truncated log

## Invite list

* GSFC
  * Jacob Hageman (cFS Framework Lead)
  * Jonathan Wilmot (cFS Program Manager)
  * Alan Cudmore (cFS Architect)
  * Gerardo Cruz-Ortiz (cFS Management)
  * Dan Knutsen (cFS Developer)
  * Jay Czarnecki (Software Process Imp)
  * Beth Timmons (GSFC Apps)
  * Dwaine Molock (Project Developer)
  * Anhelina Yurkova (cFS Test Automation)
  * Leor Bleier (cFS Developer)

* JSC
  * Steve Duran	(PSP, OSAL Developer)
  * Ron Maglothin (Lunar CATALYST Developer)
  * Allen Brown	(AES Developer)
  * Thomas Brain (AES Integration)
  * Tam Ngo	AES Lead			
  * Carrejo, Daniel	Systems			
  * Schlesinger, Adam	Avionics and Software			
  * Thad Flemming
* ARC
  * Chris Knight (SBN Developer & Research)
  * Joseph (Pat) Castle				
  * Michael Scott				
  * Craig Pires				
* LaRC
  * Chris Thames (Lead/FSW Management)
  * Noah Ryan (Software Developer)
* MSFC
  * Deanna Whitehead
  * Stefanie Justice
  * Lisa Vanderaar (Software lead)
* GRC
  * Joe Hickey (cFS Developer)
* IV&V
  * Matt Grubb (SmallSat baseline, build testing)
* JHU/APL
  * Chris Monaco
* Guest
  * Dave McComas (GSFC)
