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

1. [cfe #877](https://github.com/nasa/cFE/issues/877), CFE_MISSION_REV defined in 2 locations.  -- skipped

2. [cfe #880](https://github.com/nasa/cFE/issues/880), Fix #796, Remove dependency on CCSDS version define. -- skipped

3. [cfe #885](https://github.com/nasa/cFE/issues/885), Fix #827, Remove old name and id defines. -- skipped

## @jphickey

4. [cfe #887](https://github.com/nasa/cFE/issues/887), Fix #886, library table id management. -- approved

## @astrogeco

5. [cfe #853](https://github.com/nasa/cFE/issues/853), Fix #830, Set Revision to 99 for development build. -- approved

6. [osal #585](https://github.com/nasa/osal/issues/585), Fix #584, Set Revision to 99 for development builds. -- approved

## @CDKnightNASA

7. [cfe #889](https://github.com/nasa/cFE/pull/889), typedef for status return values. -- Discussed, suggested a single typedef and identify functions that return non-zero "success" returns. Also suggested issues that would arise from using a typesafe struct as a return code instead. Should re-visit in the next meeting.

## @klystron78 

8. [PSP #193](https://github.com/nasa/PSP/pull/193), Vxworks7. -- reviewed, will be continued offline

###  FastTracked

[cfe PR #883](https://github.com/nasa/cFE/pull/883), Fix #882, Returned processor ID to default to unbreak toolchain. -- approved

[cfe PR #884](https://github.com/nasa/cFE/pull/884), Fix #881, Install unit test to target directory. -- approved

[PSP PR #195](https://github.com/nasa/PSP/pull/195), Fix #194, Install unit test to target directories. -- approved

[sample_app PR #94](https://github.com/nasa/sample_app/pull/94), Fix #87, Unit test MID string format now 32bit. -- approved

[sample_app PR #96](https://github.com/nasa/sample_app/pull/96), Fix #95, Install unit test to target directory. -- approved

[sample_lib PR #31](https://github.com/nasa/sample_lib/pull/31), Fix #30, Install unit test to target directory. -- approved


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead)
  - Jonathan Wilmot (cFS Program Manager) [P]
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P] 
  - Jay Czarnecki (Software Process Imp)
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer) [P]
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo [P]
  - Jandlyn Bentley
  - Yasir Khan [P]  
  - Eric Pollack 
  - Ariel Adams [P]
  - Steven Seeger [P]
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
  - Thad Fleming [P] 
  - Jonathan Brandenburg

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
