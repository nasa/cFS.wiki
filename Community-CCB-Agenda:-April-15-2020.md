## New topics:

- Intermediate minor release for NASA-Gateway
- OSAL Feature Freeze: 38 milestone 5.1 issues
  - unit test: 9
  - doc: 2
  - code: 12
    - need assignment: 2
    - work in progress: 7
    - static analysis warnings: 3
  - pull request (linked:pr, - for not): 15
> Notes from CCB meeting: OSAL 5.1 Release is going out: Will include tickets with tag OSAL 5.1.
Cutoff for these code changes: Jake proposed a two-week cut-off from today.
Others will be targeted for the following release.
Likely going to need additional CCBs over next two weeks to process all these in time for release.
Jake: Anything that is NOT ready for discussion, I am tagging it explicitly.
Gerardo: working on a github action that handles labelling.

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

1. [PR #605](https://github.com/nasa/cFE/pull/605) Fix #494 
> Notes from CCB meeting: APPROVED
2. [PR #602](https://github.com/nasa/cFE/pull/602) Fix #263, Consistent use of MsgId types
> Notes from CCB meeting: APPROVED
3. [PR #588](https://github.com/nasa/cFE/pull/588) Fix #583, CFE_ES startup table 
> Notes from CCB meeting: Decided to give Jonathan an action to review this one with the community (non-optional table services). This will require enough time that we should target this for the next release¬ (after OSAL 5.1)
4. [PR #584](https://github.com/nasa/cFE/pull/584) Fix #335: Shell unsigned pkt length bug
> Notes from CCB meeting: APPROVED
5. [PR #577](https://github.com/nasa/cFE/pull/577) Fix #344, Remove mission/platform include dirs 
> Notes from CCB meeting: APPROVED
6. [PR #582](https://github.com/nasa/cFE/pull/582) Fix #580, Deprecate CFE_OS_ abstracted error codes
> Notes from CCB meeting: APPROVED
7. [PR #578](https://github.com/nasa/cFE/pull/578) Fix #240, removes MESSAGE_FORMAT_IS_CCSDS ifdefs from code
> Notes from CCB meeting: APPROVED
8. [PR #575](https://github.com/nasa/cFE/pull/575) Fix #88, Updates comments to note that the length limit of OS_MAX_PATH_LEN and OS_MAX_API_NAME includes null terminator
> Notes from CCB meeting: APPROVED
9. [PR #598](https://github.com/nasa/cFE/pull/598) Fix #295, Resolve app table scanning race conditions
> Notes from CCB meeting: APPROVED
10. [PR #605](https://github.com/nasa/cFE/pull/605) Fix #494, Updates CFE_SB_GetLastSenderID to check if message has been sent on pipe
> Notes from CCB meeting: APPROVED
11. [PR #474](https://github.com/nasa/cFE/pull/474) CMake: minor changes to improve the CLion IDE CMake experience
> Notes from CCB meeting: APPROVED


### OSAL

1. [PR #418](https://github.com/nasa/osal/pull/418) Fix #354, Split out shell API
> Notes from CCB meeting: APPROVED (Joe H. to check RTEMS). Will need to be reconciled with #285.
2. [PR #414](https://github.com/nasa/osal/pull/414) Fix #368, Deprecate os_fs_err_name_t
> Notes from CCB meeting: APPROVED
3. [PR #415](https://github.com/nasa/osal/pull/415) Fix #366, Deprecated exception handling APIs
> Notes from CCB meeting: APPROVED
4. [PR #411](https://github.com/nasa/osal/pull/411) Fix #407, Resolve doxygen warnings for main doc
> Notes from CCB meeting: APPROVED
5. [PR #398](https://github.com/nasa/osal/pull/398) Fix #88, Add test for name too long and update comments
> Notes from CCB meeting: APPROVED
6. [PR #409](https://github.com/nasa/osal/pull/409) Fix #377, #390, #392, osal select API unit tests and fixes
> Notes from CCB meeting: APPROVED
7. [PR #406](https://github.com/nasa/osal/pull/406) Fix #12, Comment update to correct for microseconds not always rounding up...
> Notes from CCB meeting: APPROVED

### PSP
1. [PR #147](https://github.com/nasa/PSP/pull/147) Fix #76, Microsec conversion lost resolution
> Notes from CCB meeting: APPROVED
2. [PR #152](https://github.com/nasa/PSP/pull/152) Fix #150, update doxygen comments to fix warnings
> Notes from CCB meeting: APPROVED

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
> Notes from CCB meeting: APPROVED
2. [PR #68](https://github.com/nasa/cFS-GroundSystem/pull/68) Fix #67, Remove mission_inc reference
> Notes from CCB meeting: APPROVED
3. [PR #575](https://github.com/nasa/cFE/pull/575) Fix #88, Updates comments to note that the length limit of OS_MAX_PATH_LEN and OS_MAX_API_NAME includes null terminator
4. [PR #73](https://github.com/nasa/cFS-GroundSystem/pull/73) Fix #9, Convert Guide-GroundSystem.txt file content to Markdown...
> Notes from CCB meeting: APPROVED
5. [PR #70](https://github.com/nasa/cFS-GroundSystem/pull/70) Remove .DS_Store file, add this file to `.gitignore`.
> Notes from CCB meeting: APPROVED


### cFE
1. [#609](https://github.com/nasa/cFE/issues/609) EVS "CFE_PLATFORM_EVS_LOG_ON" option unit test failure
> Notes from CCB meeting: APPROVED (pending architect buy-in)
2. [#612](https://github.com/nasa/cFE/issues/612) Unit tests need to link with UT_COVERAGE_COMPILE_FLAGS/UT_COVERAGE_LINK_FLAGS
> Notes from CCB meeting: APPROVED (already merged)
3. [#603](https://github.com/nasa/cFE/issues/603) CFE_EVS_SendEvent stub should provide full context
> Notes from CCB meeting: OK to add and pass it through

### cFS Bundle
1. [#65](https://github.com/nasa/cFS/issues/65) Add build verification scripts (CTF based)

## Invite list
> Attendees marked with [A]

* GSFC
  * Jacob Hageman (cFS Framework Lead)[A]
  * Jonathan Wilmot (cFS Program Manager)[A]
  * Alan Cudmore (cFS Architect)[A]
  * Gerardo Cruz-Ortiz (cFS Management)[A]
  * Dan Knutsen (cFS Developer)[A]
  * Jay Czarnecki (Software Process Imp)[A]
  * Beth Timmons (GSFC Apps)[A]
  * Dwaine Molock (Project Developer)[A]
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
  * Chris Knight (SBN Developer & Research)[A]
  * Joseph (Pat) Castle				
  * Michael Scott				
  * Craig Pires	[A]			
* LaRC
  * Chris Thames (Lead/FSW Management)[A]
  * Noah Ryan (Software Developer)
* MSFC
  * Deanna Whitehead
  * Stefanie Justice
  * Lisa Vanderaar (Software lead)
* GRC
  * Joe Hickey (cFS Developer)[A]
* IV&V
  * Matt Grubb (SmallSat baseline, build testing)
* JHU/APL
  * Chris Monaco
* Guest
  * Dave McComas (GSFC)
