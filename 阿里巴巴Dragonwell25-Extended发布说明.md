# 25.0.4.0.4+7
```
openjdk version "25.0.4.0.4" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Extended Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Extended Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4, mixed mode, sharing)

```
## 特性
### JIT
#### Code Reorder
- 在code cache中引入"NonProfiledHotCodeHeap"区域
- 将热点方法集中分配到这块独立代码区，可以有效降低branch misprediction以及icache miss导致的pipeline stall
- 通过-XX:NonProfiledHotCodeHeapSize= 指定区域大小，-XX:CompilerDirectivesFile=指定热点方法
- 具体参考：https://aliyuque.antfin.com/aone355606/gfqllg/sspqvloz3r6ppzy1
- Note: NonProfiledHotCodeHeap在-XX:+SegmentedCodeCache打开的情况下才能生效（通常此选项默认打开） 否则，会报“SegmentedCodeCache should be enabled when NonProfiledHotCodeHeapSize is specified”
## 提交记录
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
## 特性
### Runtime
#### Virtual Thread
- Backport 8369238: Allow virtual thread preemption on some common class initialization paths 修复在类初始化时可能导致的Virtual Thread的死锁问题
## 提交记录
|                                               summary                                               |                                   cr                                    |
|-----------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
|[Misc] Update version                                                                                |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)  |
|[Runtime] Backport 8369238: Allow virtual thread preemption on some common class initialization paths|[Issue#15]( https://github.com/dragonwell-project/dragonwell25/issues/15)|
|[Misc] fix default version date consistent with upstream                                             |[Issue#11]( https://github.com/dragonwell-project/dragonwell25/issues/11)|