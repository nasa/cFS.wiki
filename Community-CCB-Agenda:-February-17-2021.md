## Announcements

- HUGE Kudos to Jake, Beth, Alan, Jonathan, and Joe for responding to some hard questions at our townhall last week.
- What stood out to you about the workshop or the townhall in relation to cFS? What can we improve on?
- Next constellation: Draco! 

## Integration Candidate

IC 2021-02-02 - COMPLETED

[cFS Bundle](https://github.com/nasa/cFS/pull/182)
- [cFE](https://github.com/nasa/cFE/pull/1150)
- [osal](https://github.com/nasa/osal/pull/774)
- [psp](https://github.com/nasa/PSP/pull/250)
- [to_lab](https://github.com/nasa/to_lab/pull/84)
- [tblcrctool](https://github.com/nasa/tblCRCTool/pull/35)


## Items for Discussion

### @zanzaben

[cFE PR #1140](https://github.com/nasa/cfe/issues/1140) Fix #546 #547, api argument validation
> Alex said this is not ready for review yet - removed CCB:Ready tag in meeting . Provided quick summary of his analysis / needed changes.

[cFE PR #1168](https://github.com/nasa/cfe/issues/1168) Fix #735, add comment if null terminated or not.
> From ticket: Follow on with architectural discussion: "do we want follow the same pattern everywhere?" - Current rule: anything inside a message DOES NOT have to be null terminated because we can't control them. - Open new issues based on findings from this.

[osal PR #794](https://github.com/nasa/osal/issues/794) Fix #779, Change global vars to not be hidden by local vars.
> Approved.

[osal PR #813](https://github.com/nasa/osal/issues/813) Fix #798 #799, tests fail when no network
> Approved (squash the "752" commit).

[osal PR #816](https://github.com/nasa/osal/issues/816) Fix #752, Utilize UTASSERT_CASETYPE_NA to report OS_ERR_NOT_IMPLEMENTED
> Approved. 

#### Merged - FastTracked

[cFE PR #1147](https://github.com/nasa/cFE/pull/1147) Fix #1144, Add workflow action timeout  
[cFE PR #1146](https://github.com/nasa/cFE/pull/1146) Fix #1145, Update workflow action badge  
[cFE PR #1139](https://github.com/nasa/cfe/issues/1139) Fix #1070 for main branch (merge of 6.8.x after bookkeeping)  

### @jphickey

[cFE PR #1154](https://github.com/nasa/cfe/issues/1154) Fix #1020, refactor SB buffer descriptor object
> Approved.

[cFE PR #1156](https://github.com/nasa/cfe/issues/1156) Fix #981, implement better filename parser
> Approved.

[cFE PR #1158](https://github.com/nasa/cfe/issues/1158) Fix #790, allow directories and symlinks in FILELIST.
> Approved.

#### Merged - FastTracked

[cFE PR #1142](https://github.com/nasa/cfe/issues/1142) Fix #1141, pipe name unset  

[osal PR #811](https://github.com/nasa/osal/issues/811) Fix #809, cast args to printf in queue-test  

[osal PR #810](https://github.com/nasa/osal/issues/810) Fix #808, length-limited string length checks  

### skliper

[osal #787](https://github.com/nasa/osal/issues/787) Move general ASSERT* macros to ut_assert
> Approved.

[osal #815](https://github.com/nasa/osal/issues/815) Fix #814, UT Stub match macro behavior
> Approved.

[osal PR #818](https://github.com/nasa/osal/issues/818) Fix #817, Simplify name truncation in OS_CreateSocketName
> Approved.

[cFS-Ground System PR #156](https://github.com/nasa/cfs-groundsystem/issues/156) Fix #155, Remove unnecessary type translations
> Approved.

(https://github.com/nasa/osal/pull/820/files) Fix #819, Remove redundant logic #820
> Added in meeting. Approved.

### Merged - FastTracked

[cFE PR #1167](https://github.com/nasa/cfe/issues/1167) Fix #1166, Remove deployment guide reference  

[cFE PR #1167](https://github.com/nasa/cFE/pull/1167) Fix #1166, Remove deployment guide reference  

[cFE PR #1163](https://github.com/nasa/cFE/pull/1163) Fix #1162, Add CodeQL analysis to workflow  

[osal PR #789](https://github.com/nasa/osal/issues/789) Fix #788, Resolve coercion alters value warnings  

[osal PR #807](https://github.com/nasa/osal/issues/807) Fix #805, Null terminate when using strncpy  

[osal PR #800](https://github.com/nasa/osal/issues/800) Fix #796, Update os-impl-no-sockets.c to match APIs  

[osal PR #801](https://github.com/nasa/osal/issues/801) Fix #797, Update os-impl-no-symtab.c to match APIs  

[osal PR #778](https://github.com/nasa/osal/issues/778) Fix #777, Static allocation of DummyVec in OSC_INUM_TO_IVEC stub  

[osal PR #792](https://github.com/nasa/osal/issues/792) Fix #790, Return status from OS_ConsoleAPI_Init  

[osal PR #804](https://github.com/nasa/osal/pull/804)Fix #803, Add check of semaphore to avoid unreachable code in posix OS_BinSemCreate_Impl  

[osal PR #802](https://github.com/nasa/osal/pull/802) Fix #793, Remove unreachable code in OS_SocketOpen_Impl for BSD socket  

[osal PR #784](https://github.com/nasa/osal/pull/784) Fix #783, Initialize locals flagged in static analysis  

[osal PR #782](https://github.com/nasa/osal/pull/782) Fix #781, Terminate UT macro variadic lists  

[osal PR #776](https://github.com/nasa/osal/pull/776) Fix #775, Add CodeQL analysis to workflow  

[osal PR #786](https://github.com/nasa/osal/pull/786) Fix #785, Clean commented out code  

[osal PR #773](https://github.com/nasa/osal/issues/773) Fix #769, Apply standard formatting  

[osal PR #772](https://github.com/nasa/osal/issues/772) Fix #771, Add workflow timeout and format check  

[cFS-GroundSystem #158](https://github.com/nasa/cfs-groundsystem/issues/158) Fix #157, Apply formatting  

# Invite list

>  [P] = Present today

## NASA-GSFC

  - Jacob Hageman (cFS Framework Lead) [P]
  - Jonathan Wilmot (cFS Program Manager) [P]
  - Alan Cudmore (cFS Architect) [P]
  - Gerardo Cruz-Ortiz (cFS Management) [P]
  - Dan Knutsen (cFS Developer) [P]
  - Jay Czarnecki (Software Process Imp) [P]
  - Beth Timmons (GSFC Apps)
  - Dwaine Molock (Project Developer)
  - Anhelina Yurkova (cFS Test Automation) [P]
  - Olanrewaju Amoo [P]
  - Steven Seeger [P]
  - Jandlyn Bentley
  - Yasir Khan
  - Eric Pollack [P]
  - Ariel Adams [P]
  - Alex Campbell [P]
  - Alan Gibson
  - Emily Anderson [P]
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
  - Thad Fleming
  - Jonatahn Brandenburg

## NASA-ARC

  - Chris Knight(@CDKnight), SBN Developer & Researcher [P]
  - Joseph (Pat) Castle
  - Michael Scott [P]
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
