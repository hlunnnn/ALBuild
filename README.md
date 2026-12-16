<div align="center">
  <img src="https://count.getloli.com/@azurlanejmbq?name=azurlanejmbq&theme=moebooru&padding=7&offset=0&align=top&scale=1&pixelated=1&darkmode=auto" alt="访问计数" />
  <h3 align="center">AL Build</h3>

  ![forks](https://img.shields.io/github/forks/Chtholly344/AL-Build.svg?style=flat&label=Forks)
  ![stars](https://img.shields.io/github/stars/Chtholly344/AL-Build?style=flat&label=Stars)
  ![issues](https://img.shields.io/github/issues/Chtholly344/AL-Build?label=Issues)
  
  <p align="center">
    使用 Github Workflow 一键构建对应区服的 APK/XAPK 安装包
    <br />
    <br />
    <a>发现问题？提交</a>
    <a href="https://github.com/Chtholly344/AL-Build/issues">Issue</a>
  </p>
</div>

---

## 免责声明
！本项目仅供学习、研究与交流之用。请在遵守当地相关法律法规的前提下使用。

**使用者在下载、运行或获取本项目相关内容后，请务必在 24 小时内将其从计算机或存储介质中完全删除。**

使用者因违反法律法规、未按提示删除或违反本声明规定，从而触犯法律或造成任何直接/间接损失的，其后果均由使用者本人自行承担，本项目开发者/维护者不承担任何明示或暗示的法律责任。一旦开始使用或下载本项目，即视为您已完全知晓并同意本声明的所有条款。

---

## 风险及注意事项
- **账号风险**：使用本项目（及相关修改后的应用程序）可能涉及不可预测的潜在风险。若您选择继续使用，须自行承担由此引发的一切后果，包括但不限于账号被限制登录、功能封禁或永久注销。
- **签名&登录**：由于重新打包后的应用程序签名与官方原版不一致，可能导致第三方快捷授权登录失效。遇到此类情况，请优先采用二维码扫码或手机验证码的方式进行登录。

---

## 预览
<div align="center" >
  <img src="./assets/images/preview.png" width="500" alt="截图">
</div>

---

## 项目目录
```

├── 📁 .github
│    └── 📁 workflows
│         ├── ⚙️ main.yml  # APK 构建流
│         ├── ⚙️ xapk.yml  # XAPK 构建流
│         ├── ⚙️ build-uc.yml  # 九游服 (UC) APK 构建流
│         └── ⚙️ generate-release.yml  # 标签触发，多区服矩阵构建并发布 Release
├── 📁 assets
│    ├── 📁 images  # 图片
│    ├── 📁 key  # 签名文件
│    │    ├── 📄 testkey.pk8
│    │    └── 📄 testkey.x509.pem
│    └── 📄 merge_build.sh  # 构建脚本 
├── 📝 config.json.example  # 区服配置示例（配合 generate-release.yml）
└── 📝 README.md

```

---

## 已知且不会解决的问题
- **KR服**：启动无响应，可能触发反作弊机制。
- **HW服**：启动界面卡顿，已确认是由于 HMS Core 的签名验证问题导致。

---

## 九游服 (UC) 构建方式

九游服包名为 `com.bilibili.blhx.uc`，是单 APK 渠道包，走 **APK 模式**（不是 XAPK）。仓库已提供专用工作流 `.github/workflows/build-uc.yml`，其中固化了区服名 `UC` 与九游官方 APK 直链。

### 方式一：手动触发（推荐）

1. 打开仓库 **Actions** → 选择 `UC 九游服 APK Build Work` → **Run workflow**（分支选 `main`）。
2. 等待构建完成，进入 **Releases**，找到标签为 `UC-<JMBQ版本>-APK` 的发布（如 `UC-3.4.0-APK`）。
3. 下载全部 `UC-V.<游戏版本>.7z.00*` 分卷，解压 `UC-V.<游戏版本>.7z.001`，得到重新签名的 `com.bilibili.blhx.uc.apk`。

### 方式二：推送标签触发

```bash
git tag build-uc-v1
git push origin build-uc-v1
```

工作流触发条件为 `build-uc-*` 标签，后续更新可依次使用 `build-uc-v2`、`build-uc-v3`…

### 游戏更新后如何更新下载直链

九游官方直链形如 `https://downali.9game.cn/s1/.../..._com.bilibili.blhx.uc.apk?...`，会随版本变化：

1. 打开九游碧蓝航线专区 `https://www.9game.cn/bilanhangxian/`（建议桌面 UA），在页面源码中搜索 `com.bilibili.blhx.uc.apk`，取出完整 `downali.9game.cn` 链接。
2. 修改 `.github/workflows/build-uc.yml` 中的 `APK_URL`，提交推送后再触发构建。

### 注意事项

- **签名与登录**：重打包后的签名与官方九游包不一致，无法覆盖安装，需先卸载原版（会清除本地数据，请确认已绑定账号）；九游 SDK 快捷登录可能失效，建议使用游戏内账号密码或扫码登录。
- **MOD 兼容性**：脚本会向 `UnityPlayerActivity` 构造函数注入补丁，若某版本类名/方法被混淆，构建会在 `PATCH_APK` 阶段报错中止（`UnityPlayerActivity.smali 未找到` / `未找到构造函数`），需要调整脚本或等待 JMBQ 补丁适配。
- **本地构建**：需 Linux 或 WSL 环境，安装 JDK 21、Android build-tools、`jq`、`7z`、`unzip`、`zip`、`curl`，并设置 `ANDROID_HOME` 与 `GITHUB_ENV=/dev/null`，然后执行 `bash assets/merge_build.sh UC "<APK直链>"`。

---

## 相关仓库
1. ~~[JMBQ/azurlane](https://github.com/JMBQ/azurlane) (被封禁)~~
2. [JMBQ01/azurlan](https://github.com/JMBQ01/azurlan)
2. [n0k0m3/PerseusCI](https://github.com/n0k0m3/PerseusCI)

---

## Star历史
[![Star History Chart](https://api.star-history.com/svg?repos=Chtholly344/AL-Build&type=Date)](https://star-history.com/#Chtholly344/AL-Build&Date)