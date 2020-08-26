# Announcements

- Checkout the new [CCB Process Guide](https://github.com/nasa/cFS/wiki/The-cFS-CCB-Process) and give us your thoughts and advice.
  - Should we move this into the repository instead of the wiki?
  - Let us know if you're interested in learning how to be a maintainer. The more maintainers we have the faster we can go from pull requests to `main`.

- Started the Subject Matter experts [list](https://github.com/nasa/cFS/wiki/cFS-Subject-Matter-Experts)!

## Integration Candidate

Thanks to @yamajamma for helping to set these up!

IC 2020-08-19:
- cFS Bundle <https://github.com/nasa/cFS/pull/130>
  - cFE <https://github.com/nasa/cfe/pull/833>
  - OSAL <https://github.com/nasa/osal/pull/576>
  - to_lab <https://github.com/nasa/to_lab/pull/58>
  - sch_lab <https://github.com/nasa/to_lab/pull/52>

# Tickets for Discussion

## @skliper

1. [cFE PR #834](https://github.com/nasa/cFE/pull/834) Fix #818, Return message address from CFE_SB_SendMsg stub
> Approved

2. [cFE PR #799](https://github.com/nasa/cFE/pull/799) Fix #798, Remove OS_Milli2Ticks document reference (deprecated)
> This had been Approved at 8/12/20 CCB

3. [cFE PR #842](https://github.com/nasa/cFE/pull/842) Fix #836, Replace CFE_MISSION_SPACECRAFT_ID with CFE_PSP_GetSpacecraftId()
> Approved

4. [osal PR #579](https://github.com/nasa/osal/pull/579) Fix #537, Fail tests on startup and tear down failures
> Approved

5. [OSAL #104](https://github.com/nasa/osal/issues/104) vxworks osapi.c OS_Milli2Ticks() problems
> Had been addressed at 8/12/20 CCB.

6. [sample_app PR #90](https://github.com/nasa/sample_app/pull/90) Fix #89, Remove CFE_SB_InitMsg use in coverage test
> Approved

7. [PSP #189](https://github.com/nasa/PSP/pull/189) Fix #165, Add CFE_PSP_GetProcessorName *FastTracked*
> Approved

8. [elf2cfetbl PR #55](https://github.com/nasa/elf2cfetbl/pull/55) Fix #54, Restrict destination file permissions *FastTracked*
> Approved


### FastTracked
> summarized these

[cFE PR #832](https://github.com/nasa/cFE/pull/832) Fix #831, Resolve int size mismatch in loop comparison

[cFE PR #829](https://github.com/nasa/cFE/pull/829) Fix #828, Spacecraft ID sample set to historical value (0x42)

[cFE PR #826](https://github.com/nasa/cFE/pull/826) Fix #822, Remove iterator modification in loop

[PSP PR #188](https://github.com/nasa/PSP/pull/188) Fix #187, Set stub spacecraft ID to historical value (0x42)

[PSP PR #186](https://github.com/nasa/PSP/pull/186) Fix #185, Remove classic make artifacts

[sample_app PR #88](https://github.com/nasa/sample_app/pull/88) Fix #37, Apply style

[sch_lab PR #51](https://github.com/nasa/sch_lab/pull/51) Fix #20, Add header guard to sch_lab_sched_tab.h

[to_lab PR #57](https://github.com/nasa/to_lab/pull/57) Fix #56, Add header guard to to_lab_sub_table.h

[elf2cfetbl PR #59](https://github.com/nasa/elf2cfetbl/pull/59) Fix #58, Replace ctime with ctime_r

[elf2cfetbl PR #57](https://github.com/nasa/elf2cfetbl/pull/57) Fix #56, Squash int comparison warning

[elf2cfetbl PR #61](https://github.com/nasa/elf2cfetbl/pull/61) Fix #60, Deconflict global and local parameters

> Additional: Marked this pull request as Ready for Review (was approved at last CCB):
> https://github.com/nasa/osal/pull/568


# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager) [P]
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp [P]
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer) [P]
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
  - Thad Flemming

## NASA-ARC

  - Chris Knight(@CDKnight), SBN Developer & Researcher
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires [P]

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
