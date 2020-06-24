# Discussion topics
- 6.8 Process Update: After IC-20200617 we will create MAJOR.MINOR.X branches (ie. cFE 6.8.x) in each repository. 
  - The first tagged release will be the next MINOR number and zero for the PATCH (ie. cFE 6.8.0). We are also in the process of choosing a numbering system for development builds based on git tags and git describe.  We will stop using the patch entry for development builds.
    - Why?? Realign with [semantic versioning](https://semver.org) and clear out confusion of version compatibility with our users.
  - Development will continue on the "main" branch. Patches will be cherry picked or merged into the 6.8.x branch then tagged.
  - We are also investigsting a new naming convention for the cFS bundle. The preferred construct is something similar to Ubuntu's or OSX's concept of a NOUN as a version name combined with a YEAR.MONTH for the number. For the NOUN portion we thought about names of [constellations](https://en.wikipedia.org/wiki/IAU_designated_constellations) or [stars](https://en.wikipedia.org/wiki/List_of_proper_names_of_stars).

- External entities in CCB: there's been a flurry of conversations on the mailing list about stakeholder involvement. This is a tricky topic.

## Reminders

- Use draft pull request feature as default
- Use "CCB-READY" label proactively
- If something isn't ready set it to draft status and add "WIP"
- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)

# Completed Integration Candidate: 2020-06-10 

1. [cFS Bundle PR #102](https://github.com/nasa/cFS/pull/102)
2. [cFE PR #743](https://github.com/nasa/cFE/pull/743)
3. [OSAL PR #511](https://github.com/nasa/osal/pull/511)
4. [PSP PR #175](https://github.com/nasa/PSP/pull/175)
6. [sample_ap PR #76](https://github.com/nasa/sample_app/pull/76)
7. [to_lab PR #46](https://github.com/nasa/to_lab/pull/46)

# In-Progress Integration Candidate: 2020-06-17

Combines 13 PRs!

1. [cFE PR #756](https://github.com/nasa/cFE/pull/756)
2. [osal PR #521](https://github.com/nasa/osal/pull/521)
3. [cFS-GroundSystem PR #107](https://github.com/nasa/cFS-GroundSystem/pull/107)

### FAST TRACKED
1. [cFS #99](https://github.com/nasa/cFS/pull/99)
2. [cFE #742](https://github.com/nasa/cFE/pull/742)
3. [cFE #755](https://github.com/nasa/cFE/pull/755)
4. [osal #517](https://github.com/nasa/osal/pull/517)
5. [osal #518](https://github.com/nasa/osal/pull/518)
6. [osal #524](https://github.com/nasa/osal/pull/524)
7. [cFS-GroundSystem #106](https://github.com/nasa/cFS-GroundSystem/pull/106)


# Items to Review

## @skliper

1. [cFE #748 by @agibson](https://github.com/nasa/cFE/pull/748) Fix #747, Update CFE_SB_TimeStampMsg to save the message pointer argument

Approved

### FAST TRACKED
2. [osal PR #524](https://github.com/nasa/osal/pull/524) Fix #520, Update license and README for Apache 2.0, also updated quickstart

Approved

3. [osal PR #517](https://github.com/nasa/osal/pull/517) Release processing 5.0.0

Approved

4. [cFS-GroundSystem PR #106](https://github.com/nasa/cFS-GroundSystem/pull/106) Fix #104, Short term build fix for implicit endian functions 

Approved

5. [cFE PR #755](https://github.com/nasa/cFE/pull/755) Fix #754, Remove obsolete license

Approved

6. [cFS PR #103 by @evanfitzgerald ](https://github.com/nasa/cFS/pull/103) Update PyQt4 to PyQt5 in README

Approved


## @lbleier

7. [cFS-GroundSystem PR#96](https://github.com/nasa/cFS-GroundSystem/pull/96)  Fix #46 Recommended lgtm python issues

Approved


## @CDKnight

8. [cFE PR #750](https://github.com/nasa/cFE/pull/750) Fix #745 - getlastsenderid now returns appid

Closed - Tag up TBD to discuss path forward/intended use case

9. [osal PR #523](https://github.com/nasa/osal/pull/523) Fix #522 - SocketOpen stub should set sock_id

Approved

10. [elf2cfetbl PR #46](https://github.com/nasa/elf2cfetbl/pull/46) fix #45 - null terminates src/dst filenames

Approved


## @jphickey

11. [cFE PR #751](https://github.com/nasa/cFE/pull/751) Fix #746, CMake mission dependency cleanup

Approved


### FAST TRACKED

12. [osal PR #518](https://github.com/nasa/osal/pull/518) Fix #516, Use absolute timeout for timedlock calls

Approved


## @yammajama

13. [osal PR #490](https://github.com/nasa/osal/pull/490) Fix #196, Fix timer-test to be able to use OS_MAX_TIMERS value

Approved


## @JandlynBentley-at-NASA

### FAST TRACKED
14. [cFE PR #742](https://github.com/nasa/cFE/pull/742) Fix #604, Added cFE User's Guide Reference to README.md

TBD - Jandlyn to incorporate changes discussed at post meeting tag up

15. [cFS PR #99](https://github.com/nasa/cFS/pull/99) Fix #63, Added the references (links) to the cFE and OSAL user guides from the…

TBD - Jandlyn to incorporate changes discussed at post meeting tag up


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
