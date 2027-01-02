# wang-yaml

[English](README.md) | 简体中文

有界 YAML 映射子集：复用内置 YamlConfig 可恢复严格解析器，非完整 YAML。Parse 返回 Ok/Data/Error，失败无部分对象。区分大小写 ASCII 键段（字母、数字、下划线、连字符，≤256字符），嵌套映射展开为点分键，拒绝原始点分键、重复、列表、标签/锚点/别名、歧义及嵌套空映射；根必须为映射或空文档。数字精确原文本，带引号字符串解码值保留，布尔/null 规范文本。限制1MiB UTF-8、8192标量/行、32层、4096项。DumpChecked 安全重建嵌套映射，返回 Ok/Text/Error，拒绝父子冲突、非法键及超限，最多1MiB输出/4096项；DumpFlat 失败/合法空均返回空。无配置执行。

消费者依赖及 import 使用 YamlCodec，发行包名保持不变。main 0.2.0，旧标签不变；实际 CWANG=0 19f26890 严格 root/test、4/4 VM，无新增原生证明。

## 显式有界标量序列读取

`ReadScalarSequence(text,keyPath,maximumItems)` 是对现有可恢复、有界 YAML 解析器的独立只读接口。空 keyPath 表示读取根序列；否则使用区分大小写的 ASCII 点分映射键段（不支持数组索引、通配符或字面点分键）。遍历经过的映射键必须是合法键段。仅返回选中序列的有序字符串、布尔值和 null；数字原文以 JSON 字符串保留，与解码后内容相同的带引号字符串不区分，不自动转换数字。检查 `ScalarSequenceResult.Ok`、`Error`、`Data`（JSON 数组）及 `Count`。空数组合法，拒绝时返回空数组且 Count=0。maximumItems 为 0–4096；现有 1 MiB UTF-8 文档、8192 标量/行、32 层及 4096 解析项限制继续适用。

底层解析并限制整个文档；本接口仅检查选中序列的应用结构及经过的映射键，不验证其他分支的应用 schema。选中序列中的嵌套集合、标签、锚点、别名、非空流式集合及非法语法拒绝。现有 `Parse`、`Get`、`DumpChecked`、`DumpFlat` 保持仅映射、不变。不提供完整 YAML、序列写入、配置执行或真实 VPN/应用配置验收。

增量真实验收：官方 Wang 1.1.0、CWANG=0、托管 Linux x64，修正后测试文件严格所有权检查 1/1，`tests/ScalarSequence.test.wang` 两个指定用例 Source 2/2、Native 2/2。此前 Mac ARM64 产品模块严格所有权检查通过；修正后的 Mac 测试文件未运行。仅小型合成元数据，未验证 WBC、跨平台/全量、安装后消费者、真实配置或性能。
