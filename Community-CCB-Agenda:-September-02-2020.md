# Announcements

- New Labels!
  - DEPENDENCY indicates PR needs to be merged together with another PR
  - BACKPORT indicates PR needs to be merged into both `main` and a previous "release" branch

- Missing the train: we're playing around with the concept of "closing out" the integration candidates by a specific date, PRs that don't make it in due to conflicts or test failures will get bumped to the next week.
> Some discussion of this ... will continue to iterate on this.

- Need a python person to add to the [Subject Matter Expert list](https://github.com/nasa/cFS/wiki/cFS-Subject-Matter-Experts).

- Caelum issue status: OSAL - 7 open issues, 3 code, cFE - 43 open issues, 10 code
> Prioritize your items for Caelum, window is closing.

## Integration Candidate

IC 2020-08-26:
- cFS Bundle <https://github.com/nasa/cFS/pull/134>
- cFE <https://github.com/nasa/cFE/pull/849>
- osal <https://github.com/nasa/osal/pull/582>
- psp <https://github.com/nasa/psp/pull/190>  
- to_lab <https://github.com/nasa/to_lab/pull/59>
- sch_lab <https://github.com/nasa/sch_lab/pull/53>
- sample_app <https://github.com/nasa/sample_app/pull/93>
- cFS-GroundSystem <https://github.com/nasa/cFS-GroundSystem/pull/127>
- elf2cfetbl <https://github.com/nasa/cFS-GroundSystem/pull/62>

# Tickets for Discussion

## @CDKnight

1. [cFS Bundle #95](https://github.com/nasa/cFS/issues/95), CI - build multiple targets
> Keep open, see implementation in SBN for inspiration.

2. [cFS-GroundSystem PR #129](https://github.com/nasa/cFS-GroundSystem/pull/129), Fix #128, strncpy should result in null term
> Approved (one fix ID'ed, a parenthesis, see ticket)

## @jphickey

3. [cFE PR #857](https://github.com/nasa/cFE/pull/857#pullrequestreview-480862868), Fix #823, avoid infinite loop in CDS registry find
> Approved

## @skliper

4. [cFE PR #45](https://github.com/nasa/cFE/issues/45), CFE_TIME_GetTime() should not return a structure
> Approved

5. [cFE PR #852](https://github.com/nasa/cFE/pull/852), Fix #851, Pass aligned message into CFE_MSG_ComputeCheckSum
> Approved

6. [cFS-GroundSystem PR #130](https://github.com/nasa/cFS-GroundSystem/pull/130), Fix #93, Refactor and resolve cast align warning
> Approved

7. [cFS-GroundSystem #132](https://github.com/nasa/cFS-GroundSystem/pull/132),  Fix #131 - updated CHeaderParser.py to address specific issues
> Defer

> Started discussion on the following:
## @jphickey
[cFE PR #859](https://github.com/nasa/cFE/pull/859), Fix #797, refactor internal table/id management
> Parts of this need continued discussion.

### FastTracked

[osal PR #583](https://github.com/nasa/osal/pull/583), Fix #581, Use OS_MAX_TIMEBASES for max timer create unit test


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect) [P] 
  - Gerardo Cruz-Ortiz (cFS Management) [P] 
  - Dan Knutsen (cFS Developer) [P] 
  - Jay Czarnecki (Software Process Imp)  [P]
  - Beth Timmons (GSFC Apps) [P] 
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo  [P]
  - Jandlyn Bentley
  - Yasir Khan [P]  
  - Eric Pollack 
  - Ariel Adams [P]
  - Steven Seeger [P] 
  - Rhonda Whitelocke (Code 372) [P] 
  - Elaine Gunter (Code 372) [P] 

## NASA-JSC

  - Steve Duran, PSP and OSAL Developer
  - Ron Maglothin, Lunar CATALYST Developer
  - Allen Brown, AES Developer
  - Thomas Brain, AES Integration
  - Tam Ngo, AES Lead [P]
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Fleming [P] 
  - Jonatahn Brandenburg [P]

## NASA-ARC

  - Chris Knight(@CDKnight), SBN Developer & Researcher [P] 
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires [P]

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

  - Matt Grub, SmallSat baseline and build testing [P]

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
