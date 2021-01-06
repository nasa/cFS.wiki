## Announcements

- Website Design [User Feedback Form](https://forms.office.com/Pages/ResponsePage.aspx?id=WNQFcL5FrkiBQNQ9qW3Re6FX0HtuTB5Egrn85VPGh55UREc1N1JWUzFZVzVDT1kzUlFKSjFDRjFMQy4u) (NASA Internal Only)
- cFS Townhall at the FSW Workshop!

## Integration Candidate

IC 2021-01-05 (FastTrack)

- Bundle <https://github.com/nasa/cFS/pull/172>
  - cFE <https://github.com/nasa/cFE/pull/1066>  
  - osal <https://github.com/nasa/osal/pull/744>  
  - psp <https://github.com/nasa/PSP/pull/234>

See PRs at <https://github.com/orgs/nasa/projects/4?card_filter_query=label%3Accb-fasttrack+label%3Aic-20210105>

## Items for Discussion

### @CDKnight

[cFE PR #1061](https://github.com/nasa/cFE/pull/1061) fix #1055 - CFE_SB_ReceiveBuffer stub returns timeout or empty if buffer
> Will redo the pull based on CCB feedback: keep stub generic.   
[cFE PR #1063](https://github.com/nasa/cFE/pull/1063) Fix #1062, Remove CFE_SB_TimeOut_t typedef
> Approved. Will create a new ticket to change typedef to int32 (not uint32).

### @skliper

- [osal PR #720](https://github.com/nasa/osal/pull/720) Fix #606, Resolve cast-align error in VxWorks OS_TaskGetId_Impl
> Approved. 
- [osal PR #734](https://github.com/nasa/osal/pull/734) Fix #644, Remove alignment macros
> Approved. 
- [osal PR #736](https://github.com/nasa/osal/pull/736) *FastTrack* Fix #712, Replace UT_OS_LOG with UtPrintf #736
> Approved. 

### @jphickey

- [cFE PR #1050](https://github.com/nasa/cFE/pull/1050) Fix #1049, replace OS_fsBlocksFree
> Approved
- [cFE PR #1058](https://github.com/nasa/cFE/pull/1058) Fix #1051, use OSAL time conversion/access methods
> Approved
- [PSP PR #231](https://github.com/nasa/PSP/pull/231) Fix #227, Use OSAL time conversion/access methods
> Approved
- [osal PR #704](https://github.com/nasa/osal/pull/704) Fix #642, 645, 701, 702, 703 - OSAL global table management
> Approved
- [osal PR #709](https://github.com/nasa/osal/pull/709) Fix #580, improve FS_BASED mounts on VxWorks
- [osal PR #723](https://github.com/nasa/osal/pull/723) Fix #429, add OS_time_t access functions
> Approved
- [osal PR #735](https://github.com/nasa/osal/pull/735) Fix #429, OS_time_t with single tick counter
> Approved
- [osal PR #706](https://github.com/nasa/osal/pull/706) Fix #697, use POSIX dir implementation on VxWorks6
> Approved
- [osal PR #711](https://github.com/nasa/osal/pull/711) Fix #471, order of operations for delete all
> Approved
- [osal PR #710](https://github.com/nasa/osal/pull/710) Fix #708, chmod error handling
> Approved
- [osal PR #715](https://github.com/nasa/osal/pull/715)  Fix #445, add pointer parameter checks
> Approved
- [osal PR #716](https://github.com/nasa/osal/pull/716) Fix #544, add pointer check
> Approved
- [osal PR #717](https://github.com/nasa/osal/pull/717) Fix #573, add OS_FileSysStatVolume
> Approved

### @zanzaben

- [osal PR #695](https://github.com/nasa/osal/pull/695) Fix #229, mqueue functional test #695
> Approved
- [osal PR #725](https://github.com/nasa/osal/pull/725) Fix #724, rename ut clear force fail
> Approved
- [osal PR #733](https://github.com/nasa/osal/pull/733) Fix #732, change uint32 to size_t
> Approved
- [osal PR #739](https://github.com/nasa/osal/pull/739) Fix #692, fix "or" statements
> Approved
- [cFE PR #1053](https://github.com/nasa/cFE/pull/1053) Fix #1052, Refactor UT_ClearForceFail to UT_ClearDefaultReturnValue
> Approved
- [sample_app PR #116](https://github.com/nasa/sample_app/pull/116) Fix #1052, Refactor UT_ClearForceFail to UT_ClearDefaultReturnValue #1053
> Approved
- [PSP PR #229](https://github.com/nasa/PSP/pull/229) Fix #228, Refactor UT_ClearForceFail to UT_ClearDefaultReturnValue
> Approved
- [osal PR #694](https://github.com/nasa/osal/pull/694) Fix #591 add test teardown failure to test summary
> Approved

### @ArielAdams

[cFS PR #163](https://github.com/nasa/cFS/pull/163) Created OSAL Security Policy Markdown Draft
> Approved
[cFE PR #1048](https://github.com/nasa/cFE/pull/1048) Created OSAL Security Policy Markdown Draft
> Approved
[osal PR #696](https://github.com/nasa/osal/pull/696) Created OSAL Security Policy Markdown Draft
> Approved


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp)  [P]
  - Beth Timmons (GSFC Apps
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo [P]
  - Steven Seeger [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams [P]
  - Alex Campbell [P]
  - Alan Gibson
  - Rhonda Whitelocke (Code 372) [P]
  - Elaine Gunter (Code 372)

## NASA-JSC

  - Steve Duran, PSP and OSAL Developer
  - Ron Maglothin, Lunar CATALYST Developer
  - Allen Brown, AES Developer
  - Thomas Brain, AES Integration
  - Tam Ngo, AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Fleming
  - Jonathan Brandenburg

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
  - Stefanie Justice [P]
  - Lisa Vanderaar, Software lead

## GRC
  - Joe Hickey(@jphickey), cFS Developer [P]

## IV&V

  - Matt Grub, SmallSat baseline and build testing 

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
