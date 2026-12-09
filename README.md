# Overlay Studio 通用模板库

Overlay Studio 工作台「通用模板库」页签的权威来源。每个通用模板一个条目，**单独安装、单独更新**；
本机 `data/overlay-studio/library` 只是缓存，不是权威。

客户端按 `OVERLAY_LIBRARY_RAW_BASE` > data 侧 `library-source.json` 的 `rawBase` > `repo`+`ref`
（推导 `https://raw.githubusercontent.com/<repo>/<ref>/`）解析地址，逐文件校验 sha256 后按需下载。

## 目录结构

```
index.json                              # 库索引：条目元信息 + entrySha256（客户端按它校验 entry.json）
entries/<slug>/<version>/
  entry.json                            # 条目元信息 + 媒体清单 + 预览指针
  template.json                         # 发布态记录（video-template 或 ppt-reference）
  cover.jpg / preview.mp4               # 封面与压缩预览（派生件；PPT 条目无）
  media/<uuid><ext>                     # 条目自有媒体（<uuid> 即安装后的 data media uuid）
```

- `slug` 用 `[a-z0-9-]+`，`version` 用 `x.y.z`。
- 条目分两类：`kind=video-template`（记录格式 `overlay-video-template` v1）与
  `kind=ppt-reference`（`overlay-ppt-reference-template` v1）。
- 全部文件都在本仓里，不走 Release 外链；确需外链的例外才用 `entry.json` 的外部资产字段
  （安装时按 sha256 下载）。

## 硬性政策

- **只发压缩预览，不发原片**：`role=presenter` 的示例人物视频一律不入库，`sampleVideo` 必须为 `null`。
- 单个文件（媒体、封面、预览）上限 **64MB**。
- 媒体与预览的哈希必须登记在 Easel 侧
  `skills/builtin/overlay-studio/references/public-library-exceptions.json`（库内清单不能自我审批）。
- 门禁只扫文本与哈希，**不看画面**：截图、产品界面、logo、人脸必须人工看过再入库。
- 只放通用模板；个人/品牌模板留在本地，不进本仓。

## 维护命令

在 Easel 仓库根目录执行（脚本在技能里，不随本仓分发）：

```bash
S=skills/builtin/overlay-studio/scripts/library.py
python3 $S reindex     # 按 entries/ 重写 index.json（含 entrySha256）
python3 $S validate    # 结构、引用闭合、政策门禁、哈希白名单
```

改动既有条目请**升版本号**（新建 `entries/<slug>/<x.y.z>/` 后 `reindex`）：
客户端同 slug 安装新版本时，会覆盖自己装过且未被改动的模板与媒体，并清理旧版独占素材。

## 贡献

只走 PR，不直接推默认分支：建分支 `library/<slug>-<version>`，连同 `index.json` 一起提交。
详见 `skills/builtin/overlay-template-publish` 与 `docs/overlay-library-standard.md`。
