# Announcements

- cFS Bootes ".x" branches for components created!
  - No ".x" branch at the bundle level. We need to discuss version numbers to go along with the codenames.
- Welcome to our new team member working on cFS' security challenges: @ArielSAdamsNASA
  - She recently finished designing a [secure software engineering website](https://ssep-dev.gsfc.nasa.gov/) (link might be only accessible inside NASA-GSFC)
- Shout out to @yammajamma who will be helping us with CCB management. 
  - We should have a cadre of people who can help us with this so let @astrogeco know if you're interested in learning about the process
- Added details on the "CCB Process" and repository information to the [Wiki's home page](https://github.com/nasa/cFS/wiki)
  - Created a new page with a detailed explanation of the [CCB Process](https://github.com/nasa/cFS/wiki/The-cFS-CCB-Process)


## Integration Candidate

IC 2020-08-12:
- cFS Bundle <https://github.com/nasa/cFS/pull/127>
  - cFE <https://github.com/nasa/cfe/pull/816>
  - OSAL <https://github.com/nasa/osal/pull/563>

# Tickets for Discussion

## @CDKnight

1. [sch_lab PR #50](https://github.com/nasa/sch_lab/pull/50) Fix #49, reorg schedule table to conform with std
> Approved

## @jphickey

2. [osal PR #566](https://github.com/nasa/osal/pull/566) Fix #565, propagate return code from `OS_TaskRegister_Impl()`
> Approved

3. [osal PR #567](https://github.com/nasa/osal/pull/567) Fix #564, consolidate delete finalization code
> Approved

4. [osal PR #558](https://github.com/nasa/osal/pull/558) Fix #557, remove OS_ObjectIdMap/Unmap prototype and stub
> Approved

5. [osal #559](https://github.com/nasa/osal/issues/559) UT_SetForceFail is a misnomer (from @agibson)
> Approved the concept

6. [osal PR #562](https://github.com/nasa/osal/pull/562) Fix #561, remove all deprecated code
> Discussed the goal of having the 7.0 release be the release that is "clean" of deprecated code. Will continue to discuss the approach and timeline (e.g., a 6.9 release)

8. [osal PR #568](https://github.com/nasa/osal/pull/568) Fix #555, provide typedef for OSAL ID
> Just pushed before the meeting. Approved.

9. [cFE PR #776](https://github.com/nasa/cFE/pull/776) Fix #265, implement cmake name based targets
> Approved

10. [cFE PR #817](https://github.com/nasa/cFE/pull/817) Fix #815, remove all deprecated code
> Similar to osal PR #562 above, will continue to discuss the approach and timeline

11. [to_lab PR #55](https://github.com/nasa/to_lab/pull/55) Fix #54, remove reference to CFE_ES_SHELL_TLM
> Approved


## @skliper

12. [cFE PR #801](https://github.com/nasa/cFE/pull/801) Fix #795, Remove legacy time header format support
> Approved. Jake to provide example for override (see idea in #726)

13. [cFE PR #726](https://github.com/nasa/cFE/pull/726) Fix #711, Separate secondary header access functions [*Revisiting to close out comment*](https://github.com/nasa/cFE/pull/726#issuecomment-676246219)
> Approved, with third option in Tam's comment ("leave for now and move forward with merging this PR, open an issue to break up at some convenient time in the future"). Jake to open new issue to break down into small pieces in the future.

14. [cFE PR #819](https://github.com/nasa/cFE/pull/819) Fix #794, Add msg stubs and update SB UT
> Approved (remove old storage structure)


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager) [P]
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]  
  - Jay Czarnecki (Software Process Imp [P]
  - Beth Timmons (GSFC Apps) [P]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Leor Bleier (cFS Developer)
  - Olanrewaju Amoo [P]
  - Jandlyn Bentley
  - Yasir Khan [P]  
  - Eric Pollack [P]
  - Ariel Adams [P]
  - Steven Seeger [P]
  - Rhonda Whitelocke (Code 372) [P]

## NASA-JSC

  - Steve Duran, PSP and OSAL Developer
  - Ron Maglothin, Lunar CATALYST Developer
  - Allen Brown, AES Developer
  - Thomas Brain, AES Integration
  - Tam Ngo, AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming [P]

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

  - Matt Grub, SmallSat baseline and build testing [P]

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
