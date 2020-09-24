# Announcements

- Check out the draft for the community status [email](https://github.com/nasa/cFS/wiki/DRAFT---Community-Announcement-September-2020)
- "Maintaining software lessons" presentation tomorrow at the NASA software engineering face-to-face meeting. Submit any pearls of wisdom on the chat
- Collaboration, and proactive review of items
  - What can we do to encourage more engagement with pull requests and issues
  - IDEA: Weekly digest tool: https://github.com/apps/weekly-digest

## Integration Candidate

IC 2020-09-16:
- cFS Bundle <https://github.com/nasa/cFS/pull/140>
- cFE <https://github.com/nasa/cFE/pull/891>
- osal <https://github.com/nasa/osal/pull/600>
- psp <https://github.com/nasa/psp/pull/196>  
- sample_app <https://github.com/nasa/sample_app/pull/98>
- sample_lib <https://github.com/nasa/sample_app/pull/32>


# Tickets for Discussion

## @skliper

1. [cFE #877](https://github.com/nasa/cFE/pull/877), CFE_MISSION_REV defined in 2 locations.
> An issue, not a PR.  Remove from the config, treat this as the number that "projects" get to update as the version number. Leave in version.h got at least 2 votes.
2. [cFE #880](https://github.com/nasa/cFE/issues/880), Fix #796, Remove dependency on CCSDS version define.
> Approved
3. [cFE #885](https://github.com/nasa/cFE/pull/885), Remove old name and id defines.
> Approved
4. [cFE #902](https://github.com/nasa/cFE/issues/902), Fix #900, Replace UT_Text with UtPrintf.
> Approved
5. [cFE #905](https://github.com/nasa/cFE/issues/905), Fix #903, Add CFE_SB_GetUserData padding check.
> This breaks the build (will fail unit tests), don't merge until #488 is fixed.
6. [osal #603](https://github.com/nasa/osal/issues/603), Fix #104, Remove OS_Tick2Micros and internalize OS_Milli2Ticks.
> Approved

## @jphickey
7. [cFE #895](https://github.com/nasa/cFE/issues/895), Fix #893, replace calls to OS_open and OS_creat.
> Approved
8. [cFE #896](https://github.com/nasa/cFE/issues/896), Fix #894, add resource ID type.
> Approved, but under further discussion, hold off on merging.
9. [osal #541](https://github.com/nasa/osal/issues/541), Fix #540, add event callback framework.
> Rebase on main and revisit on 2020-09-30. @acudmore and @CDKnightNASA will examine


### FastTracked
[cFE #892](https://github.com/nasa/cfe/pull/892), CFE_ES_CalculateCRC default stub behavior. _@skliper_
> Approved

[cFE #899](https://github.com/nasa/cFE/issues/899), Fix #705, Use cFE defines to size arrays. _@skliper_
>  Write up extra issues based on conversation. @jphickey to update function calls.

[cFE #907](https://github.com/nasa/cFE/issues/907), Fix #906, Update variable checks in read_targetconfig. _@jphickey_
> Approved

[osal #605](https://github.com/nasa/osal/issues/605), Fix #604, Add ut_assert address equal macro. _@skliper_
> Approved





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
