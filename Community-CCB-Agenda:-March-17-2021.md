# Announcements

- Directory Refactor and standard-style changes are in cFE!! Thanks to everyone who attended the splinter last week!

  - @jphickey, @skliper, @acudmore, @dmcomas, @zanzaben, @jwilmot, @mattgrubb and many others!
  - Creating two new tags as snapshots to help with the transition post directory change and post format change: cFE v7.0.0-eval-1 and eval-2

# Items for Discussion

## Community Contributions

[cFS-GroundSystem PR #166](https://github.com/nasa/cfs-groundsystem/issues/166) Fix #165, Updated TBL and SB tlm for an operational TLM display - @evanfitzgerald

## @skliper

### cFS-38 Related Items
> all these Fasttracked

[osal PR #890](https://github.com/nasa/osal/issues/890) Fix #875, Move copyblock size to define

[osal PR #891](https://github.com/nasa/osal/issues/891) Fix #873, Remove rogue while loop in OS_DeleteAllObjects

[osal PR #892](https://github.com/nasa/osal/issues/892) Fix #868, Use quotes for local includes

[osal PR #894](https://github.com/nasa/osal/issues/894) _FastTrack_ Fix #854, Const correct input pointers

[osal PR #895](https://github.com/nasa/osal/issues/895) _FastTrack_ Fix #851, Remove duplicate network prototypes

[osal PR #896](https://github.com/nasa/osal/issues/896) _FastTrack_ Fix #842, Remove NULL redefine

### Other Items

[cFE #1190](https://github.com/nasa/cfe/issues/1190) CFE_MSG_GetSize doesn't initialize size on failure - static analysis
> Discussion: See comment in ticket https://github.com/nasa/cfe/issues/1194

[cFE #1215](https://github.com/nasa/cfe/issues/1215) Clean up ES task/app registration
> Approved (CCB: if we are going to do it, do it now. No hard objects, lets remove)

[cFE #1195](https://github.com/nasa/cfe/issues/1195) EVS_GenerateEventTelemetry doesn't handle vsnprintf error cases
> Approved

[cFE #1194](https://github.com/nasa/cfe/issues/1194) CFE_ES_CheckCounterIdSlotUsed doesn't handle error case (NULL dereference) - static analysis warning
> See cFE #1190 above

[cFE PR #1230](https://github.com/nasa/cfe/issues/1230) Fix #1208, Cast isspace input to unsigned char
> Approved

[cFE PR #1231](https://github.com/nasa/cfe/issues/1231) Fix #1204, Use mask instead of cast to alter value
> Approved

[osal PR #893](https://github.com/nasa/osal/issues/893) _FastTrack_ Fix #859, Consolidate duplicated switch in OS_SocketOpen_Impl
> Approved

[cFE PR ##1232](https://github.com/nasa/cfe/issues/1232) _FastTrack_ Fix #1200, Resolve type issues with CFE_ES_FileWriteByteCntErr and CFE_TBL_FindTableInRegistry
> Approved

[cFE PR #1228](https://github.com/nasa/cfe/issues/1228) Fix #1221, Use quotes for local includes
> Approved

[PSP PR #272](https://github.com/nasa/psp/issues/272) Fix #265, Use quotes for local includes
> Approved

[sample_lib PR #54](https://github.com/nasa/sample_lib/issues/54) Fix #51, Use quotes for local includes
> Approved

[sample_app PR #134](https://github.com/nasa/sample_app/issues/134) Fix #133, Use quotes for local includes
> Approved

## @zanzaben

[cFE PR #1193](https://github.com/nasa/cfe/issues/1193) Fix #1033, remove false child tasks statement.
> Approved

[cFE PR #1220](https://github.com/nasa/cfe/issues/1220) Fix #590, Clarify the documentation on SB MsgId
> Approved

[osal PR #840](https://github.com/nasa/osal/issues/840) Fix #416, add shell functional test
> Approved (small fix noted)

[osal PR #914](https://github.com/nasa/osal/issues/914) Fix #752, Utilize UTASSERT_CASETYPE_NA to report OS_ERR_NOT_IMPLEMENTED
> Approved

[sample_app PR #132](https://github.com/nasa/sample_app/issues/132) Fix #131, add context to the values for MsgIDs
> Approved

## @jphickey

### cFS-38 Related Items

[cFE PR #1225](https://github.com/nasa/cFE/pull/1225) Fix #1224, reinstate recipes for coverage test
> Added during meeting. Approved.

[osal PR #897](https://github.com/nasa/osal/issues/897) Fix #855, check against FD_SETSIZE in bsd-select
> Approved.

[osal PR #898](https://github.com/nasa/osal/issues/898) Fix #857, correct interval calculation in DoSelect
> Approved.

[osal PR #902](https://github.com/nasa/osal/issues/902) Fix #858, add check for EAGAIN in addition to EINTR
> Approved.

[osal PR #908](https://github.com/nasa/osal/issues/908) Fix #861, compile time assert for sockaddr size
> Approved. Small change noted.

[osal PR #909](https://github.com/nasa/osal/issues/909) Fix #862, comments describing select after connect
> Approved.

[osal PR #910](https://github.com/nasa/osal/issues/910) Fix #863, check/report fcntl status
> Approved.

[osal PR #903](https://github.com/nasa/osal/issues/903) Fix #867, better error translation for ESPIPE errno
> Approved.

[osal PR #901](https://github.com/nasa/osal/issues/901) Fix #869, rename OS_U32ValueWrapper_t
> Approved.

[osal PR #900](https://github.com/nasa/osal/issues/900) Fix #876, break up logic in return statement
> Approved.

[osal PR #905](https://github.com/nasa/osal/issues/905) Fix #882, make module comment same as other services
> Approved.

[osal PR #899](https://github.com/nasa/osal/issues/899) Fix #883, remove unreachable test
> Approved.

[osal PR #906](https://github.com/nasa/osal/issues/906) Fix #886, return moduleInfoGet error
> Approved.

[osal PR #907](https://github.com/nasa/osal/issues/907) Fix #889, report timer_gettime error
> Approved.

### Others

[cFE #1198](https://github.com/nasa/cfe/issues/1198) Argument checks in internal functions (CFE_SB_TransmitMsgValidate, etc)

### FastTracked

[cFE PR #1210](https://github.com/nasa/cfe/issues/1210) Fix #1207, Add wrapper targets to simplify app builds<br>
[to_lab PR #91](https://github.com/nasa/to_lab/issues/91) Fix #90, Use cfe.h header file

## @arieladams

[cFS PR #202](https://github.com/nasa/cFS/pull/202) Fix #201, Create Changelog GitHub Actions Workflow
> Approved

[cFS PR #218](https://github.com/nasa/cFS/pull/218) Fix #208, Add Writing High Quality Code
> Approved

[cFS PR #220](https://github.com/nasa/cFS/pull/220) Fix #209, Add Checklist to Bug Report Template
> Will be some additional discussion

[cFS PR #221](https://github.com/nasa/cFS/pull/221) Fix #210, Add Checklist to Feature Request Template
> Approved

[cFS PR #222](https://github.com/nasa/cfs/issues/222) Fix #211, Add Checklist To Pull Request Template
> Approved

[cFS PR #217](https://github.com/nasa/cfs/issues/217) Fix #216, Create Separate Document for Code of Conduct
> Approved

### Contributing Guides
> aligns with the @arieladams ones above 

[cfe PR #1227](https://github.com/nasa/cfe/issues/1227)

[osal PR #912](https://github.com/nasa/osal/issues/912)

[psp PR #271](https://github.com/nasa/psp/issues/271)

[sample_app PR #136](https://github.com/nasa/sample_app/issues/136)

[sample_lib PR #53](https://github.com/nasa/sample_lib/issues/53)

[sch_lab PR #73](https://github.com/nasa/sch_lab/issues/73)

[to_lab PR #94](https://github.com/nasa/to_lab/issues/94)

[ci_lab PR #81](https://github.com/nasa/ci_lab/issues/81)

[tblcrctool PR #47](https://github.com/nasa/tblcrctool/issues/47)

[elf2cfetbl PR #77](https://github.com/nasa/elf2cfetbl/issues/77)

[cfs-groundsystem PR #170](https://github.com/nasa/cfs-groundsystem/issues/170)

# Invite list

> [P] = Present today

## Invite list 18

* GSFC
  * Jacob Hageman (cFS Framework Lead) [P]
  * Jonathan Wilmot (cFS Program Manager) [P]
  * Alan Cudmore (cFS Architect)  [P]
  * Gerardo Cruz-Ortiz (cFS Management) [P]
  * Dan Knutsen (cFS Developer)   [P]
  * Jay Czarnecki (Software Process Imp)  [P]
  * Beth Timmons (GSFC Apps)  [P]
  * Dwaine Molock (Project Developer) 
  * Anhelina Yurkova (cFS Test Automation) [P]
  * Leor Bleier (cFS Developer)
  * Ariel Adams  [P]
  * Olanrewaju Amoo  [P]
  * Emily Anderson  [P]
  * Alex Campbell  [P]
  * Steve Seeger  [P]
  * Elaine Gunter (Code 372)  [P]

* JSC
  * Steve Duran	(PSP, OSAL Developer)
  * Ron Maglothin (Lunar CATALYST Developer)
  * Allen Brown	(AES Developer)
  * Thomas Brain (AES Integration)
  * Tam Ngo	AES Lead			
  * Carrejo, Daniel	Systems			
  * Schlesinger, Adam	Avionics and Software			
  * Thad Flemming
  * Jonathan Brandenburg  [P]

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
  * Joe Hickey (cFS Developer)  [P]
* IV&V
  * Matt Grubb (SmallSat baseline, build testing) [P]
* JHU/APL
  * Chris Monaco
* Guest
  * Dave McComas (GSFC)
