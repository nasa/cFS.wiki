## Integration Candidate

IC 2021-03-02 - IN PROGRESS

[cFS Bundle PR #204](https://github.com/nasa/cFS/pull/204)
- [cFE PR #1196](https://github.com/nasa/cfe/pull/1196)
- [osal PR #835](https://github.com/nasa/osal/pull/835)
- [elf2cfetbl #72](https://github.com/nasa/elf2cfetbl/pull/72)

## Items for Discussion

### @jphickey

[cFE PR #1159](https://github.com/nasa/cfe/pull/1159)  Fix #979, add fields to task info struct
> Approved  

[cFE PR #1174](https://github.com/nasa/cfe/pull/1174) Fix #1170, refactor target config objects
> Approved. Discussion/comments on future direction doc'ed in the ticket.    

[cFE PR #1197](https://github.com/nasa/cfe/pull/1197) Fix #1189, correct compiler warnings
> Approved    

[cFE PR #1203](https://github.com/nasa/cfe/pull/1203) Fix #972, reorganize directory structure    
> Substantial. Discussed sequence for merging this: do as a discrete event. Will plan/manage via splinter. Asked members to comment on this PR if you want to be included in the meeting discussion at https://github.com/nasa/cfe/pull/1203.

[PSP PR #255](https://github.com/nasa/PSP/pull/255) Fix #254, use CMake to publish interface details  
> Approved  

[PSP PR #257](https://github.com/nasa/PSP/pull/257) Fix #256, add PSP version API
> Approved (note: follows pattern implemented in nasa/osal#824)

### @zanzaben

[cFE PR #1169](https://github.com/nasa/cfe/pull/1169) Fix #1165, remove configs about shells  
> Approved  

[cFE PR #1182](https://github.com/nasa/cfe/pull/1182) Fix #1094, Update CRC documentation   
> Approved  

[cFE PR #1191](https://github.com/nasa/cfe/issues/1191) Fix #665, update pipe name documentation 
> Approved   

[PSP PR #253](https://github.com/nasa/psp/issues/253) Fix #246, fix comment style    
> Approved   

[tblcrctool PR #37](https://github.com/nasa/tblcrctool/pull/37) Fix #36, handle read failure  
> Approved   

[tblCRCTool PR #39](https://github.com/nasa/tblCRCTool/pull/39)  Fix #38, Handle lseek error
> Approved with changes. Captured in ticket: add exit 1 instead since exit 0 means success, open new issue. Conversation about using strerror. Does it make sense to check against the desired offset instead?. Use oft instead of int when checking the output. 

### @arieladams

[cFS PR #202](https://github.com/nasa/cFS/pull/202)  Fix #201, Create Changelog GitHub Actions Workflow   
> deferred to next week


# Invite list

>  [P] = Present today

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
  - Steven Seeger [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams [P]
  - Alex Campbell [P]
  - Alan Gibson
  - Emily Anderson [P]
  - Rhonda Whitelocke (Code 372) [P]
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
  - Jonatahn Brandenburg [P]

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

  - Matt Grubb, SmallSat baseline and build testing [P]

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
