## Announcements

- REGISTER for the FSW Workshop (February 8-11)! <http://flightsoftware.jhuapl.edu/workshop/FSW2021>

## Integration Candidate

IC 2021-01-19

We've Closed 85 Issues in the last two weeks!!! Lots of FastTracked PRs look for items that are marked with both `CCB:FastTrack` and `IC:2021-01-19` labels

[cFS Bundle](https://github.com/nasa/cFS/pull/177)

Combines:  
  [cFE](https://github.com/nasa/cfe/issues/1109)  
  [osal](https://github.com/nasa/osal/issues/767)  
  [psp](https://github.com/nasa/psp/issues/243)  

  [sample_app](https://github.com/nasa/sample_app/issues/121)  
  [ci_lab](https://github.com/nasa/ci_lab/issues/68)  
  [to_lab](https://github.com/nasa/to_lab/issues/79)  
  [sch_lab](https://github.com/nasa/sch_lab/issues/62)  
  [sample_lib](https://github.com/nasa/sample_lib/issues/41)  

  [tblcrctool](https://github.com/nasa/tblcrctool/issues/29)  
  [elf2cfetbl](https://github.com/nasa/elf2cfetbl/issues/65)  
  [cFS-GroundSystem](https://github.com/nasa/cfs-groundsystem/issues/150)


## Items for Discussion

### @zanzaben

[osal PR #766](https://github.com/nasa/osal/issues/766) Fix #742, make sure all pointers are checked for null  

### @skliper

[cFE PR #1083](https://github.com/nasa/cfe/issues/1083) Fix #793, Clarify restart/reload app behavior
Code

[cFE PR #1111](https://github.com/nasa/cfe/issues/1111) Fix #996, Remove CFE_PLATFORM_SB_MAX_PIPE_DEPTH in favor of OS_QUEUE_MAX_DEPTH  

[cFE PR #1112](https://github.com/nasa/cfe/issues/1112)  Fix #997, Simplify UT_InitData SB setup

[cFE PR #1113](https://github.com/nasa/cfe/issues/1113) Fix #1014, Remove Test_SB_Cmds_SubRptUnexpCmd

[cFE PR #1114](https://github.com/nasa/cfe/issues/1114) Fix #1110, Remove unimplemented ES prototypes

[cFE PR #1115](https://github.com/nasa/cfe/issues/1115) Fix #1071, Initialize Status in CFE_ES_WaitForSystemState  

[cFE PR #1116](https://github.com/nasa/cfe/issues/1116) Fix #1069, Resolve mismatched types in SBR throttle  

[cFE PR #1118](https://github.com/nasa/cfe/issues/1118) Fix #1032, Send->Write name update for SB write cmds  

[cFE PR #1120](https://github.com/nasa/cfe/issues/1120) Fix #986, Remove unnecessary CFE_MSG_Init in TBL  

[cFE PR #1121](https://github.com/nasa/cfe/issues/1121) Fix #780, Hex output for return checking ASSERTs  

[cFE PR #1124](https://github.com/nasa/cfe/issues/1124) Fix #1036, Clear task data in EarlyInit and standardize name  

[cFE PR #1125](https://github.com/nasa/cfe/issues/1125) Fix #1123, Convert global CFE_SB_Default_Qos to macro

[cFE PR #1126](https://github.com/nasa/cfe/issues/1126) Fix #1122, ES and EVS use default message limits

[cFE PR #1128](https://github.com/nasa/cfe/issues/1128) Fix #915, Check for file existence in CFE_ES_RestartApp

[cFE PR #1129](https://github.com/nasa/cfe/issues/1129) Fix #609, Remove CFE_PLATFORM_EVS_LOG_ON undefined option to diasble log

[cFE PR #1132](https://github.com/nasa/cfe/issues/1132) Fix #680, Remove table service exclusion logic

[cFE PR #1133](https://github.com/nasa/cfe/issues/1133) Fix #723, CFE_EVS_Register const correct and report truncation



### @jphickey

[cFE PR #1136](https://github.com/nasa/cFE/pull/1136) Fix #1108, split resource id functions into module  

[osal PR #768](https://github.com/nasa/osal/pull/768) Fix #602, bring OSAL code coverage back up to 100%


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management)
  - Dan Knutsen (cFS Developer)
  - Jay Czarnecki (Software Process Imp)
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo
  - Steven Seeger [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams [P]
  - Alex Campbell [P]
  - Alan Gibson
  - Emily Anderson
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
