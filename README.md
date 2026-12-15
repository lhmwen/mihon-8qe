# Mihon 扩展仓库：8色人体摄影

给 Mihon 用的扩展商店，把 `https://8se.me/` 的套图接进 Mihon。

## 在 Mihon 里添加

设置 → 浏览 → **插件商店**（旧版叫「扩展仓库」）→ **+ 添加**，然后按你的 Mihon 版本填下面之一：

### 新版 Mihon（商店格式，推荐）

```
https://lhmwen.github.io/mihon-8qe/store.json
```

签名指纹已写在 `store.json` 里，安装扩展时**不需要再手动信任**。

### 旧版 Mihon（传统索引格式）

```
https://lhmwen.github.io/mihon-8qe/index.min.json
```

注意必须带 `/index.min.json`；旧版会再去读同目录的 `repo.json`。

装扩展时如弹 trust，签名指纹确认：

```
SHA-256: 01afe00de8d32536c29803abca613c159071045bd1b5e2aa1476ef09a1e45d6c
```

## 文件

| 文件 | 说明 |
|---|---|
| `store.json` | 新版商店描述符（NetworkExtensionStore） |
| `repo.json` | 传统仓库元信息（旧版索引入口用） |
| `index.min.json` | 传统扩展索引 |
| `tachiyomi-zh.basese-v1.0.1.apk` | 扩展包 |
| `icon.png` | 图标 |

## 说明

- 包名 `tachiyomi.extension.zh.basese`，版本 1.0.1（code 2），语言 `zh`
- 1.0.1 修复：图片请求补上 `Accept: image/...` 头，绕过 `img.xchina.io` 的 Cloudflare 403
- 一个套图 = 一个漫画，唯一章节包含全部图片；只取图片，不含套图里的视频
- 签名指纹固定，换签名会导致 Mihon 拒装；升级时保持同一 keystore 并同步 `store.json`、`index.min.json` 里的版本号与 APK 文件名
