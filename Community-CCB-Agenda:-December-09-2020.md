## Integration Candidate

IC 2020-12-08

- Bundle <https://github.com/nasa/cFS/pull/160>
  - <https://github.com/nasa/cFE/pull/1045>  
  - <https://github.com/nasa/osal/pull/680>
  - <https://github.com/nasa/PSP/pull/226>
  - <https://github.com/nasa/ci_lab/pull/65>
  - <https://github.com/nasa/sample_app/pull/114>
  - <https://github.com/nasa/sch_lab/pull/59>
  - <https://github.com/nasa/to_lab/pull/70>

Almost ready to merge

## Items for Discussion

### @skliper

- [cFE #1035](https://github.com/nasa/cFE/pull/1035) Fix 1034, Atomic type for SystemState
> Approved
- [osal PR #674](https://github.com/nasa/osal/pull/674) Fix #290, Remove obsolete printf tests *FastTrack*
> FastTracked
- [psp PR #223](https://github.com/nasa/PSP/pull/223) Fix #222, Remove obsolete OS_TaskRegister comment *FastTrack*
> FastTracked

## @klystron78

- [OSAL PR #599](https://github.com/nasa/osal/pull/599) added vxworks7 support
> Approved

### @jphickey

- [osal #660](https://github.com/nasa/osal/issues/660) OSAL does not build cleanly with conversion warnings enabled
> Will need more discussion of impact, and also include JSC CCB reps in that discussion. Target that for upcoming week or so. Other notes (on ticket): 
> Customer also interested in addressing this.
> We should explicitly specify the flags and not be at the mercy of the compiler.
> Can we get a count of how many changes we'd have to make?
> IDEA: add clang tests to continuous integration.
- [osal PR #671](https://github.com/nasa/osal/pull/671) Fix #670, clean up task definitions in core test
> Approved
- [osal PR #675](https://github.com/nasa/osal/pull/675) Fix #410, breakup includes
> Approved (some style edits noted by Jake)
- [osal PR #676](https://github.com/nasa/osal/pull/676) Fix #642, synchronous task delete on POSIX
> Approved
- [osal PR #678](https://github.com/nasa/osal/pull/678) Fix #673 and #677, update global locks
> Approved. Several points raised in discussion, see ticket.
- [cFE PR #1043](https://github.com/nasa/cFE/pull/1043) Fix #1042, remove use of osapi-os-loader.h
> Approved
- [cFE PR #1038](https://github.com/nasa/cFE/pull/1038) Fix #952, OSAL module flags to permit app reload
> Approved

## @astrogeco

- [cFS PR #159](https://github.com/nasa/cFS/pull/159) Fix #161, Migrate to Github Actions
 See what builds look like at <https://github.com/astrogeco/cFS/actions>
> Approved


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp)  [P]
  - Beth Timmons (GSFC Apps) [P]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo  [P]
  - Steven Seeger  [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack  [P]
  - Ariel Adams  [P]
  - Alex Campbell  [P]
  - Alan Gibson
  - Rhonda Whitelocke (Code 372)  [P]
  - Elaine Gunter (Code 372)  [P]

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

  - Chris Knight(@CDKnight), SBN Developer & Researcher  [P]
  - Joseph (Pat) Castle
  - Michael Scott  [P]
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
