OpenJDK 近期披露了高危漏洞 **CVE-2026-114938**，也被称为 **Java4Shell**。该漏洞位于 HotSpot 的 AVX-512 VBMI Base64 解码 intrinsic 中，整数下溢可能导致堆越界写，进而造成拒绝服务，甚至实现未经身份验证的远程代码执行。

**Dragonwell 17、21 和 25 的标准版均已发布包含该漏洞修复的安全更新。Dragonwell 21 和 25 的扩展版修复版本预计于 2026 年 11 月 25 日发布。**

### 影响范围

该漏洞涉及 OpenJDK 17 及后续版本中尚未修复的相关实现，受影响系统须为 **x86_64（x64）架构，且 CPU 支持 AVX-512 VBMI 指令集**。

漏洞涉及的 Base64 intrinsic 是 JVM 为 Base64 操作提供的底层优化实现。实际风险还与应用是否能够触发受影响的代码路径有关，并非所有运行 Dragonwell 的系统都会受到影响。

本次安全更新涉及 Dragonwell 17、21 和 25。**Dragonwell 8 和 11 不受该漏洞影响。**

### 修复版本与发布进度

Dragonwell 17 仅提供标准版；Dragonwell 21 和 25 分别提供标准版与扩展版。截至 2026 年 11 月 20 日，修复版本和发布计划如下：

| JDK 版本 | 发行版本 | 包含修复的版本 | 发布状态 |
| --- | --- | --- | --- |
| Dragonwell 17 | 标准版（standard） | `17.0.21.1.22+2` | 已发布 |
| Dragonwell 21 | 标准版（standard） | `21.0.13.1.14+2` | 已发布 |
| Dragonwell 21 | 扩展版（extended） | 待公布 | 预计 2026 年 11 月 25 日发布 |
| Dragonwell 25 | 标准版（standard） | `25.0.5.1.6+2` | 已发布 |
| Dragonwell 25 | 扩展版（extended） | 待公布 | 预计 2026 年 11 月 25 日发布 |

扩展版的具体版本号及实际发布时间以正式发布公告为准。

详细更新信息请参阅：

- [Dragonwell 17 标准版发布说明](https://github.com/dragonwell-project/dragonwell17/wiki/%E9%98%BF%E9%87%8C%E5%B7%B4%E5%B7%B4Dragonwell17-Standard%E5%8F%91%E5%B8%83%E8%AF%B4%E6%98%8E)
- [Dragonwell 21 标准版发布说明](https://github.com/dragonwell-project/dragonwell21/wiki/Alibaba-Dragonwell-21-Standard-Edition-Release-Notes)
- [Dragonwell 25 标准版发布说明](https://github.com/dragonwell-project/dragonwell25/wiki/Alibaba-Dragonwell-25-Standard-Edition-Release-Notes)

### 升级建议

建议使用标准版的用户尽快升级至上表对应的修复版本，或后续明确包含该修复的版本。

使用尚未包含修复的 Dragonwell 21 或 25 扩展版的用户，可先采用下述临时缓解措施，并在修复版本发布后尽快升级。

升级时，请确认应用、后台服务和容器实际使用的 JDK 均已更新，并重启相关 Java 进程。仅替换 JDK 安装文件而不重启现有进程，不能使正在运行的应用获得修复。

### 暂时无法升级时的缓解措施

如果暂时无法升级，可在 Java 启动参数中加入：

```text
-XX:-UseBASE64Intrinsics
```

该参数会禁用受影响的 Base64 intrinsic 代码路径。例如：

```bash
java -XX:-UseBASE64Intrinsics -jar app.jar
```

请将参数加入实际使用的启动脚本、服务配置或容器启动命令中的 JVM 参数，并**重启相关 Java 进程**，使配置生效。

禁用 Base64 intrinsic 可能影响相关操作的性能。该措施用于临时缓解风险，不能替代升级至包含修复的版本。确认应用已运行在修复版本上后，可移除该临时参数，恢复 Base64 intrinsic 优化。

### 参考资料

- [Adoptium 关于 CVE-2026-114938（Java4Shell）的安全公告](https://adoptium.net/news/2026/11/temurin-november-2026-cspu-java4shell)