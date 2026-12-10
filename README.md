# 个人文件仓库

## 听书源已统一合并

书源在 [smdbhlll/tingshu-sources](https://github.com/smdbhlll/tingshu-sources) 维护，
一条订阅同时提供 **哔哩哔哩仅音频、听友听书和书音FM**：

```text
https://smdbhlll.github.io/tingshu-sources/external_sources.json
```

在「我的听书」的「源管理 → 添加」中使用上述地址。切换为统一订阅后，移除之前单独添加的B站订阅，避免重复显示。

本仓库的 `external_sources.json` 和原始B站 jar/dex 继续作为独立B站包的旧兼容入口保留；
它不会自动替换为不同入口包名。新用户和需要三源合并包的用户请使用上方唯一主订阅。

验证范围与构建方式见 [统一源仓库说明](https://github.com/smdbhlll/tingshu-sources)。
