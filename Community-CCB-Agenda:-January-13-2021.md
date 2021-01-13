## Announcements

- Website Design [User Feedback Form](https://forms.office.com/Pages/ResponsePage.aspx?id=WNQFcL5FrkiBQNQ9qW3Re6FX0HtuTB5Egrn85VPGh55UREc1N1JWUzFZVzVDT1kzUlFKSjFDRjFMQy4u) (NASA Internal Only)

- PRs that have dependencies: Please mention it in the "additional context" section of the template.

- Get access to NEW ZenHub Dashboard: <https://app.zenhub.com/workspaces/cfs-5f52a413a715c20022728815/board>

## Integration Candidate

IC 2021-01-12

- Bundle <https://github.com/nasa/cfs/issues/174>
  - cFE <https://github.com/nasa/cfe/issues/1088>  
  - osal <https://github.com/nasa/osal/issues/750>  
  - psp <https://github.com/nasa/PSP/pull/240>

## Items for Discussion


### @zanzaben
> All these Approved

- [cFE PR #1053](https://github.com/nasa/cfe/issues/1053) Fix #1052, Refactor UT_ClearForceFail to UT_ClearDefaultReturnValue

- [OSAL PR #694](https://github.com/nasa/osal/issues/694) Fix #591, add test teardown failure to test summary

- [OSAL PR #739](https://github.com/nasa/osal/issues/739) Fix #692, fix or statements

- [OSAL PR #748](https://github.com/nasa/osal/issues/748) *WIP* Fix #699 format printf correctly

- [OSAL PR #749](https://github.com/nasa/osal/issues/749) *WIP* Fix #685 change file create to use read write

- [PSP PR #229](https://github.com/nasa/psp/issues/229) Fix #228, Refactor UT_ClearForceFail to UT_ClearDefaultReturnValue

- [sample_app PR #116](https://github.com/nasa/sample_app/issues/116) Fix #115, Refactor UT_ClearForceFail to UT_ClearDefaultReturnValue

- *MERGED* [OSAL PR #756](https://github.com/nasa/osal/issues/756) Fix #755, resolve subtasks not ending on time
> Approved. Will have follow-up detailed review with Joe Hickey

### @skliper
> All these Approved

- [cFE Issue #905](https://github.com/nasa/cfe/issues/905) Fix #903, Add CFE_SB_GetUserData padding check

- [cFE PR #1075](https://github.com/nasa/cfe/issues/1075) Fix #1074, Refactor CFE_TIME_RegisterSynchCallback

- [cFE PR #1077](https://github.com/nasa/cfe/issues/1077) Fix #488, Pad msg headers to 64 bit

- [cFE PR #1083](https://github.com/nasa/cfe/issues/1083) Fix #793, Clarify restart/reload app behavior

- [cFE PR #1084](https://github.com/nasa/cfe/issues/1084) Fix #877, Remove duplicate CFE_MISSION_REV define

- [cFE PR #1085](https://github.com/nasa/cfe/issues/1085) Fix #901, Remove UT_CheckForOpenSockets references

- [OSAL PR #754](https://github.com/nasa/osal/issues/754) Fix #753, Remove UT_CheckForOpenSockets

- [PSP PR #235](https://github.com/nasa/psp/issues/235) Fix #126, Refactor CFE_PSP_ModuleType_t enum
> Approved with one change (Invalid should stay zero).

- [cFS-GroundSystem PR #145](https://github.com/nasa/cfs-groundsystem/issues/145) Fix #144, Pad cmdUtil header to 64 bit boundary

- [cFS-GroundSystem PR #148](https://github.com/nasa/cfs-groundsystem/issues/148) Fix #147, Pad GUI headers to 64 bit boundary

- *MERGED* [cFE PR #1067](https://github.com/nasa/cfe/issues/1067) Fix #260, Remove unused network_includes.h

- *MERGED* [cFE PR #1082](https://github.com/nasa/cfe/issues/1082) Fix #1081, Correct deprecation directive typo

### @jphickey

- [cFE PR #1072](https://github.com/nasa/cfe/issues/1072) Fix #1070, patch PSP include directory reference
> Approved

- [cFE PR #1091](https://github.com/nasa/cfe/issues/1091) Fix #1090, UT event check bounds
> Approved

- [osal PR #735](https://github.com/nasa/osal/issues/735) Fix #429, OS_time_t with single tick counter
> Approved

- [cFE PR #1092](https://github.com/nasa/cfe/issues/1092) Fix #1073, software bus locking
> From ticket: The root cause of the mysterious message delivery issues was tracked down to inconsistent locking. When running on multi core systems a variety of buffer corruption issues were observed. This fix is really a rework of all CFE SB API implementations toward the goal of more consistent locking patterns to solve this issue. See ticket for description of this signifiant effort.
Several discussion lints added to comment in ticket.
Also link this to "SB: remove AppName (and PipeName?) from CFE_SB_PipeD_t #287"

# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect)  [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer)  [P]
  - Jay Czarnecki (Software Process Imp)  [P]
  - Beth Timmons (GSFC Apps) [P]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation)  [P]
  - Olanrewaju Amoo  [P]
  - Steven Seeger  [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams  [P]
  - Alex Campbell  [P]
  - Alan Gibson
  - Emily Anderson  [P]
  - Rhonda Whitelocke (Code 372)
  - Elaine Gunter (Code 372) [P]

## NASA-JSC

  - Steve Duran, PSP and OSAL Developer
  - Ron Maglothin, Lunar CATALYST Developer
  - Allen Brown, AES Developer
  - Thomas Brain, AES Integration
  - Tam Ngo, AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Fleming
  - Jonatahn Brandenburg

## NASA-ARC

  - Chris Knight(@CDKnight), SBN Developer & Researcher [P]
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

## LaRC

  - Chris Thames, Lead/FSW Management
  - Noah Ryan, Software Developer

## MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar, Software lead

## GRC
  - Joe Hickey(@jphickey), cFS Developer [P]

## IV&V

  - Matt Grub, SmallSat baseline and build testing

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
