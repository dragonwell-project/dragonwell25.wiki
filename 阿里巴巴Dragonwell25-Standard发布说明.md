# 25.1.5.1.6+2
```
openjdk version "25.0.5.1.6" 2026-11-17
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-25.0.5.1.6+2-GA (build 25.0.5.1.6)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-25.0.5.1.6+2-GA (build 25.0.5.1.6, mixed mode, sharing)

```
## 特性
### 修复 CVE-2026-114938
- 阿里巴巴 Dragonwell 针对 OpenJDK 高危漏洞 CVE-2026-114938（Java4Shell）发布安全更新：Dragonwell 17.0.21.1.22+2、21.0.13.1.14+2、25.0.5.1.6+2 已修复该问题。该漏洞位于 HotSpot 的 AVX-512 VBMI Base64 解码 intrinsic 中，整数下溢可导致堆越界写；在支持 AVX-512 VBMI 的 x86-64 服务器上，攻击者可能利用该漏洞造成拒绝服务，甚至实现未经身份验证的远程代码执行；Dragonwell 8 和 11 不受影响。建议用户立即升级；如果无法立即升级，可以临时添加 -XX:-UseBASE64Intrinsics 关闭受影响路径，并在升级后移除该参数。
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|



# 25.0.5.0.5+8
```
openjdk version "25.0.5.0.5" 2026-10-24
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-25.0.5.0.5+8-GA (build 25.0.5.0.5)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-25.0.5.0.5+8-GA (build 25.0.5.0.5, mixed mode, sharing)

```
## 特性
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|


# 25.0.4.0.4+7
```
openjdk version "25.0.4.0.4" 2026-07-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-25.0.4.0.4+7-GA (build 25.0.4.0.4, mixed mode, sharing)

```
## 提交记录
|                                      summary                                       |                                   cr                                    |
|------------------------------------------------------------------------------------|-------------------------------------------------------------------------|
|[Misc] Update version                                                               |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)  |
|[Backport] 8378211: Test ChangedJarFile.java failed: missing "timestamp has changed"|[Issue#39]( https://github.com/dragonwell-project/dragonwell25/issues/39)|


# 25.0.3.0.3+9
```
openjdk version "25.0.3.0.3" 2026-04-21
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-25.0.3.0.3+9-GA (build 25.0.3.0.3)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-25.0.3.0.3+9-GA (build 25.0.3.0.3, mixed mode, sharing)

```
## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|


# 25.0.2.0.2+10(不推荐)
```
openjdk version "25.0.2.0.2" 2026-01-20
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-25.0.2.0.2+10-GA (build 25.0.2.0.2)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-25.0.2.0.2+10-GA (build 25.0.2.0.2, mixed mode, sharing)

```

## 注意
由于[G1: Optional Evacuations may evacuate pinned objects](https://bugs.openjdk.org/browse/JDK-8377811)影响,25.0.2.0.2和25.0.0.0.1版本在使用G1 GC时,可能会出现未知的数据损坏问题。建议使用25.0.3.0.3及以后版本。

## 提交记录
|       summary       |                                  cr                                   |
|---------------------|-----------------------------------------------------------------------|
|[Misc] Update version|[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|

# 25.0.0.0.1+36(不推荐)
```
openjdk version "25.0.0.0.1" 2025-09-24
OpenJDK Runtime Environment (Alibaba Dragonwell Standard Edition)-25.0.0.0.1+36-GA (build 25.0.0.0.1)
OpenJDK 64-Bit Server VM (Alibaba Dragonwell Standard Edition)-25.0.0.0.1+36-GA (build 25.0.0.0.1, mixed mode, sharing)
```

## 注意
由于[G1: Optional Evacuations may evacuate pinned objects](https://bugs.openjdk.org/browse/JDK-8377811)影响,25.0.2.0.2和25.0.0.0.1版本在使用G1 GC时,可能会出现未知的数据损坏问题。建议使用25.0.3.0.3及以后版本。

## 提交记录
|         summary         |                                  cr                                   |
|-------------------------|-----------------------------------------------------------------------|
|[Misc] Update version    |[Issue#2]( https://github.com/dragonwell-project/dragonwell25/issues/2)|
|[Misc] Create version.txt|[Issue#1]( https://github.com/dragonwell-project/dragonwell25/issues/1)|


