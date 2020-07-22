# Discussion topics

> The topic below was discussed 12:00-12:30. Community would like to also receive status report on changes to v7.0. A monthly review or written report for stakeholders should summarize the changes/fixes made in the pervious period. Status could be written; steering and priorities discussions should be in a meeting. Consider a theme for each month, where tickets on a particular topic are bundled.

- CCB Cadence Change Proposal: There is a desire to make this as useful as possible for everyone involved. Thanks to @skliper for the ideas
  - Daily-ish: Developers and stakeholders review and comment on pull requests on GitHub
  - Weeky-ish+: Developer-focused meeting for targeted live code review and design discussions. Invite stakeholders as necessary.
  - Monthly: Stakeholder Meeting to Discuss all code changes at a high level.
  - Quarterly: Wider community meeting to discuss the 5 things resolved, next 5 immediate tasks, and top five big items
- Communicating Progress:
  - Regular newsletter with issues resolved and other announcements
  - What is a good cadence for this?
  - What content would you like to see?
- [cFS-Caelum Development](https://en.wikipedia.org/wiki/Caelum): It's pointy and useful! Tag your new PRs with the `cFS-Caelum` and assign it to the corresponding repository's milestone.
  - Focused on breaking changes for Gateway
  - What other features should go into it?
  - Should we put new things into the D-Constellation? 
> From Jake: supporting the header customization; removing the deprecated code to make it a clean certification product; rearrange command and telemetry packets to support consistent layout of commands and telemetry; continue functional test updates including high quality functional testing of APIs; continue documentation cleanup and completion; possibly convert cFE config options; continue to address any discovered bugs.
## In-Progress Integration Candidate: 2020-06-24

We're almost there! Discovered a new bug in the cFS-GroundSystem which @lbleir-GSFC promptly resolved
- We need a way to automate testing the GUI.

1. [cFS PR #108](https://github.com/nasa/cFS/pull/108)
2. [cFE PR #765](https://github.com/nasa/cFE/pull/765)
3. [osal PR #535](https://github.com/nasa/osal/pull/529)
4. [PSP PR #176](https://github.com/nasa/PSP/pull/176)
5. [elf2cfetbl PR #47](https://github.com/nasa/elf2cfetbl/pull/47)
6. [cFS-GroundSystem PR #109](https://github.com/nasa/cFS-GroundSystem/pull/109)

## New Fast-tracked PRs in this Integration Candidate 

1. [osal PR #548]() Fix #547 - ut_assert doc updates 

See [cFS PR #108](https://github.com/nasa/cFS/pull/108) for other PRs in this Integration Candidate.

# Pull Requests and Issues for Discussion

## @JandlynBentley-atNASA

[cFS PR #115](https://github.com/nasa/cFS/pull/115) Fix #114, Add new installation instructions to the readme

## @astrogeco

[psp PR #178](https://github.com/nasa/PSP/pull/178) Resolve #177, Add baseline and build to version.h (Merged)
[cFS-GroundSystem PR #548](https://github.com/nasa/osal/pull/548) Fix #547 - ut_assert doc updates (Fast Tracked)    

# Open Pull Requests

Walk through the board and identify anything that needs to be closed out for cFS-Bootes
- Project Board: <https://github.com/orgs/nasa/projects/4>

# Invite list

## GSFC
>  [P] = Present today
  
  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager) 
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer)  
  - Jay Czarnecki (Software Process Imp) [P] 
  - Beth Timmons (GSFC Apps) [P]
  - Dwaine Molock (Project Developer) [P]
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Leor Bleier (cFS Developer)
  - Olanrewaju Amoo [P]
  - Jandlyn Bentley [P]
  - Yasir Khan [P]
  - Eric Pollack [P]
  - Jandlyn Bentley
  - Garrett Faucher [P] 

## JSC

  - Steve Duran (PSP, OSAL Developer)
  - Ron Maglothin (Lunar CATALYST Developer)
  - Allen Brown (AES Developer)
  - Thomas Brain (AES Integration)
  - Tam Ngo AES Lead
  - Carrejo, Daniel Systems
  - Schlesinger, Adam Avionics and Software
  - Thad Flemming 

## ARC

  - Chris Knight (SBN Developer & Research) [P]
  - Joseph (Pat) Castle
  - Michael Scott
  - Craig Pires

## LaRC

  - Chris Thames (Lead/FSW Management)
  - Noah Ryan (Software Developer)

## MSFC

  - Deanna Whitehead
  - Stefanie Justice [P]
  - Lisa Vanderaar (Software lead)

## GRC
  - Joe Hickey (cFS Developer)  

## IV&V

  - Matt Grubb (SmallSat baseline, build testing)

## JHU/APL

  - Chris Monaco

## Guests

  - Dave McComas (GSFC)
