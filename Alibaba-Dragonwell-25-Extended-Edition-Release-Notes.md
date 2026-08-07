# 25.0.4.0.4+7
```
openjdk version "25.0.4.0.4" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4, mixed mode, sharing)

```
## Feature
### JIT
#### Code Reorder
- Introduce a NonProfiledHotCodeHeap region in the code cache.
- Allocating hot methods together in this dedicated code region can effectively reduce pipeline stalls caused by branch mispredictions and instruction cache misses.
- Use -XX:NonProfiledHotCodeHeapSize= to specify the region size, and -XX:CompilerDirectivesFile= to specify the hot methods.
- For details, see: https://aliyuque.antfin.com/aone355606/gfqllg/sspqvloz3r6ppzy1
- Note: NonProfiledHotCodeHeap takes effect only when -XX:+SegmentedCodeCache is enabled, which is usually the default. Otherwise, the following error will be reported: "SegmentedCodeCache should be enabled when NonProfiledHotCodeHeapSize is specified"
## Commit logs
|                                            summary                                            |                                    cr                                     |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
|[Misc] Update version                                                                          |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)    |
|[Backport] 8378211: Test ChangedJarFile.java failed: missing "timestamp has changed"           |[Issue#39]( https://github.com/dragonwell-project/dragonwell25/issues/39)  |
|[Misc] Fix test failure of test/jdk/java/lang/management/MemoryMXBean/MemoryTest.java          |[Issue#37]( https://github.com/dragonwell-project/dragonwell25/issues/37)  |
|[Misc] Fix test failure of TestHandshake.java                                                  |[Issue#34]( https://github.com/dragonwell-project/dragonwell25/issues/34)  |
|[Misc] Remove UseCounterDecay from GetNMethodTest.java                                         |[Issue#29]( https://github.com/dragonwell-project/dragonwell25/issues/29)  |
|[JIT] Static code reorder: allocate hottest methods into new code heap "NonProfiledHotCodeHeap"|[Issue#248]( https://github.com/dragonwell-project/dragonwell21/issues/248)|


# 25.0.3.0.3+9
```
openjdk version "25.0.3.0.3" 2026-04-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.3.0.3+9-GA (build 25.0.3.0.3)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.3.0.3+9-GA (build 25.0.3.0.3, mixed mode, sharing)

```
## Feature
### Runtime
#### Virtual Thread
- Backport 8369238: Allow virtual thread preemption on some common class initialization paths
## Commit logs
|                                               summary                                               |                                   cr                                    |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
|[Misc] Update version                                                                                |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)  |
|[Runtime] Backport 8369238: Allow virtual thread preemption on some common class initialization paths|[Issue#15]( https://github.com/dragonwell-project/dragonwell25/issues/15)|
|[Misc] fix default version date consistent with upstream                                             |[Issue#11]( https://github.com/dragonwell-project/dragonwell25/issues/11)|