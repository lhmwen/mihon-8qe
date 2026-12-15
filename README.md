# Mihon 扩展仓库：8se

人体摄影

给 Mihon 用的扩展仓库索引，把 `https://8se.me/` 的套图接进 Mihon。

## 在 Mihon 里添加

1. 设置 → 浏览 → **扩展仓库 → 添加**
2. 填本仓库的 Pages 地址（不带 `index.min.json`）：

```
https://<你的 GitHub 用户名>.github.io/<仓库名>/
```

3. 到 扩展 页找到「8色人体摄影」→ 安装 → 首次弹 trust 时确认签名指纹：

```
SHA-256: 01afe00de8d32536c29803abca613c159071045bd1b5e2aa1476ef09a1e45d6c
```

## 文件

| 文件 | 说明 |
|---|---|
| `index.min.json` | 扩展索引（Mihon 会自己拼 `/index.min.json`） |
| `tachiyomi-zh.basese-v1.0.0.apk` | 扩展包 |

## 说明

- 包名 `tachiyomi.extension.zh.basese`，版本 1.0.0，语言 `zh`
- 一个套图 = 一个漫画，唯一章节包含全部图片；只取图片，不含套图里的视频
- 签名指纹固定，换签名会导致 Mihon 拒装；升级时保持同一 keystore
