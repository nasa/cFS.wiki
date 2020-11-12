## Announcements

- FSW Workshop Coming up in February, Abstract due on **January 1st** <http://flightsoftware.jhuapl.edu/>
  - Loking for cFS "townhall" ideas
- Mailing List closing down on January 31st 2021
- Ran out of "minutes" on Travis CI

## Integration Candidate

IC 2020-11-10:
- cFS Bundle <https://github.com/nasa/cFS/pull/156>
- cFE <https://github.com/nasa/cFE/pull/1008>
- OSAL <https://github.com/nasa/osal/pull/652>
- sample_app <https://github.com/nasa/sample_app/pull/108>
- ci_lab <https://github.com/nasa/ci_lab/pull/60>
- to_lab <https://github.com/nasa/to_lab/pull/60>

## Items for Discussion

### @zanzaben

[osal PR #646](https://github.com/nasa/osal/pull/646) Fix #559, Rename set force fail
> Comments: Four commits and a merge in this PR - squash down to a single commit and write a new commit message for it. Approved.

[osal PR #653] (https://github.com/nasa/osal/pull/653)Fix #586, Add one shot timer #653
> Comment: Make timer smaller. Approved.

[osal #650](https://github.com/nasa/osal/issues/650) OS_chmod is requiring read access
> Comment (from ticket): No easy way to fix this in POSIX, DOS-FS does not use this so we don't know what happens: Add an ifdef and use O_PATH if it exists. Approved.

[cFE PR #1007](https://github.com/nasa/cFE/pull/1007) Fix #1006, Refactor UT_SetForceFail to UT_SetDefaultReturnValue

[PSP PR #215](https://github.com/nasa/PSP/pull/215) Fix #214, Refactor UT_SetForceFail to UT_SetDefaultReturnValue

[sample_app PR #107](https://github.com/nasa/sample_app/pull/107) Fix #106, Refactor UT_SetForceFail to UT_SetDefaultReturnValue

[sample_lib PR #37](https://github.com/nasa/sample_lib/pull/37) Fix #36, Refactor UT_SetForceFail to UT_SetDefaultReturnValue


### @jphickey

[cFE PR #690](https://github.com/nasa/cFE/pull/690) Fix #689, Align all software bus message definitions
> This depends on PR #1009 https://github.com/nasa/cFE/issues/1009

[osal PR #654](https://github.com/nasa/osal/pull/654) Fix #635, Reduce use of uint32, add more OSAL typedefs #654
> Approved


### @skliper

[sch_lab PR #55](https://github.com/nasa/sch_lab/pull/55) Fix #54, Use MSG APIs
> Approved

[cFE PR #1011] (https://github.com/nasa/cfe/pull/1011) Fix #1010, CFE_ES_RegisterCDSEx stub update #1011
> Approved (with fix)


#### Fast Tracked

[cFE PR #1000](https://github.com/nasa/cFE/pull/1000) Fix #999, Add flags parameter to module load



# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp)  [P]
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo [P]
  - Steven Seeger
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams [P]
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

  - Matt Grub, SmallSat baseline and build testing

## JHU-APL

  - Chris Monaco

## Guests

  - Dave McComas, NASA-GSFC Emeritus
