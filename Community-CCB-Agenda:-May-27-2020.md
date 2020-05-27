# New topics

- **GitHub Discussions:** How do we feel about replacing the mailing list?
  - Feature Announcement: [New from Satellite 2020: GitHub Discussions, Codespaces, securing code in private repositories, and more ](https://github.blog/2020-05-06-new-from-satellite-2020-github-codespaces-github-discussions-securing-code-in-private-repositories-and-more/#discussions)
  - Multiple Channel Example <https://github.com/ImageMagick/ImageMagick/discussions>
  - Q&A List Example <https://github.com/pnp/office365-cli/discussions>
  - Single thread Example <https://github.com/zeit/next.js/discussions/11106>
  


## Reminders

- Use draft pull request feature as default
- Use "Ready for CCB" and "Not Ready" labels proactively
- Use code owners feature: <https://github.blog/2017-07-06-introducing-code-owners/>

## Relevant Links

- How are you using cFS?: <https://form.jotform.com/200561554287052>
- GitHub project board: <https://github.com/orgs/nasa/projects/4> (only accessible to cFS team members)

# Completed Integration Candidate: COMBINED 2020-05-13

- [cFS Bundle PR #87](https://github.com/nasa/cFS/pull/87)
- [cFE PR #712](https://github.com/nasa/cFE/pull/712)
- [osal PR #477](https://github.com/nasa/osal/pull/477)
- [to_lab PR #39](https://github.com/nasa/to_lab/pull/39)
- [cFS-GroundSystem](https://github.com/nasa/cFS-GroundSystem/pull/90)

# In-Progress Integration Candidate: 2020-05-20

**Status: Having some doxygen errors in the userguide and some test errors when OMIT_DEPRECATED=true**

- [cFS Bundle PR #91](https://github.com/nasa/cFS/pull/91)
- [OSAL PR #482](https://github.com/nasa/osal/pull/482)
- [PSP PR #166](https://github.com/nasa/PSP/pull/166)
- [elf2cfetbl PR ](https://github.com/nasa/osal/pull/)
- [sch_lab PR ](https://github.com/nasa/sch_lab/pull/)
- [sample_lib PR ](https://github.com/nasa/sample_lib/pull/)
- [tblCRCTool PR ](https://github.com/nasa/osal/pull/)
- [to_lab PR ](https://github.com/nasa/to_lab/pull/)
- [cFS-GroundSystem PR #94](https://github.com/nasa/cFS-GroundSystem/pull/94)

## Fast Tracked Changes

- [cFS PR #89](https://github.com/nasa/cFS/pull/89) Fix #88, Only inline empty functions
- [OSAL PR #483](https://github.com/nasa/osal/pull/483) Hotfix for #374, object utilitys missing functional api tests
- [tblCRCTool PR #17](https://github.com/nasa/tblCRCTool/pull/17) Fix #16, Apply standard code style
- [sch_lab PR #40](https://github.com/nasa/sch_lab/pull/40) Fix #30, Apply standard style 
- [sample_lib PR #23](https://github.com/nasa/sample_lib/pull/23) Fix #15, Apply standard style 
- [to_lab #40](https://github.com/nasa/to_lab/pull/40) Fix #20, Apply standard code style 
- [elf2cfetbl PR #42](https://github.com/nasa/elf2cfetbl/pull/42) Fix #32, Apply standard code style


# Items to Review

## @jphickey

1. [OSAL PR #480] (https://github.com/nasa/osal/pull/480)  Fix #479, add name association to stub arguments 

    Approved

2. [cFE PR #713](https://github.com/nasa/cFE/pull/713) Fix #603, Full context info for EVS event stubs 

   Joe H. to spawn new issue to go through current unit tests and ensure things are not referred to by name (should not be to many)

3. [sample_app PR #67](https://github.com/nasa/sample_app/pull/67) Fix #66, Add extended context information to event hook 

    Approved

## @skliper


4. [cFE #554](https://github.com/nasa/cFE/issues/554) Provide configurable/customizable message abstraction layer 

   People should feel free to review and comment on offline

5. [cFS-Ground System PR #92](https://github.com/nasa/cFS-GroundSystem/pull/92)  Version 2 support and major update  

   Jake to write a new PR to fix issue #80

   Follow on meeting needed to discuss SBN updates

6-10. See [Fast Tracks](#fast-tracked-changes)

## @yammajamma

11. [OSAL PR #481](https://github.com/nasa/osal/pull/481)  Fix #380, Add OS_TimeBase Api Functional Tests 

    Approved

## @asgibson

12. [cFE PR #714](https://github.com/nasa/cFE/pull/714) Fix #704. Added stub for CFE_SB_DeletePipe in ut_sb_stubs.c 

    Approved

# Invite list

- GSFC

  - Jacob Hageman (cFS Framework Lead)[P]
  - Jonathan Wilmot (cFS Program Manager)[P]
  - Alan Cudmore (cFS Architect)[P]
  - Gerardo Cruz-Ortiz (cFS Management)
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp) [P]
  - Beth Timmons (GSFC Apps)[P]
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation)
  - Leor Bleier (cFS Developer)[P]

- JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming [P]

- ARC

  - Chris Knight (SBN Developer & Research)
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

- LaRC

  - Chris Thames (Lead/FSW Management)[P]
  - Noah Ryan (Software Developer)

- MSFC

  - Deanna Whitehead
  - Stefanie Justice
  - Lisa Vanderaar (Software lead)

- GRC
  - Joe Hickey (cFS Developer) [P]

- IV&V

  - Matt Grubb (SmallSat baseline, build testing)

- JHU/APL

  - Chris Monaco

- Guest

  - Dave McComas (GSFC)
