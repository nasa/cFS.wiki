## New topics:

- [ ] Intermediate minor release for NASA-Gateway
- OSAL Feature Freeze: 38 milestone 5.1 issues
  - unit test: 9
  - doc: 2
  - code: 12
    - need assignment: 2
    - work in progress: 7
    - static analysis warnings: 3
  - pull request (linked:pr, - for not): 15
- Reminder: Use the `ready for CCB` label to help us build the agenda
- Propose New Labels:
  - `NASA`: To prioritize issues and PRs needed by a NASA project
  - `unit test`: To identify unit-test related issues


### Relevant Links
- How are you using cFS?: https://form.jotform.com/200561554287052
- GitHub project board: https://github.com/orgs/nasa/projects/4 (only accessible to cFS team members)


## Closed Integration Candidate: 2020-04-01

1. cFS Bundle [PR#57](https://github.com/nasa/cFS/pull/57)
2. cFE [PR#566](https://github.com/nasa/cFE/pull/586)
3. OSAL [PR#408](https://github.com/nasa/OSAL/pull/408)*
4. PSP [PR#151](https://github.com/nasa/OSAL/pull/151)
5. cFS-Ground_System [PR#69](https://github.com/nasa/cFS-GroundSystem/pull/69)

*[OSAL PR#396](https://github.com/nasa/osal/pull/396) doesn't work with current cFE using OMIT_DEPRECATED. --> fixed by Fast-Tracking [cFE PR#595](https://github.com/nasa/cFE/pull/595)*

## In-Progress Integration Candidate: 2020-04-08

1. cFS Bundle [PR #66](https://github.com/nasa/cFS/pull/66)
2. cFE [PR #615](https://github.com/nasa/cFE/pull/615) *See (a)*
3. OSAL [PR #417](https://github.com/nasa/osal/pull/417) *See (b)*
4. PSP [PR #153](https://github.com/nasa/PSP/pull/153)

*(a) Fast-Tracked [cFE PR #613](https://github.com/nasa/cFE/pull/613) Fix #612, Update coverage compile/link flag options*

*(b) Waiting on detailed review of [OSAL PR #404](https://github.com/nasa/osal/pull/404)*

## Review PRs:

### cFE

0. [PR #605](https://github.com/nasa/cFE/pull/605) Fix #494
1. [PR #602](https://github.com/nasa/cFE/pull/602) Fix #263, Consistent use of MsgId types
2. [PR #588](https://github.com/nasa/cFE/pull/588) Fix #583, CFE_ES startup table
3. [PR #584](https://github.com/nasa/cFE/pull/584) Fix #335: Shell unsigned pkt length bug
4. [PR #577](https://github.com/nasa/cFE/pull/577) Fix #344, Remove mission/platform include dirs
5. [PR #582](https://github.com/nasa/cFE/pull/582) Fix #580, Deprecate CFE_OS_ abstracted error codes
6. [PR #578](https://github.com/nasa/cFE/pull/578) Fix #240, removes MESSAGE_FORMAT_IS_CCSDS ifdefs from code
7. [PR #575](https://github.com/nasa/cFE/pull/575) Fix #88, Updates comments to note that the length limit of OS_MAX_PATH_LEN and OS_MAX_API_NAME includes null terminator
8. [PR #598](https://github.com/nasa/cFE/pull/598) Fix #295, Resolve app table scanning race conditions
9. [PR #605](https://github.com/nasa/cFE/pull/605) Fix #494, Updates CFE_SB_GetLastSenderID to check if message has been sent on pipe
10. [PR #474](https://github.com/nasa/cFE/pull/474) CMake: minor changes to improve the CLion IDE CMake experience


### OSAL

0. [PR #418](https://github.com/nasa/osal/pull/418) Fix #354, Split out shell API
1. [PR #414](https://github.com/nasa/osal/pull/414) Fix #368, Deprecate os_fs_err_name_t
2. [PR #415](https://github.com/nasa/osal/pull/415) Fix #366, Deprecated exception handling APIs
3. [PR #411](https://github.com/nasa/osal/pull/411) Fix #407, Resolve doxygen warnings for main doc
4. [PR #398](https://github.com/nasa/osal/pull/398) Fix #88, Add test for name too long and update comments
5. [PR #409](https://github.com/nasa/osal/pull/409) Fix #377, #390, #392, osal select API unit tests and fixes
6. [PR #406](https://github.com/nasa/osal/pull/406) Fix #12, Comment update to correct for microseconds not always rounding up...

### PSP
1. [PR #147](https://github.com/nasa/PSP/pull/147) Fix #76, Microsec conversion lost resolution
2. [PR #152](https://github.com/nasa/PSP/pull/152) Fix #150, update doxygen comments to fix warnings

### ci_lab
No new PRs

### sample_app
No new PRs

### sch_lab
No new PRs

### to_lab
No new PRs

### cFS-GroundSystem

1. [PR #60](https://github.com/nasa/cFS-GroundSystem/pull/60) Fix #59, Update cmd and tlm definitions to match code
2. [PR #68](https://github.com/nasa/cFS-GroundSystem/pull/68) Fix #67, Remove mission_inc reference
3. [PR #575](https://github.com/nasa/cFE/pull/575) Fix #88, Updates comments to note that the length limit of OS_MAX_PATH_LEN and OS_MAX_API_NAME includes null terminator
4. [PR #73](https://github.com/nasa/cFS-GroundSystem/pull/73) Fix #9, Convert Guide-GroundSystem.txt file content to Markdown...
5. [PR #70](https://github.com/nasa/cFS-GroundSystem/pull/70) Remove .DS_Store file, add this file to `.gitignore`.


### cFE
1. [#609](https://github.com/nasa/cFE/issues/609) EVS "CFE_PLATFORM_EVS_LOG_ON" option unit test failure
2. [#612](https://github.com/nasa/cFE/issues/612) Unit tests need to link with UT_COVERAGE_COMPILE_FLAGS/UT_COVERAGE_LINK_FLAGS
3. [#603](https://github.com/nasa/cFE/issues/603) CFE_EVS_SendEvent stub should provide full context

### cFS Bundle
1. [#65](https://github.com/nasa/cFS/issues/65) Add build verification scripts (CTF based)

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
