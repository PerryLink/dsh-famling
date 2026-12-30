> **内容与美术许可警示** — 插件代码为 **Apache-2.0**；角色内容包仍为 **PolyForm Noncommercial 1.0.0**（[LICENSE-CONTENT](LICENSE-CONTENT)），美术素材为 **CC BY-NC-SA 4.0**（[LICENSE-ART](LICENSE-ART)）。含内容包/美术素材的分发包，在未另行取得许可前不得纳入商业或企业级元套件（perrylink-dsh-suite、dsh-next-suite、dsh-os-suite、dsh-enterprise-reference）。

# dsh-famling — DSH 侧栏的像素桌宠

<p align="center">
  <a href="https://www.npmjs.com/package/dsh-famling"><img alt="npm" src="https://img.shields.io/npm/v/dsh-famling?label=npm" /></a>
  <a href="https://github.com/PerryLink/dsh-famling/actions/workflows/plugin-gates.yml"><img alt="gates" src="https://github.com/PerryLink/dsh-famling/actions/workflows/plugin-gates.yml/badge.svg" /></a>
  <a href="LICENSE"><img alt="license" src="https://img.shields.io/badge/license-Apache_2.0-blue" /></a>
  <a href="docs/DSH-COMPATIBILITY.md"><img alt="DSH" src="https://img.shields.io/badge/DSH-%E2%89%A50.2.1--rc.5%20%3C0.4.0-2f6f6a" /></a>
</p>

> **研究原型。** 汀岚 / 布偶猫 / 金毛三套 96×96 像素动画，默认零常驻按钮，右键或 Shift+F10 打开菜单。
> 非官方项目，不关联 DeepSeek；内容/角色与 AI 资产标注见 [`DECLARATIONS`](https://github.com/PerryLink/famling/blob/main/DECLARATIONS.md) 与 [AI-PROVENANCE](https://github.com/PerryLink/famling/blob/main/AI-PROVENANCE.md)。

最近一次核验：DeepSeek Harness `dsh-v0.4.0-rc.1`（2026-12-24）。

<!-- automd:npm-downloads -->
> npm 累计下载量：**4,481**（2026-11-14 至 2026-12-21，[官方 API 核验](https://api.npmjs.org/downloads/point/2026-11-14:2026-12-21/dsh-famling)；npm 官方口径，含 CI/镜像/爬虫）
<!-- /automd:npm-downloads -->


### 装完后第一句试试

> 右键侧栏桌宠、点击「⋯」或按 Shift+F10 打开菜单，体验「聊两句 / 一起工作专注模式 / 内容与角色 / 设置」。

## 安装

```sh
dsh plugin --profile web add dsh-famling
```

在 DSH 侧栏账号区下方显示 72px 桌宠。声明的兼容范围（`package.json#engines.dsh`）为 `>=0.4.0-rc.1 <0.5.0-0`（已适配 `0.4.1-alpha.1` PTC 默认模式，Node `^24.22.3 || >=26.13.1`）；已核验的逐版本兼容矩阵见 [docs/DSH-COMPATIBILITY.md](docs/DSH-COMPATIBILITY.md)。

## 使用

- 右键角色、点击「⋯」或按 **Shift+F10** 打开菜单：聊两句 / 互动 / 内容与角色 / 设置 / 更多 / 退出（隐藏，刷新恢复）。
- 设置：低打扰安静时段、减少动态、暂时隐藏、四层缩放、TTS/ASR、数据导出与删除、TTS/ASR 同意。
- 「一起工作」25/50 分钟专注模式：只暂停自动气泡/自动微动作，不拦显式互动；结束一句本地气泡，无系统通知、无历史、无连续天数。

## 当前实现（0.14.7）

- **DSH 兼容自检**：`npm run verify:dsh` 离线校验清单/patch/客户端产物/兼容矩阵/资源/路径卫生（28 项）；`engines.dsh` 是安装闸门，`dsh.compatibility.dshReleases` 是第三方 Store 展示字段。
- **分层门禁**：`npm run check:fast`（静态 + 全量单测）与 `npm run check:release`（fast + 动画/打包/清单/发布不变量）；`prepublishOnly` 跑发布不变量。
- **宿主工作状态**：只读 DSH 粗状态（运行/空闲 + 分类错误码），派生 `idle / working / success / error` 并按时长过期；自适应轮询（工作/审批等待 3s、成功/错误 5s、空闲 30s、隐藏暂停）；不读消息、提示词、工具参数或文件内容。
- **气泡优先级**：`ambient < interaction < direct`，低优先级不挤掉高优先级；成功/错误各一句本地化短气泡，默认 60s 错误冷却，安静时段/页面不可见/减少动态时抑制。
- **低打扰与无障碍**：安静时段 22:00–08:00、减少动态、暂时隐藏、健康提醒 2h；无连续天数、无惩罚、无系统通知刷屏。
- **内容与角色**：角色包安装/更新/卸载/回滚/热切换；内容包 v2/v3（许可、AI provenance、compatibility、研究用途声明）+ 离线市场 UI（生产服务器未接）。
- **语音**：TTS/ASR 走 DSH Host 或本地能力；公开包不预生成音频；首次运行展示 AI/语音/发送目的地/危机资源声明并记录同意，可撤回。
- **版本真值**：`package.json` 单一来源，`node test/version-truth.test.js --write` 同步 client 常量/README/LEGAL-NOTICE/locale。

## 数据与隐私

- 插件不保存聊天记录；聊天文本经 DSH Host 发送给你配置的**模型供应商**，不经过本插件自建服务器；危机关键词在本地短路为固定安全资源，文本不会离开本机。
- 只读取宿主粗状态（运行/空闲 + 分类错误码）与审批请求的**存在/计数**（不读工具名、理由、调用 id、会话或参数，也不参与审批）用于安静/姿态切换；不读取消息、提示词、工具参数、文件内容或窗口标题。
- 本机设置/同意/存档只存本机（`dsh-famling/*` 偏好键）；支持在设置内**清除**本机设置与同意、删除本机数据。
- 无遥测上传、无市场网络请求（市场默认 unconfigured）、无外部 CDN。

## 安全与合规

- 危机资源：**12356**（心理援助）/ **110**（报警）/ **120**（急救）；不提供情感陪伴、虚拟伴侣、专业建议或冒充真人/官方。
- 聊天为**工作助手**型 AI 回复；AI 生成/合成内容按 DSH 与仓内外声明标注；TTS/ASR 同意文本版本化，可单独撤回。
- 使用限制全文见 [docs/legal/USE-RESTRICTIONS-2026-11-19.md](https://github.com/PerryLink/famling/blob/main/docs/legal/USE-RESTRICTIONS-2026-11-19.md)；法律文本仍为 DRAFT，不构成合规结论。

## 许可

- 代码：**Apache-2.0**（[LICENSE](LICENSE)）。
- 角色内容包：**PolyForm Noncommercial 1.0.0**（[LICENSE-CONTENT](LICENSE-CONTENT)）。
- 美术/角色设定：**CC BY-NC-SA 4.0**（[LICENSE-ART](LICENSE-ART)）；角色名/Logo/商标不随 CC 许可授权。
- 再分发须保留 `LICENSE`、`LICENSE-CONTENT`、`LICENSE-ART` 与 `NOTICE`。

## 已知限制

- 研究原型：无签名/自动更新；DSH 侧栏形态运行在宿主内，独立桌面版见 [Famling 公开仓](https://github.com/PerryLink/famling)。
- 内容包市场只有离线 UI 与协议，无生产服务器/支付/审核。
- 已核验的 `dsh.compatibility.dshReleases` 矩阵当前记录 DSH 0.4.0-rc.1（`engines.dsh` 已收紧为 `>=0.4.0-rc.1 <0.5.0-0`；旧 0.2.3-alpha 行按「只保留最新三版」规则移出；rc.4 行基于该版本区间内 + 离线自检，真实宿主冒烟最近一次为 0.2.2-rc.4）；更高版本需重新跑 `verify:dsh --dsh-version` 并完成宿主冒烟后才会进入矩阵。
- **资产源边界。** 默认只校验仓内 vendored spec 与重建 fixture（`test/fixtures/anim-source/`，复现 0.14.3 `sourceSha256 24130b10…`）；私有 `desktop-games` 只在显式设置 `FAMLING_ANIM_DIR` 或 `FAMLING_REQUIRE_PRIVATE_ANIM=1` 时参与字节交叉校验，陈旧包会响亮报错而不是替换内嵌美术。当前私有源与 0.14.3 不匹配，因此默认不采用；详见 [docs/INDEPENDENT-REBUILD-2026-11-20.md](docs/INDEPENDENT-REBUILD-2026-11-20.md) 与 [test/fixtures/anim-source/README.md](test/fixtures/anim-source/README.md)。

## 开发与文档

```sh
npm test               # 381 tests, 0 fail
npm run check:fast     # 静态 + verify:dsh + 全量单测
npm run check:release  # fast + 动画校验 + 打包 + 清单 + 发布不变量
node scripts/verify-dsh.mjs --dsh-version 0.4.0-alpha.1
```

详见：[docs/DETAIL.md](docs/DETAIL.md)（设计细节）、[docs/DSH-COMPATIBILITY.md](docs/DSH-COMPATIBILITY.md)、[docs/PLUGIN-PAGE.md](docs/PLUGIN-PAGE.md)、[docs/RELEASE-HYGIENE.md](docs/RELEASE-HYGIENE.md)、[docs/INDEPENDENT-REBUILD-2026-11-20.md](docs/INDEPENDENT-REBUILD-2026-11-20.md)、[docs/PUBLIC-REPO-SYNC-2026-11-20.md](docs/PUBLIC-REPO-SYNC-2026-11-20.md)。

### 从 DSH Desktop 市场安装

所有 PerryLink 插件均可在 DSH Desktop 内置市场中浏览：**市场 → 来源 → 添加来源 → 粘贴** `https://perrylink-dsh-catalog.perrylink.workers.dev/catalog-source.json` **→ 选中**。安装仍需通过市场的 npm 身份校验与你的确认。
