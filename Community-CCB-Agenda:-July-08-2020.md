# No meeting for July-08-2020. Only Notes. Please review pull requests on your own time.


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
# Other Discussion topics

## Build Number and Baseline

Currently updating the numbering for the different repositories. See examples in

[cFE PR #771](https://github.com/nasa/cFE/pull/771) and 
[elf2cfetbl #51](https://github.com/nasa/elf2cfetbl/pull/51)


### Constellation Names and cFS Bundle

We are exploring [CalVer](https://calver.org/) to separate the version number for cFE from cFS.  The individual repositories will maintain their versions. Every submodule will have a constellation prefix before their version number. Please send us comments or ideas.


## Bootes Process Update: 

- Create Bootes branches in repositories (ie cFE 6.8.x) on the week of 7/6/2020 and tag with release candidate postfix (ie 6.8.0-rc1), use github’s prerelase feature.


## Renaming `master` branches to `main`

- Will rename once 6.8 tag is up and send email announcement to community. See article below for how to update your local reference 

[dev.to - Replacing master with main in Github](https://dev.to/afrodevgirl/replacing-master-with-main-in-github-2fjf)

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
