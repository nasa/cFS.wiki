## Announcements

- FSW Workshop Coming up in February, Abstract due on **January 1st** <http://flightsoftware.jhuapl.edu/>

## Integration Candidate

IC 2020-11-03:
- cFS Bundle <https://github.com/nasa/cFS/pull/154>
- cFE <https://github.com/nasa/cFE/pull/991>
- OSAL <https://github.com/nasa/osal/pull/639>
- PSP <https://github.com/nasa/PSP/pull/213>
- sample_app <https://github.com/nasa/sample_app/pull/102>
- sample_lib <https://github.com/nasa/sample_lib/pull/35>

## Items for Discussion

### @dknutsen

1. [cFE #952](https://github.com/nasa/cFE/issues/952) Requirement cES1008 Failure
> Likely limited glibc implementation in POSIX. Approved.

### @zanzaben

2. [cFE PR #984](https://github.com/nasa/cFE/pull/984) Fix #983, Updated the CFE_MISSION_TIME_DEF_LEAPS to 37 seconds
> Approved

### @CDKnight

3. [cFE PR #867](https://github.com/nasa/cFE/pull/867) Fix #788, Simplified CFE_EVS_SendEvent macros
> Approved

### @jphickey

4. [OSAL PR #643](https://github.com/nasa/osal/pull/643) Fix #641, add OS_ModuleLoad flags #643
> Choice: (1) add flags parameter (which is a breaking change), or (2) make backward compatible with for example a wrapper API. Decided on (1). Approved.

5. [OSAL PR #638](https://github.com/nasa/osal/pull/638) Fix #637, fix OS_ModuleUnload for static modules #638
> Approved.

6. [OSAL PR #641](https://github.com/nasa/osal/issues/641) Fix #641, Add OS_ModuleLoad flags to indicate symbol table visibility #641
> Approved.

7. [cFE PR #987](https://github.com/nasa/cFE/pull/987/files) Fix #835, build tables for static apps #987
> Approved.

#### Fast Tracked

6. [cFE PR #990](https://github.com/nasa/cFE/pull/990) *Merged into IC-20201103* Fix #988, add casts on printf calls

### @skliper

8. [cFE PR #980](https://github.com/nasa/cFE/pull/980) Fix #973, CFE_MSG_Init clear option removed
> Approved.

9. https://github.com/nasa/cFE/issues/777
Deprecate SB elements relative to msg module adaption #777
(https://github.com/nasa/ci_lab/pull/58/files) Fix #57, Use MSG APIs #58
(https://github.com/nasa/sample_app/pull/104) Fix #103, Use MSG APIs #104
(https://github.com/nasa/to_lab/pull/64) Fix #63, Use MSG APIs #64
(https://github.com/nasa/cFE/pull/998) Fix #777 deprecate sb #998
> Will follow up with a splinter mtg

# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer)  [P]
  - Jay Czarnecki (Software Process Imp)  [P]
  - Beth Timmons (GSFC Apps)  [P]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams  [P]
  - Steven Seeger [P]
  - Alex Campbell [P]
  - Alan Gibson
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

  - Chris Knight(@CDKnight), SBN Developer & Researcher  [P]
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

  - Matt Grub, SmallSat baseline and build testing. [P]

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
