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


N/A