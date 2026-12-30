# wang-yaml

[English](README.md) | 简体中文

有界 YAML 映射子集：复用内置 YamlConfig 可恢复严格解析器，非完整 YAML。Parse 返回 Ok/Data/Error，失败无部分对象。区分大小写 ASCII 键段（字母、数字、下划线、连字符，≤256字符），嵌套映射展开为点分键，拒绝原始点分键、重复、列表、标签/锚点/别名、歧义及嵌套空映射；根必须为映射或空文档。数字精确原文本，带引号字符串解码值保留，布尔/null 规范文本。限制1MiB UTF-8、8192标量/行、32层、4096项。DumpChecked 安全重建嵌套映射，返回 Ok/Text/Error，拒绝父子冲突、非法键及超限，最多1MiB输出/4096项；DumpFlat 失败/合法空均返回空。无配置执行。

消费者依赖及 import 使用 YamlCodec，发行包名保持不变。main 0.2.0，旧标签不变；实际 CWANG=0 19f26890 严格 root/test、4/4 VM，无新增原生证明。
