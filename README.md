# VIPFucker 更新渠道

本分支根目录的 [stable.json](stable.json) 供正式版使用，[canary.json](canary.json) 供尝鲜版使用。两个渠道可以同时推荐同一个正式版。

| 字段 | 填写规则 |
| --- | --- |
| version | APK 的完整 versionName，如 0.0.10-b2 或 0.0.10 |
| tag | 在 version 前加 v，与已发布的 GitHub 标签完全一致 |
| apk_url | https://github.com/qianqi32/vipfucker/releases/download/{tag}/VIPFucker-{tag}.apk |
| updated_at | 修改指针的 UTC 时间，使用 ISO 8601 格式，以 Z 结尾 |

客户端按 tag 查询 GitHub Release 并核对资产名和下载地址。apk_url 供人工核对。

## 手动更新

1. 上传带 -bN 标签的预发布版并确认 APK 可下载后，更新 canary.json 的四个字段。
2. 验证尝鲜版后，发布去掉 -bN 的正式版，使用相同签名和更高的 versionCode。正式版渠道只接受正式 Release。
3. 晋升时将 stable.json 的四个字段改为正式版信息。若尝鲜渠道尚未进入下一轮，也将 canary.json 指向该正式版。
4. 检查两个文件的 GitHub Raw 内容和客户端显示。切换渠道不会降级已安装的应用。
