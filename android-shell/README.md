# Float 小手机 · 安卓壳（FloatShell）

一个极薄的安卓 App 壳：全屏 WebView 直接加载你自己的线上站点，外加一个**不依赖 Google 服务**的
离线推送长连接。目标用户：安卓机上收不到 Web Push 的用户
（国行机无 GMS、或所在网络到不了 Google 推送服务器）。

## 它解决什么

| 能力 | 网页版（安卓 Chrome） | 安卓壳 |
| --- | --- | --- |
| 页面功能 | ✅ | ✅ 完全一致（加载同一网页） |
| 离线推送 | 依赖 FCM（需 GMS + 能连 Google） | ✅ 自建 Supabase Realtime 长连接，无 GMS 也能收 |
| 网页更新 | 自动 | ✅ 同样自动（壳只是浏览器，部署即生效） |

推送链路：`push-generate` 边缘函数生成完离线消息后，除了发 Web Push，
还会向 Supabase Realtime 的个人频道 `shellpush:<userId>` 广播一份；
壳内前台服务保持一条 WebSocket 长连接订阅该频道，收到即弹系统通知。
设置页的「测试」按钮走同一条链路，可直接验证。

## 一键构建（GitHub Actions）

仓库已带工作流 `.github/workflows/android-shell.yml`：

1. 在仓库 **Settings → Secrets and variables → Actions → Variables** 新建
   `SHELL_SITE_URL`，值为你的 HTTPS 站点地址。手动运行工作流时也可以临时填写
   `site_url`，它会覆盖仓库变量。
2. GitHub 仓库页 → **Actions** → **Build Android Shell APK** → **Run workflow**。
   （改动 `android-shell/**` 并推到 main 也会自动触发。）
3. 跑完后在该次运行的 **Artifacts** 里下载：
   - `float-shell-debug` —— debug 签名，**下载即可直接安装**，临时测试用；
   - `float-shell-release` —— 配置了下方签名 Secrets 时是正式签名包（长期使用选这个）；
     未配置时是未签名包（装不了）。

### 正式签名（推荐，想长期使用或覆盖更新就做）

**第 1 步：生成密钥（无需安装任何工具）**

打开 <https://apk-signing-configuration.netlify.app>，点「生成签名密钥」。密钥在你自己的浏览器里生成，
页面禁止一切网络请求，可以断网使用。生成后：

- 下载 `floatshell-release.jks`（签名密钥文件）和「备份说明 .txt」（含别名、密码、证书指纹），
  **一起加密保存**（见下方「密钥保管」）；
- 页面上会直接显示四个 Secret 的值，逐个点「复制」即可。

<details>
<summary>也可以用 keytool 在本地生成（需要已安装 JDK）</summary>

```bash
keytool -genkeypair -v -keystore floatshell-release.jks -storetype PKCS12 \
  -alias floatshell -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 floatshell-release.jks   # 得到一长串 base64（macOS 用 base64 -i floatshell-release.jks）
```

PKCS12 格式下密钥密码与密钥库密码相同。
</details>

**第 2 步：填写 GitHub Secrets**

仓库 **Settings → Secrets and variables → Actions → Secrets → New repository secret**，新建四个 Secret：

| Secret | 内容 |
| --- | --- |
| `SHELL_KEYSTORE_BASE64` | `.jks` 文件的 Base64（一整行） |
| `SHELL_KEYSTORE_PASSWORD` | 密钥库密码 |
| `SHELL_KEY_ALIAS` | 密钥别名，默认 `floatshell` |
| `SHELL_KEY_PASSWORD` | 密钥密码（PKCS12 格式下与密钥库密码相同） |

**第 3 步：运行工作流并下载**

Actions → **Build Android Shell APK** → **Run workflow**，跑完后在 Artifacts 下载 `float-shell-release`，
解压得到已签名的 `app-release.apk`。

工作流在构建前会校验这四项：只配置了一部分、Base64 不完整、密码或别名不对，都会在
「Prepare signing keystore」这一步直接报错并说明原因，不会悄悄产出未签名包；构建后会用 `apksigner`
校验签名，并在日志里打印证书 SHA-256 指纹（公开信息），可与生成页显示的指纹核对。
密钥只在运行期间解码到临时目录，构建结束即删除；密码和密钥内容不会出现在日志里。

注意：debug 包和 release 包签名不同，互相覆盖安装前要先卸载旧的。

### 密钥保管

- **`.jks` 和密码绝不能提交到仓库**（`.gitignore` 已忽略 `*.jks`、`*.keystore`），也不要发到聊天群、Issue 或公开网盘。
- GitHub Secrets 只能写入、不能读回，**不能代替备份**。请把 `.jks` + 备份说明放进加密压缩包
  （7-Zip / WinRAR 选 AES-256）或密码管理器附件，并至少再存一份离线副本（U 盘 / 移动硬盘）。
- 以后更新 APK 必须用同一把密钥签名才能覆盖安装；密钥丢失只能换新密钥，用户需卸载重装（App 内数据会清空）。
- 怀疑泄露时：删除四个 Secret，重新生成新密钥并更新 Secrets。

## 安装与首次设置

1. 把 APK 传到手机（微信文件传输助手 / 网盘 / 数据线均可），点开安装，
   系统提示「未知来源」时允许本次安装。
2. 打开 App → 正常登录账号。
3. 允许**通知权限**（首次启动会弹）。
4. 保活（收推送的关键，尤其国产 ROM）：
   - 系统设置里把「小手机」加入**电池优化白名单 / 无限制后台**；
   - 允许**自启动**（小米/华为/OPPO/vivo 在各自的手机管家里）;
   - 最近任务里把它**锁定**（下拉卡片 → 锁），避免一键清理杀掉。
5. 通知栏会有一条「小手机 · 后台连接」的常驻小通知——这是长连接保活的
   代价。不想看到可以长按它 → 把「后台连接」这个通知渠道关掉显示，
   **不要关「角色消息」渠道**。

设置 → 离线推送里点「测试」：杀掉后台，约 6 秒后应收到系统通知即为连通。

## 数据存放与迁移

壳内网页数据（聊天记录、角色等）存在 App 自己的 WebView 沙箱里，
和手机浏览器**不互通**。从浏览器搬家：

- 浏览器里 设置 → 数据管理 → **导出备份**，壳里同一入口**导入**；
- 或两边都登录同一账号，用**云端备份**过渡。

卸载 App 会清掉壳内数据，卸载前记得先导出或云备份。

## 更新模型

- **网页功能更新**：零成本。壳加载的是线上站点，Netlify 一部署，壳里即刻生效。
- **APK 更新**：只有改壳本身（推送逻辑、原生能力）才需要重新构建安装，预期很少。
  重新运行工作流即可，Secrets 不变，新包与旧包签名一致，可直接覆盖安装。

## 实现速览

```
android-shell/
├── app/src/main/java/app/floatphone/shell/
│   ├── MainActivity.kt   # 全屏 WebView：站内导航/外链/文件选择/下载/返回键
│   ├── PushService.kt    # 前台服务：借 WebView Cookie 取配置 → WS 长连接订阅 shellpush:<userId>
│   └── BootReceiver.kt   # 开机自启
└── ...gradle 工程
```

- 壳的 UA 追加了 ` FloatShell/<版本>`，网页可借 `window.AndroidShell`
  或 UA 识别壳环境；桥上有 `getVersion()` / `openAppSettings()` /
  `requestIgnoreBatteryOptimization()` 三个方法。
- 推送服务首次连上后会向站点注册一条合成订阅（endpoint `shell:<userId>`），
  用途是让离线消息排期的「账号已订阅」门控放行；服务端对它只做
  Realtime 广播，不做 Web Push 投递。
- 壳内设置页的「离线推送」开关由壳自动接管（显示为已开启且不可关），
  Web Push 在 WebView 里本来就不可用。

## 服务端前提

- Supabase 项目已按 `docs/push-supabase.sql` 配好离线推送（pg_cron + 边缘函数）。
- `supabase/functions/push-generate/index.ts` 需要是包含 shellpush 广播的最新版
  （改动后需重新部署边缘函数）。
- Realtime 广播用 service key 直接调 HTTP API，无需额外建表或改配置。
