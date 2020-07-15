## In-Progress Integration Candidate: 2020-06-24

Combines 18 PRs!

1. [cFS PR #108](https://github.com/nasa/cFS/pull/108)
2. [cFE PR #765](https://github.com/nasa/cFE/pull/765)
3. [osal PR #535](https://github.com/nasa/osal/pull/529)
4. [PSP PR #176](https://github.com/nasa/PSP/pull/176)
5. [elf2cfetbl PR #47](https://github.com/nasa/elf2cfetbl/pull/47)
6. [cFS-GroundSystem PR #109](https://github.com/nasa/cFS-GroundSystem/pull/109)

## New Fast-tracked PRs in this Integration Candidate 

1. [cFE PR #767](https://github.com/nasa/cFE/pull/767) Fix #766, Add to table search path 

2. [cFE PR #768](https://github.com/nasa/cFE/pull/768) Fix #752, use OS_READ_ONLY, not O_RDONLY 

3. [cFE PR #771](https://github.com/nasa/cFE/pull/771) Resolve #770, Add baseline and build number to version.h

4. [elf2cfetbl #49](https://github.com/nasa/elf2cfetbl/pull/49)  Fix #48, string table identification. #49 

5. [osal #535](https://github.com/nasa/osal/pull/535) Fix #534, adjust UT assert buffer sizes 

6. [elf2cfetbl #51](https://github.com/nasa/elf2cfetbl/pull/51) Resolve #50, Add baseline and build number to version.h


There will be a couple of other PRs to add the build number and baseline for *osal, psp,* and *cFS-GroundSystem*

See [2020-07-01 agenda](/nasa/cFS/wiki/Community-CCB-Agenda:-July-01-2020) or [cFS PR #108](https://github.com/nasa/cFS/pull/108) for other PRs in this Integration Candidate.

# Pull Requests and Issues for Discussion

## @jphickey

[osal PR #539](https://github.com/nasa/osal/pull/539) Fix #538, correct loop variable for coverage install
[osal PR #541](https://github.com/nasa/osal/pull/541) Fix #540, add event callback framework

[cFE PR #776](https://github.com/nasa/cFE/pull/776) Fix #265, implement cmake name based targets #776

### Fast Tracked

[cFE PR #773](https://github.com/nasa/cFE/pull/773) Fix #710, Specify ProcessorID in targets.cmake
[cFE PR #775](https://github.com/nasa/cFE/pull/775) Fix #774,  do not generate empty include file

## @skliper

[cFE ##777](https://github.com/nasa/cFE/issues/777) Deprecate SB elements relative to msg module adaption 

## @CDKnight

[cFE PR #772](https://github.com/nasa/cFE/pull/776) CFE_SB_GetLastSenderId() future deprecation note 

## @astrogeco

### Fast Tracked

[elf2cfetbl PR #51](https://github.com/nasa/elf2cfetbl/pull/51) Resolve #50, Add baseline and build number to version.h
[cFE PR #771](https://github.com/nasa/cFE/pull/771) Resolve #770, add baseline and buildnumber to version.h 
[osal PR #536](https://github.com/nasa/osal/pull/536) Resolve #531, Add baseline and build number
[psp PR #178](https://github.com/nasa/PSP/pull/178) Resolve #177, Add baseline and build to version.h 


# Other Discussion topics

- Upcoming cFS Codenames
  - [Bootes](https://en.wikipedia.org/wiki/Bo%C3%B6tes): cFE 6.8, etc.
  - [Caelum](https://en.wikipedia.org/wiki/Caelum): It's pointy and useful! Tag your new PRs with the `cFS-Caelum` and assign it to the corresponding repository's milestone.
- CCB Cadence Change Proposal: There is a desire to make this as useful as possible for everyone involved. Thanks to @skliper for the ideas
  - Daily-ish: Developers and stakeholders review and comment on pull requests on GitHub
  - Weeky-ish+: Developer-focused meeting for targeted live code review and design discussions. Invite stakeholders as necessary.
  - Monthly: Stakeholder Meeting to Discuss all code changes at a high level.
  - Quarterly: Wider community meeting to discuss the 5 things resolved, next 5 immediate tasks, and top five big items
    


# Invite list

## GSFC
>  [P] = Present today
  
  - Jacob Hageman (cFS Framework Lead) 
  - Jonathan Wilmot (cFS Program Manager) 
  - Alan Cudmore (cFS Architect) 
  - Gerardo Cruz-Ortiz (cFS Management) 
  - Dan Knutsen (cFS Developer)  
  - Jay Czarnecki (Software Process Imp 
  - Beth Timmons (GSFC Apps) 
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) 
  - Leor Bleier (cFS Developer)
  - Olanrewaju Amoo 
  - Jandlyn Bentley 
  - Yasir Khan  
  - Eric Pollack 
  - Jandlyn Bentley 

## JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming 

## ARC

  - Chris Knight (SBN Developer & Research) 
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

## LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

## MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

## GRC
  - Joe Hickey (cFS Developer)  

## IV&V

  - Matt Grubb (SmallSat baseline, build testing)

## JHU/APL

  - Chris Monaco

## Guests

  - Dave McComas (GSFC)
