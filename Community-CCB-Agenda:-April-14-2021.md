# Announcements

- cFE Code Review
  - Complete
    - CFS-40 (ES/ResourceId), [cFE #1283](https://github.com/nasa/cFE/pull/1283), [Issue list so far](https://github.com/nasa/cFE/issues?q=is%3Aopen+is%3Aissue+label%3ACFS-40)
  - Current
    - CFS-41 (EVS/FS), [cFE #1294](https://github.com/nasa/cFE/pull/1294), 4/12-4/19
  - Upcoming
    - CFS-42 (SB/MSG/SBR), 4/19-4/26
    - CFS-43 (TIME/TBL), 4/26-5/3
- Caelum cycle wrapping up, focus is on code review dispositions, documentation, and testing issues

# Integration Candidate

IC:2021-04-06 *Merged* 4/8:

- [cFS Bundle PR #235](https://github.com/nasa/cFS/pull/238)
- [PSP PR #289](https://github.com/nasa/PSP/pull/289)
- [OSAL PR #951](https://github.com/nasa/osal/pull/951)
- [cFE PR #1284](https://github.com/nasa/cFE/pull/1284)

IC:2021-04-13 *Merged* 4/11:

- [cFS Bundle PR #242](https://github.com/nasa/cFS/pull/242)
- [OSAL PR #956](https://github.com/nasa/osal/pull/956)
- [cFE PR #1295](https://github.com/nasa/cfe/pull/1295)

PRs pending merge

- cFS
  - [Fix #226, Add Instructions on How to Squash and Amend Commits](https://github.com/nasa/cFS/pull/237)
  - [Fix #234, Documentation and Guides Workflow Run on All Push Events](https://github.com/nasa/cFS/pull/236)
  - [Fix #232, Rename duplicate-job for Workflows](https://github.com/nasa/cFS/pull/235)
- OSAL
  - [Fix #932, Eliminate time and access name collisions with VxWorks](https://github.com/nasa/osal/pull/950)
- cFS-GroundSystem
  - [Fix #173, Add executable install guide](https://github.com/nasa/cFS-GroundSystem/pull/175)
  - [fix #172, updating executable name and version in setup.py](https://github.com/nasa/cFS-GroundSystem/pull/174)

# Items for Discussion

## @ArielAdams
- cFS
  - [Fix #240, Add Instruction on How To Use Workflows in Contributing.md](https://github.com/nasa/cFS/pull/241)
> Approved

  - [Fix #231, Rename Getting Started in Contributing.md](https://github.com/nasa/cFS/pull/239)
> Approved

## @zanzaben
- cFE
  - [Fix #1314, Remove Unused Error Codes](https://github.com/nasa/cFE/pull/1316) - FASTTRACK
> Approved

  - [WIP cFE Functional Test Structure Preview](https://github.com/nasa/cFE/pull/1312)
> Approved

  - [WIP Fix809 es child task functional test](https://github.com/nasa/cFE/pull/1289)
> Approved

## @jphickey
- cFE
  - [Fix #1301, remove option for "osal_compatible"](https://github.com/nasa/cFE/pull/1305)
> Approved

  - [Fix #1281, remove testrunner and convert testcase to app](https://github.com/nasa/cFE/pull/1292)
> Approved

  - [Fix #1287, split interface and implementation modules](https://github.com/nasa/cFE/pull/1290)
> Approved

- OSAL
  - [Fix #957, move async console option](https://github.com/nasa/osal/pull/959)
> Approved

  - [Fix #945, shell implementation on posix and rtems](https://github.com/nasa/osal/pull/946)
> Approved

## @skliper
- cFE
  - [Fix #1285, Remove broken BUILDDIR reference](https://github.com/nasa/cFE/pull/1286) - FASTTRACK
> Approved

- OSAL
  - [Fix #419 #729 #954, Adds local makefile and bundle/local unit test actions with coverage verification](https://github.com/nasa/osal/pull/953)
> Approved

## @astrogeco

# Invite list

> [P] = Present today (15)

## NASA-GSFC

- Jacob Hageman(@skliper) (cFS Framework Lead) [P] 
- Joe Hickey(@jphickey), cFS Developer
- Jonathan Wilmot (cFS Program Manager) [P] 
- Alan Cudmore (cFS Architect)
- Gerardo Cruz-Ortiz (cFS Management)
- Dan Knutsen (cFS Developer)  [P]
- Jay Czarnecki (Software Process Imp)
- Beth Timmons (GSFC Apps) [P]
- Dwaine Molock (Project Developer)
- Anhelina Yurkova (cFS Test Automation) [P] 
- Olanrewaju Amoo [P]
- Steven Seeger [P] 
- Eric Pollack [P] 
- Ariel Adams [P] 
- Alex Campbell [P] 
- Alan Gibson
- Emily Anderson [P] 
- Rhonda Whitelocke (Code 372)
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

## NASA-LaRC

- Chris Thames, Lead/FSW Management
- Noah Ryan, Software Developer

## NASA-MSFC

- Deanna Whitehead
- Stefanie Justice
- Lisa Vanderaar, Software lead

## NASA-GRC

- Joe Hickey [P] 

## NASA-IV&V

- Matt Grubb, SmallSat baseline and build testing

## JHU-APL

- Chris Monaco

## Guests

- Dave McComas, NASA-GSFC Emeritus
