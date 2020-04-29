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

## In-process Integration Candidate: 2020-04-22

- cFS Bundle PR #TBD
- [cFE PR #635](https://github.com/nasa/cFE/pull/649)
  - Conflicts: [cFE PR#624](https://github.com/nasa/cFE/pull/624)
-  [OSAL PR #440](https://github.com/nasa/osal/pull/440)
  - Conflicts: [OSAL PR#427](https://github.com/nasa/osal/pull/427)  
-  [sample_app PR #440](https://github.com/nasa/osal/pull/440)
-  [sample_lib PR #22](https://github.com/nasa/sample_lib/pull/22)
-  [elf2cfetbl PR #40](https://github.com/nasa/elf2cfetbl/pull/40)



## Review PRs:

### cFE

1. [PR #492](https://github.com/nasa/cFE/pull/492) Unit test macros and example use with SB
> Approved
2. [PR #638](https://github.com/nasa/cFE/pull/638) Fix #399, Deprecate decompress
> Approved
3. [PR #639](https://github.com/nasa/cFE/pull/639) Fix #639, Remove ES_APP_DEBUG functionality
4. [PR #640](https://github.com/nasa/cFE/pull/640) Fix #637, Remove old CFE_ARINC653-related tests
> Approved
5. [PR #642](https://github.com/nasa/cFE/pull/642) Fix #641, string operations on GCC9
> Approved
6. [PR #645](https://github.com/nasa/cFE/pull/645) Fix #484, Deprecate shell output command
> Approved
7. [PR #647](https://github.com/nasa/cFE/pull/647) Fix #523, SB Subscription report control on separate MID 
> Approved


#### Fast Tracked

### OSAL
No new PRs

### PSP

8. [PR #157](https://github.com/nasa/PSP/pull/157) Fix #156, termination on strncpy
> Approved

### ci_lab
No new PRs

### elf2cfetbl
9. [PR #38](https://github.com/nasa/elf2cfetbl/pull/38) Fix #37, termination on strncpy
> Approved
10. [PR #39](https://github.com/nasa/elf2cfetbl/pull/38) Fix typos
> Approved

### sample_app
11. [PR #61](https://github.com/nasa/sample_app/pull/61) Fix #60, incorrect conversion specifier
> Approved

### sample_lib
No new PRs

### sch_lab
No new PRs

### to_lab
12. [PR #31](https://github.com/nasa/to_lab/pull/31)  Fix #30, fixes for doxygen warning
> Approved
13. [PR #35](https://github.com/nasa/to_lab/pull/35) Fix #34, Deprecate shell tlm subscription
> Approved

### cFS-GroundSystem
14. [PR #77](https://github.com/nasa/cFS-GroundSystem/pull/77) Fix #76, warnings on strncpy
> Approved
15. [PR #78](https://github.com/nasa/cFS-GroundSystem/pull/78) Fix typos
> Approved

### cFS Bundle
16. [PR #73](https://github.com/nasa/cFS/pull/73) Fix #72, LGTM build now omits deprecated code
> Approved

## Issues

### cFE
17. [#543](https://github.com/nasa/cFE/issues/523) SB subscription reporting request messages out of family
18. [#643](https://github.com/nasa/cFE/issues/643) Add "special" ES shell commands as real commands
> Approved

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
