# Suno Downloader · Suno 下载器 · Chrome 扩展

**简体中文** | [English](README.en.md)

在 Suno 网页右下角打开歌曲列表，将**本人或已获授权作品**的播放源音频保存为 `.m4a` 或 `.webm`，方便个人备份。

自动识别当前页面中的歌曲链接，显示封面、歌名、作者、时长和风格；点击每首歌曲旁的「下载」即可保存。扩展不录音、不转码，保留获取到的播放源音频，不代表下载的是无损母带、WAV 或分轨文件。

**当前版本：v1.3.0 · Manifest V3 · 无需构建、无需安装依赖。**

> **Suno Downloader** is a lightweight Chrome extension (Manifest V3) that discovers song links on suno.com and saves playback-source audio as M4A/WebM (Opus) for your own or authorized works. It provides a song list, cover art and metadata, with no recording, transcoding or build step. See the [English README](README.en.md) for installation, permissions and guidance for coding agents.

## 安装

### 方式一：下载发布包

1. 前往 [Releases](../../releases/latest)，在页面底部 Assets 下载 **Source code (zip)**。
2. 解压 ZIP，找到包含 `manifest.json` 的文件夹（源码包通常名为 `suno-downloader-1.3.0`）。
3. 在 Chrome 地址栏输入 `chrome://extensions`，打开右上角「开发者模式」。
4. 点击「加载已解压的扩展程序」（部分版本显示「加载未打包的扩展程序」），选择上面的文件夹。
5. 打开或刷新 [Suno](https://suno.com)，右下角出现「⬇ Suno 下载」即安装完成。

### 方式二：下载源码

在本仓库点击 **Code → Download ZIP** 并解压。也可使用仓库首页 Code 菜单中提供的 HTTPS 地址克隆。

然后按上述第 3～5 步加载仓库根目录。`manifest.json` 就在根目录，不需要编译或打包。

## 使用

1. 打开歌曲页、个人主页或包含歌曲链接的 Suno 页面。
2. 点击右下角「⬇ Suno 下载」，查看自动扫描到的歌曲列表。
3. 在目标歌曲右侧点击「下载」，等待下载音频、按需获取密钥和格式校验完成。
4. 文件通过浏览器下载，保存位置由 Chrome 的下载设置决定；若设置了「每次下载前询问保存位置」，请选择保存路径。

当前歌曲会置顶，页面歌曲链接约每 2 秒重新扫描一次。列表只包含页面已经加载的链接；滚动页面后可能出现更多歌曲。当前版本逐首下载，没有「全部下载」按钮。

登录与访客模式均有对应处理路径，是否成功取决于作品可见性、账户权限和 Suno 当前接口限制。页面显示「已保存」表示已触发浏览器下载，最终结果请以 Chrome 下载列表为准。

## 权限与隐私

发布包仅包含扩展源码、说明文档和使用虚构数据的离线测试，不包含真实账号资料、个人歌曲、浏览器截图、Cookie 或令牌。

| 权限 / 域名 | 用途 |
| --- | --- |
| `cookies` + `suno.com` | 匿名取密钥失败时，按需读取 Suno 的 `__session` 登录 Cookie 作为备用密钥素材 |
| `studio-api.prod.suno.com` | 获取歌曲元数据和播放密钥（匿名访客流程即可，不依赖登录） |
| HTTPS 的 Suno 子域名和 CloudFront 子域名 | 获取播放源音频数据 |

Cookie 和令牌只在运行时参与向 Suno 的请求及本地处理，不写入扩展存储，不发送给项目作者。扩展没有自建服务器、统计服务或远程脚本；音频在浏览器本地处理。打开 Suno 页面后，扩展会向 Suno 请求当前扫描歌曲的元数据，封面也由对应图片地址加载。

后台消息仅接受本扩展在 `https://suno.com/` 下的内容脚本；音频请求只允许 HTTPS 的 Suno 或 CloudFront 子域名，并拒绝重定向。

## 工作方式

- 内容脚本扫描页面中的 `/song/<uuid>` 链接，去重并补齐歌曲信息。
- 媒体源优先选择渐进式 M4A/WebM；找不到时按 `media_urls` 顺序逐个尝试，兼容 `streaming` 和未来的媒体类型，并按解密后的容器文件头决定扩展名。
- 按官方播放器对应的接口流程获取播放密钥，匿名 rights 和 `glt` 优先，失败后再尝试登录 JWT，在浏览器内使用 Web Crypto API 处理音频数据。
- 后台 service worker 只接受 HTTPS 的 Suno 或 CloudFront 音频域名并拒绝重定向，内容脚本校验 MP4 `ftyp` 或 WebM EBML 文件头后保存为 `.m4a` 或 `.webm`。

支持 Opus-in-MP4 和 Opus-in-WebM。`ftyp` 仅是基础容器识别，不能单独证明音频完整、可播放或编码类型；播放器是否兼容还取决于其对相应 Opus 容器的支持情况。

## 已知限制与排查

- 私密、已删除、未生成完成或当前账户无权访问的歌曲可能无法下载；公开可播放不等于获得作品使用权。
- 接口和加密处理来自对网页播放流程的分析，属于非官方实现；Suno 更新后可能失效。
- 页面没有加载的歌曲不会列出；不能扫描整个账户或所有播放列表。
- 下载为 `.m4a` 或 `.webm`，没有 MP3、WAV、无损音频或分轨导出功能。
- 大文件在内存中整体处理，可能受浏览器内存及扩展消息大小限制。
- 若没有按钮，确认扩展已启用并刷新 Suno 页面；若下载失败，检查登录、网络和作品权限。
- 更新源码后，到 `chrome://extensions` 点击本扩展的重新加载按钮，再刷新 Suno 页面。

## 文件与检查

```text
manifest.json  扩展清单
background.js  登录 Cookie 读取与 CDN 音频请求
content.js     歌曲扫描、面板及下载流程
test.js        无外部依赖的离线回归检查
```

开发者可用 Node.js 运行离线检查：

```sh
node test.js
```

离线检查覆盖 M4A/WebM 下载、加密及未加密音频、登录及访客密钥、元数据缓存、后台消息来源和 CDN 地址限制，不替代 Suno 在线下载测试。

## 更新记录

### v1.3.0

- 媒体源改为候选列表逐个尝试，支持非 progressive 条目和未知 `content_type`。
- 按解密后的文件头识别 M4A/WebM，避免媒体元数据变化导致扩展名或解密路径错误。
- 修复缺少密钥时误保存加密字节的问题，并统一元数据、音频、rights、解密校验错误提示。
- CDN 白名单支持 Suno 和 CloudFront 的 HTTPS 子域名，仍拒绝第三方域名、用户信息和重定向。
- 离线测试增加回退媒体、未知类型、错误分类和未来 CDN 子域名覆盖。

### v1.1.2

- 跟随新版网页使用同源 `/a/api` 接口。
- 选择完整渐进音频源，支持 M4A/WebM，避免误取流式地址。
- 下载前等待元数据，元数据请求失败允许重试，未加密音频直接保存。
- 增加真实下载函数的离线加解密回归检查。

验证范围包括公开 V6 歌曲的实际元数据、密钥和 CDN 响应，以及浏览器中的歌曲识别、密钥获取和文件保存。浏览器测试通过消息桥接回放此前下载的 CDN 数据，保存的 189.2 秒 Opus 文件通过完整解码。安装扩展后的端到端测试和登录账户场景仍待验证，WebM 已通过离线合成数据检查。

### v1.1.1

- 修复元数据已缓存时再次显示歌曲可能出现的 `.then is not a function` 错误。
- 限制后台消息来源和音频下载域名，拒绝 CDN 重定向。
- 补充中文安装说明、权限说明和离线回归检查。

### v1.1.0

- 歌曲列表面板、封面与元数据、当前歌曲置顶、逐首保存播放源音频。

## 许可与声明

代码使用 [MIT License](LICENSE)。此许可仅适用于本项目代码，不授予 Suno 歌曲、封面、商标或其他第三方内容的使用权。

本项目与 Suno 官方无关联，仅用于学习、技术研究及本人或已获授权作品的个人备份。请遵守适用的平台条款及相关规定，不得用于侵犯他人版权或绕过无权访问内容的权限限制。使用本工具不会自动获得作品的商用、改编或再分发授权。
