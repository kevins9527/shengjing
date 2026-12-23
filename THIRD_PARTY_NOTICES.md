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

54 个本地模块文件均与冻结索引哈希一致。同名上游标签下 36 个 `manifest.json`/`main.js` 中，19 个字节一致、17 个不同；18 个本地 `runtime.js` 在固定 tag 的上游对应根路径均返回 404。由此不能把上游 tag 归档直接当成当前随包模块的完整对应源码；本地改动、适配与源码提供关系仍待维护者补充说明。

APK 内约 40 个 JavaScript 文件原样可读。Java 层 R8 不处理这些脚本，自有源码保密目标也不改变已分发脚本的实际可见性。

## 公开 APK 前的具体待办

1. 补齐 GPL 模块与本地修改／适配文件的来源、改动说明、版权和必要的对应源码提供方式；确认缺少明确许可声明模块的授权范围。
2. 汇总全部实际分发依赖的完整许可证、版权及适用 NOTICE；确认 Rhino MPL-2.0 与 Media3 聚合材料的交付方式。
3. 把目录数据、插件运行依赖等既有许可材料和实际版本逐项关联；核对公开材料与最终 APK 内容相符。

存在 GPL 文本不等于已证明整个 App 必须采用 GPL；宿主与插件的实际组合边界仍需根据具体事实判断。同样，闭源的发布计划不代表可以省略依赖组件的义务。当前 3.0.0 功能验收已获维护者确认，APK 附件继续保持未公开，等待这些材料收口。
