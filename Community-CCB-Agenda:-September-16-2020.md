# Announcements

Mostly process stuff: 
- Labeling Issues instead of Pull Requests (except for CCB markings)? 
- "enhancement" label: should this only refer to things that change the "public" API? For example, backwards-compatible changes?
  - Maybe we can have a new-API label or "API-enhancement" or something along those lines? 
- New labels! 
  - breaking
  - cFE-ES, cFE-EVS, etc. (haven't finished making them yet)
- "CCB-READY", draft pull requests, GitHub reviews etc. 
  - What's working?
  - What's could be better?

## Integration Candidate

IC 2020-09-09:
- cFS Bundle <https://github.com/nasa/cFS/pull/139>
- cFE <https://github.com/nasa/cFE/pull/876>
- osal <https://github.com/nasa/osal/pull/596>
- cFS-GroundSystem <https://github.com/nasa/cFS-GroundSystem/pull/135>

# Tickets for Discussion

## @skliper

1. [cfe #877](https://github.com/nasa/cFE/issues/877), CFE_MISSION_REV defined in 2 locations. 

2. [cfe #880](https://github.com/nasa/cFE/issues/880), Fix #796, Remove dependency on CCSDS version define.

3. [cfe #885](https://github.com/nasa/cFE/issues/885), Fix #827, Remove old name and id defines.

## @jphickey

4. [cfe #887](https://github.com/nasa/cFE/issues/887), Fix #886, library table id management.

## @astrogeco

5. [cfe #853](https://github.com/nasa/cFE/issues/853), Fix #830, Set Revision to 99 for development build.

6. [osal #585](https://github.com/nasa/osal/issues/585), Fix #584, Set Revision to 99 for development builds.

## @CDKnightNASA

7. [cfe #889](https://github.com/nasa/cFE/pull/889), typedef for status return values.

## @klystron78 

8. [osal #599](https://github.com/nasa/osal/pull/599), added vxworks7 support .

###  FastTracked

[cfe PR #883](https://github.com/nasa/cFE/pull/883), Fix #882, Returned processor ID to default to unbreak toolchain.

[cfe PR #884](https://github.com/nasa/cFE/pull/884), Fix #881, Install unit test to target directory.

[PSP PR #195](https://github.com/nasa/PSP/pull/195), Fix #194, Install unit test to target directories.

[sample_app PR #94](https://github.com/nasa/sample_app/pull/94), Fix #87, Unit test MID string format now 32bit.

[sample_app PR #96](https://github.com/nasa/sample_app/pull/96), Fix #95, Install unit test to target directory.

[sample_lib PR #31](https://github.com/nasa/sample_lib/pull/31), Fix #30, Install unit test to target directory.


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
