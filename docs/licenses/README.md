# Java 依赖许可证原文与源码入口

此目录保存声境 3.0.0 发布准备中已确认的部分 Java 依赖许可证原文，文件内容保持取证时字节不变。**这些是对应第三方组件的条款，不是声境整个应用的统一开源许可证，也不代表全部第三方告知已收齐。**

|组件|许可证原文|取得来源|
|---|---|---|
|AndroidX annotation 1.9.1|[原文](androidx-annotation-1.9.1-LICENSE.txt)|官方匹配 JAR 内 META-INF/androidx/annotation/annotation/LICENSE.txt|
|AndroidX collection 1.5.0|[原文](androidx-collection-1.5.0-LICENSE.txt)|官方匹配 JAR 内 META-INF/androidx/collection/collection/LICENSE.txt|
|Guava 33.4.8-android|[原文](guava-33.4.8-android-LICENSE.txt)|[上游 v33.4.8](https://raw.githubusercontent.com/google/guava/v33.4.8/LICENSE)|
|jsoup 1.23.2|[含版权原文](jsoup-1.23.2-LICENSE.txt)|官方匹配 JAR 内 META-INF/jsoup/LICENSE|
|OkHttp 3.12.13|[原文](okhttp-3.12.13-LICENSE.txt)|[上游 parent-3.12.13](https://raw.githubusercontent.com/square/okhttp/parent-3.12.13/LICENSE.txt)|
|Okio 1.15.0|[原文](okio-1.15.0-LICENSE.txt)|[上游 okio-parent-1.15.0](https://raw.githubusercontent.com/square/okio/okio-parent-1.15.0/LICENSE.txt)|
|Rhino 1.8.1|[含上游额外说明的完整原文](rhino-1.8.1-LICENSE.txt)|[上游 Rhino1_8_1_Release](https://raw.githubusercontent.com/mozilla/rhino/Rhino1_8_1_Release/LICENSE.txt)|
|Media3 1.11.1|[原文](media3-1.11.1-LICENSE.txt)|[上游 1.11.1](https://raw.githubusercontent.com/androidx/media/1.11.1/LICENSE)|

文件大小及 SHA-256 见 [manifest.json](manifest.json)。AndroidX、Guava、jsoup、OkHttp、Okio 和 Rhino 的本地原始 JAR 已与官方同坐标制品完整 SHA-256 一致；Media3 是聚合包，其结构核对边界与其余未决项见[第三方材料进度](../../THIRD_PARTY_NOTICES.md)。

## Rhino 1.8.1 对应版本源码

该组件以 `org.mozilla:rhino:1.8.1` 识别，POM 声明 MPL-2.0；上方保留的是上游完整许可证文件，不简化或覆盖其附带的例外、其他组件与版权说明。

官方 Maven Central 同版源码归档：

- [rhino-1.8.1-sources.jar](https://repo.maven.apache.org/maven2/org/mozilla/rhino/1.8.1/rhino-1.8.1-sources.jar)
- 大小：912671 字节。
- SHA-256：`2303a0e5aa222faae0b95865c25442da89ec14c0fc81ac1608f2a6095e3d2459`。

这是该第三方组件的对应版本来源入口，不是声境 Android 工程源码。后续实际分发还应确保入口和随包受许可内容、修改情况对应；本页不宣称已完成全 APK 的对应源码审计。

## 未决事项

本目录不替代所需版权、NOTICE 或任何其他实际适用文件的交付。部分上游根目录 NOTICE 路径返回404，不证明整个源码树中无 NOTICE；来源模块及本地 runtime 的授权、修改与对应源码问题仍在[主说明](../../THIRD_PARTY_NOTICES.md)单独列明。3.0.0 APK 当前仍保持未公开附件状态。
