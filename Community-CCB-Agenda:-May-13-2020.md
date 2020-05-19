# New topics

- Multiple Issue Links in PRs need multiple "Fix" lines. See [cFE PR #692](https://github.com/nasa/cFE/pull/692)

## Reminders

- Use draft pull request feature as default
- Use code owners feature: <https://github.blog/2017-07-06-introducing-code-owners/>

## Relevant Links

- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)

# In-progress Integration Candidate: COMBINED 2020-04-29 and 2020-05-06

- [cFS Bundle PR #83](https://github.com/nasa/cFS/pull/83)
- [cFE PR #692](https://github.com/nasa/cFE/pull/692)
- [osal PR #458](https://github.com/nasa/osal/pull/458)
- [PSP PR #160](https://github.com/nasa/psp/pull/160)
- [ci_lab PR #47](https://github.com/nasa/ci_lab/pull/47)
- [sch_lab PR #39](https://github.com/nasa/sch_lab/pull/39)
- [sample_app PR #63](https://github.com/nasa/sample_app/pull/63)

  - Removed nasa/sample_app PR# due to build failures and schedule constraints, keeping it in `fix-45` branch and will open new PR.
  > See [sample_app PR#65](https://github.com/nasa/sample_app/pull/65)

- [to_lab PR #38](https://github.com/nasa/to_lab/pull/38)

- [elf2cfetbl PR #41](https://github.com/nasa/elf2cfetbl/pull/41)

- [cFS-GroundSystem PR #86](https://github.com/nasa/cFS-GroundSystem/pull/86)

# Review PRs:

## cFE

1. [PR #685](https://github.com/nasa/cFE/pull/685) Fix #684, order of CleanupTaskResources
   
> Approved

2. [PR #686](https://github.com/nasa/cFE/pull/686) Fix #681, Resolve doxygen warnings for tbl
   
> Approved

3. [PR #688](https://github.com/nasa/cFE/pull/688) Fix #687, validate table handle prior to use
   
> Approved

4. [PR #699](https://github.com/nasa/cFE/pull/699) Fix #309, Typo in CFE_ES_RestartApp WriteToSysLog
   
> Approved

## OSAL

5. [PR #439](https://github.com/nasa/osal/pull/439) Fix #374, Add Object Utility API functional tests 

> Yasir to rebase to current github master   
> Joe/Jake to review offline after rebase

6. [PR #448](https://github.com/nasa/osal/pull/448) Fix #235, add check against OS_MAX_QUEUE_DEPTH
   
> Approved

## PSP

No new Items

## ci_lab

No new Items

## sch_lab

No new Items

## sample_app

No new Items

## sample_lib

No new Items

## to_lab

7. [PR #37](https://github.com/nasa/to_lab/pull/37) Fix #36, Use OS_MAX_QUEUE_DEPTH rather than 64.
   
> Approved

## elf2cfetbl

No new Items

## cFS-GroundSystem

8. [PR #85](https://github.com/nasa/cFS-GroundSystem/pull/85) Fix #72 and #71, Upgrades to PyQt 5 and sequence count fix

> Minor syntax update on line 79 of CommandSystem.py 
> Double check ignore file
> Remove commented code   
> Approved with changes


## cFS Bundle

No new Items

## Additional Items Reviewed

9. [PR #698] (https://github.com/nasa/cFE/pull/698) Fix #693, Utilize UT macros in sb_UT

> Approved

10. [PR #691] (https://github.com/nasa/cFE/pull/691) Fix #679, Alignment warnings in unit test

> Needs rebase
> Approved

11. [PR #690] (https://github.com/nasa/cFE/pull/690)  Fix #689, Align all software bus message definitions

> Split into 2 PR - 1 for Cmd, 1 for Tlm
> Will need rebase
> Concept Approved

12. [PR #452] (https://github.com/nasa/osal/pull/452) Fix #447, Resolve doxygen warnings

> Conditionally Approved pending offline review

# Invite list

- GSFC

  - Jacob Hageman (cFS Framework Lead)
  - Jonathan Wilmot (cFS Program Manager)
  - Alan Cudmore (cFS Architect)
  - Gerardo Cruz-Ortiz (cFS Management)
  - Dan Knutsen (cFS Developer)
  - Jay Czarnecki (Software Process Imp)
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation)
  - Leor Bleier (cFS Developer)

- JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming

- ARC

  - Chris Knight (SBN Developer & Research)
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

- LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

- MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

- GRC

  - Joe Hickey (cFS Developer)

- IV&V

  - Matt Grubb (SmallSat baseline, build testing)

- JHU/APL

  - Chris Monaco

- Guest

  - Dave McComas (GSFC)
