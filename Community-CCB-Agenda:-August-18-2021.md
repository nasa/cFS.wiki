## Latest Integration Candidate

IC:2021-08-17, [MERGED]!
<https://github.com/nasa/cFS/pull/340>

**Combines**

[cFE PR #1808](https://github.com/nasa/cFE/pull/1808), v6.8.0-rc1+dev873

### NOTE

This moves the `sample_lib` into the new `libs` directory. When you pull this version
the old `sample_lib` files will stay inside apps and a new one will be created under `libs`.
Remember to remove the one in apps so your local build succeeds cleanly


## Items for Discussion

### @skliper

[cFE PR #1822](https://github.com/nasa/cfe/issues/1822) Fix #1821, Group MSG APIs documentation by header type

[cFE PR #1832](https://github.com/nasa/cfe/issues/1832) Fix #1831, Consolidate msg get/set doxygen group

[cFE PR #1802](https://github.com/nasa/cFE/pull/1802) [Community:jbohren-hbr] Adding note on SB undefined behavior with SB_PEND_FOREVER and CFE_SB_DeletePipe()

[cFE PR #1777](https://github.com/nasa/cfe/issues/1777) [Community:jbohren-hbr] Adding test to cfe_testcase app demonstrating non-detection of pipe destruction by CFE_SB_ReceiveBuffer 

### @zanzaben

[cFE PR #1833](https://github.com/nasa/cfe/issues/1833) Fix #1824, Add missing cases for msg id func tests

### @pepepr08

[cFE PR #1836](https://github.com/nasa/cfe/issues/1836) Fix #473, Adding coverage tests to cFE TIME

### @jphickey

[osal PR #1131](https://github.com/nasa/osal/issues/1131) Fix #1130, add test case types similar to NA

[cFE PR #1756](https://github.com/nasa/cfe/issues/1756) Fix #1755, separate variable for OSAL status

[cFE PR #1809](https://github.com/nasa/cfe/issues/1809) Fix #1807, increase SB pool max size bucket

[cFE PR #1816](https://github.com/nasa/cfe/issues/1816) Fix #1815, add retroactive CFE status asserts

### @nmullane

[cFE PR #1806](https://github.com/nasa/cfe/issues/1806) Fix #1805, Add test for ES BackgroundWakeup

[cFE PR #1782](https://github.com/nasa/cfe/issues/1782) Fix #1679, Add functional tests for resource misc

[cFE PR #1828](https://github.com/nasa/cfe/issues/1828) Improve tbl coverage tests

### @ArielAdams

[cFE PR #1814](https://github.com/nasa/cfe/issues/1814) Fix #1794, Subscribe to Message Limit Greater Than CFE_PLATFORM_SB_DEFAULT_MSG_LIMIT

[cFE PR #1811](https://github.com/nasa/cfe/issues/1811) Fix #1787, Success Test for CFE_ES_GetMemPoolStats

[cFE PR #1813](https://github.com/nasa/cfe/issues/1813) Fix #1786, Success Test for CFE_ES_RestartApp

[cFS PR #339](https://github.com/nasa/cfs/issues/339) Fix #338, Add MISRA Addons for cppcheck


