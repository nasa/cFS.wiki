# Announcements

- cFE Code Review well on its way. Remember you can participate on github: [search for "CFS-"](https://github.com/nasa/cFE/pulls?q=is%3Apr+is%3Aopen+CFS-) under pull requests to find the current open review. See for example [CFS-42](https://github.com/nasa/cFE/pull/1375)
- Remember to use the "CFS-NUMBER" label to tag PRs that came from the review

# Integration Candidate

Combining IC:2021-04-20 with IC:2021-04-27

# Items for Discussion


## @zanzaben

[cFE #1401](https://github.com/nasa/cFE/pull/1401) CDS Name inconsistent 

## @jphickey

### OSAL

[osal PR #966](https://github.com/nasa/osal/pull/966) Fix #832, add "handler" feature to utassert stub API  

### cFE

[cFE PR #1374](https://github.com/nasa/cfe/pull/1374) Fix #1311, CFE_SUCCESS constant type  

[cFE PR #1379](https://github.com/nasa/cfe/pull/1379) Fix #1317, memory pool pointer type  

[cFE PR #1370](https://github.com/nasa/cfe/pull/1370) Fix #1330, better warning about malformed startup line  

[cFE PR #1376](https://github.com/nasa/cfe/pull/1376) Fix #1337, add docs to CFE_ES_RegisterCDS() regarding clearing  

[cFE PR #1373](https://github.com/nasa/cfe/pull/1373) Fix #1338, check status of call to CFE_ES_CDS_CachePreload  

[cFE PR #1384](https://github.com/nasa/cfe/pull/1384) Fix #1340, update documentation for CFE_ES_DeleteCDS  

[cFE PR #1369](https://github.com/nasa/cfe/pull/1369) Fix #1342, rename "Zero" union member field  

[cFE PR #1385](https://github.com/nasa/cfe/pull/1385) Fix #1345, exception logic when app/task is not found  

[cFE PR #1372](https://github.com/nasa/cfe/pull/1372) Fix #1346, error if alignment size not a power of two  

[cFE PR #1368](https://github.com/nasa/cfe/pull/1368) Fix #1349, remove unneeded CFE_ES_SYSLOG_APPEND macro  

[cFE PR #1371](https://github.com/nasa/cfe/pull/1371) Fix #1365, assert CFE_RESOURCEID_MAX is a bitmask  

### Sample_lib

[sample_lib PR #60](https://github.com/nasa/sample_lib/pull/60) Fix #59, replace direct ref to ArgPtr with macro

## @skliper

[cFE #1388](https://github.com/nasa/cfe/issues/1388) Use of CFE_EVS_SendEventWithAppID in APIs doesn't follow preferred model  

[cFE #1394](https://github.com/nasa/cfe/issues/1394) Define file subtype value behavior/expectations   

[cFE #1398 ](https://github.com/nasa/cfe/issues/1398) `CFE_EVS_EventType_Enum_t` only used in 1 location, no CFE_EVS_EventID_t type...   


# Invite list

> [P] = Present today (18)

## NASA-GSFC

- Jacob Hageman (cFS Framework Lead) [P]
- Jonathan Wilmot (cFS Program Manager)
- Alan Cudmore (cFS Architect) [P]
- Gerardo Cruz-Ortiz (cFS Management) [P]
- Dan Knutsen (cFS Developer) [P]
- Jay Czarnecki (Software Process Imp) [P]
- Beth Timmons (GSFC Apps) [P]
- Dwaine Molock (Project Developer)
- Anhelina Yurkova (cFS Test Automation) [P]
- Olanrewaju Amoo [P]
- Steven Seeger
- Alex Campbell
- Eric Pollack [P]
- Ariel Adams [P]
- Alex Campbell [P]
- Alan Gibson
- Emily Anderson [P]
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
- Thad Fleming [P]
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
- Stefanie Justice [P]
- Lisa Vanderaar, Software lead

## GRC

- Joe Hickey(@jphickey), cFS Developer [P]

## IV&V

- Matt Grubb, SmallSat baseline and build testing [P]

## JHU-APL

- Chris Monaco

## Guests

- Dave McComas, NASA-GSFC Emeritus
