# 第三方组件与发布材料

声境的自有应用工程暂未在本仓库公开；第三方组件仍按各自适用许可证使用和分发。本页记录 3.0.0（versionCode 301）的材料核对进度，不替代上游许可证正文或表示所有分发义务已完成。

## 已确认的七个原始 JAR

以下制品从 Google Maven 或 Maven Central 取回后，完整 SHA-256 与冻结工程内 JAR 一致；许可证名称来自同版本 POM 或其父 POM，不仅凭文件名判断。

|组件精确坐标|POM 许可声明|上游制品元数据|
|---|---|---|
|androidx.annotation:annotation:1.9.1|Apache-2.0|[Google Maven](https://dl.google.com/dl/android/maven2/androidx/annotation/annotation/1.9.1/annotation-1.9.1.pom)|
|androidx.collection:collection:1.5.0|Apache-2.0|[Google Maven](https://dl.google.com/dl/android/maven2/androidx/collection/collection/1.5.0/collection-1.5.0.pom)|
|com.google.guava:guava:33.4.8-android|Apache-2.0（父 POM）|[Maven Central](https://repo.maven.apache.org/maven2/com/google/guava/guava-parent/33.4.8-android/guava-parent-33.4.8-android.pom)|
|org.jsoup:jsoup:1.23.2|MIT|[Maven Central](https://repo.maven.apache.org/maven2/org/jsoup/jsoup/1.23.2/jsoup-1.23.2.pom)|
|com.squareup.okhttp3:okhttp:3.12.13|Apache-2.0（父 POM）|[Maven Central](https://repo.maven.apache.org/maven2/com/squareup/okhttp3/parent/3.12.13/parent-3.12.13.pom)|
|com.squareup.okio:okio:1.15.0|Apache-2.0（父 POM）|[Maven Central](https://repo.maven.apache.org/maven2/com/squareup/okio/okio-parent/1.15.0/okio-parent-1.15.0.pom)|
|org.mozilla:rhino:1.8.1|MPL-2.0|[Maven Central](https://repo.maven.apache.org/maven2/org/mozilla/rhino/1.8.1/rhino-1.8.1.pom)|

制品身份已确认不等于最终 APK 的版权、NOTICE 和许可证文本交付已全部完成。Rhino 的源码提供及 MPL 告知需要单独处理，不能把所有 Java 依赖统一标为 Apache-2.0。

## 已整理的许可证正文

[Java 依赖许可证原文与源码入口](docs/licenses/README.md)收录八份保持原文的许可证文件、来源说明和哈希索引，并提供 Rhino 1.8.1 官方同版源码归档入口。此目录仅用于这些第三方组件，不代表声境整个应用开源，也不表示全部版权/NOTICE 已齐备。

## Media3 聚合制品

本地 `media3-full-1.11.1.jar` 不是一个已经确认的单一 Maven artifact。其 ZIP 项的名称、CRC32 和未压缩长度与 Google Maven 1.11.1 的多个 Media3 AAR 内 `classes.jar` 对应；这属于归档元数据证据，不是原始历史下载记录，也不等同于每项内容的 SHA-256 校验。仍需补齐聚合来源记录、对应版权与 NOTICE 材料。

## 来源模块与脚本

18 个来源模块的固定 tag 均已解析到具体 commit。GitHub Licensee API 在其中 9 个固定版本识别为 GPL-3.0，仓库树也含对应 GPLv3 `LICENSE`：`huangguoai`、`ikanbot`、`sorani`、`yeguo`、`missav`、`huangguo-old`、`duanju-one`、`huangdou`、`chaoliu`。另外 9 个固定 tag 的 Licensee API 返回 404，完整仓库树也未发现 `LICENSE`、`COPYING`、`NOTICE` 等许可类文件名。这只描述 API/文件检索结果，不证明它们没有许可或可以自由再分发；相应版权、授权与适用范围仍待核对。

### 组织统一许可政策

[guoapp-modules 索引的固定版本 README](https://github.com/guoapp-modules/index/blob/f9b3b3665ae98cf6dd65b6aea32d1979e086f05c/README.md)明确要求：上架模块以 GPL-3.0 发布、根目录保留模板许可证；仓库转入该组织后由维护者审核代码并打 tag。历史 vendor README 也作出集合的 GPL-3.0 声明；该说明保留“15 个”旧计数，而同提交实际索引有 25 项，当前使用其中 18 项，计数差异不作隐去。因而“9 个原子仓库未见单独 LICENSE”不等于没有任何许可声明，先前这部分证据已补齐到组织政策与实际 vendor 发布层面。具体版本的来源、版权告知和实际对应源码交付仍按分发内容核对，不把这些声明夸大为每个原作者另行出具的授权书。

### 已补回的实际引入来源

历史集成资料显示，这批模块直接取自已审阅的集合快照，而不是本轮查询的各模块独立 tag 端点。已通过固定提交重新核实：

- 来源集合：[skydeadpeng/hongguo-android-cast 固定提交](https://github.com/skydeadpeng/hongguo-android-cast/tree/323f73279820eb1cbdf9121c10e5fbf581b5b3d4)。
- 该提交的 [vendor 索引](https://github.com/skydeadpeng/hongguo-android-cast/blob/323f73279820eb1cbdf9121c10e5fbf581b5b3d4/vendor/source-modules/index.json)中，当前 18 模块的全部 36 个 manifest/main 哈希都与实际随包文件一致。
- [vendor README](https://github.com/skydeadpeng/hongguo-android-cast/blob/323f73279820eb1cbdf9121c10e5fbf581b5b3d4/vendor/source-modules/README.md)作出统一 GPL-3.0 bundle 声明。它是集合维护方的声明，应与各原始模块的来源及权利关系一并核对，不把它自动等同于每个原始作者的独立授权。
- 18 个 `runtime.js` 来自 Rhino 兼容转换规则；历史集成中的转换脚本与该固定提交的 [转换脚本](https://github.com/skydeadpeng/hongguo-android-cast/blob/323f73279820eb1cbdf9121c10e5fbf581b5b3d4/scripts/build-android-source-modules.cjs)逐字节相同。全部 54 个模块资产从最初 2.6.1 集成到当前 3.0.0 均未改变。

因此，先前记录的“17 个文件与独立 tag 不同、18 个 runtime 根路径不存在”只是比较对象不同的结果，不能直接当作声境有 17 个未解释的本地改动。已找到来源快照和转换规则；本轮尚未重新执行转换以证明生成结果可复现，仍需整理完整的实际源码/构建材料。

### 宿主中的 GPL 派生文件

当前编译输入中还有五份 Java 运行器文件明确标有 `GPL-3.0-only` 及上述上游来源：`SourceModuleRuntime`、`SourceRuntimeSupport`、`SourceRuntimeState`、`NetworkGuard`、`HlsVariantSelector`。其中四份沿用最初集成版本，一份后续有修订。这些不是仅留在仓库中的参考文件，来源/改动及实际分发的对应源码评估必须纳入它们，不能只提供 JS 或许可证文本就认定材料齐备。对应来源项目的 [GPLv3 许可证原文](docs/licenses/source-module-host-GPL-3.0.txt)已单独归档；该文件也与当前 APK 内保留的 GPL 正文字节一致。

APK 内约 40 个 JavaScript 文件原样可读。Java 层 R8 不处理这些脚本，自有源码保密目标也不改变已分发脚本的实际可见性。

## 公开 APK 前的具体待办

1. 依据已找到的固定 vendor 快照与转换规则，整理模块及五份 GPL Java 运行器的来源、修改说明、版权与适用对应源码提供方式；核实集合统一声明与原始模块权利关系。
2. 汇总全部实际分发依赖的完整许可证、版权及适用 NOTICE；确认 Rhino MPL-2.0 与 Media3 聚合材料的交付方式。
3. 把目录数据、插件运行依赖等既有许可材料和实际版本逐项关联；核对公开材料与最终 APK 内容相符。

存在 GPL 文本不等于已证明整个 App 必须采用 GPL；宿主与插件的实际组合边界仍需根据具体事实判断。同样，闭源的发布计划不代表可以省略依赖组件的义务。当前 3.0.0 功能验收已获维护者确认，APK 附件继续保持未公开，等待这些材料收口。
