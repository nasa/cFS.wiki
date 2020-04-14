## New topics:

- Intermediate minor release for NASA-Gateway
- OSAL Feature Freeze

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

1. cFS Bundle [PR#TBD](https://github.com/nasa/cFS/pull/TBD)
2. cFE [PR#TBD](https://github.com/nasa/cFE/pull/TBD)
3. OSAL [PR#TBD](https://github.com/nasa/OSAL/pull/TBD)*
4. PSP [PR#TBD](https://github.com/nasa/OSAL/pull/TBD)
5. cFS-Ground_System [PR#TBD](https://github.com/nasa/cFS-GroundSystem/pull/TBD)

## Review PRs:

### cFE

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


### PSP

### ci_lab


### to_lab


### sch_lab


### sample_app


## Review issues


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
