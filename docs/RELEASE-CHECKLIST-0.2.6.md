# dsh-session-titler 0.2.6 发版 / 验收清单

> 主题：**记录 DSH `0.4.0-rc.1` 兼容验收** —— `dsh.compatibility.dshReleases` 新增 `0.4.0-rc.1: compatible`，无代码变化。
> 依据见 `docs/01` 附录 **A12**。
>
> 发版日期：2026-12-28 ｜ 基线：`3970539`（0.2.5 发版提交，0.2.6 发版提交为其直接后继）

## 1. 代码 / 声明改动

- [x] `package.json`：`version` `0.2.5` → `0.2.6`。
- [x] `package.json`：`dsh.compatibility.dshReleases` 新增 `0.4.0-rc.1: compatible`。
- [x] `package.json`：`engines.dsh` 与 `dsh.compatibility.dsh` 保持 `>=0.2.0-rc.1 <1.0.0-0` 不变；`0.3.0-rc.1: compatible` 及其它历史条目不动。
- [x] 功能代码：`index.js` / `client.js` / `title.js` / `fence.js` **零改动**。
- [x] `README.md`：兼容表新增 `0.4.0-rc.1`「已验证可用」行、补「0.2.6 改了什么」、文档索引挂本清单。
- [x] 文档：`docs/01` 附录 A12、本清单；`docs/02` 发版记录等 publish 后补。

## 2. 本地自检

- [x] `node --check index.js` / `client.js` / `title.js` / `fence.js` 通过。
- [x] `npm test` = `node --test` **31 条全绿**（行为未变，无新增 / 删除用例）。
- [x] `package.json` 为合法 JSON，`version: 0.2.6`，`dshReleases` 含 `0.4.0-rc.1: compatible`。
- [x] `npm pack --dry-run`：**13 个文件**、`version: 0.2.6`（`package size 64.3 kB`，文件白名单与 0.2.5 相同）。
- [ ] 覆盖到 desktop / main / web 三个 profile 的 `node_modules/dsh-session-titler/`（发版后执行）。

## 3. 实机验收

- [x] 桌面版 DSH `0.4.0-rc.1`：顶栏「生成标题」正常（2026-12-28 子龙验收）。
- [x] 桌面版 DSH `0.4.0-rc.1`：会话行菜单「生成标题」正常（2026-12-28 子龙验收）。
- [x] 桌面版 DSH `0.4.0-rc.1`：弹窗内取消不写入标题（2026-12-28 子龙验收）。

## 4. 发布（**验收通过后**才执行；由子龙执行）

- [ ] `npm --cache /tmp/dsh-npm-cache publish` → `+ dsh-session-titler@0.2.6`；版本端点转 200 后核对 `dist-tags.latest = 0.2.6` 与 shasum。
- [ ] `git tag -a v0.2.6` + `gh release create`（tgz 资产，sha256 / sha512 核对）。
- [ ] `git push origin main v0.2.6`。
- [ ] `docs/02-open-source-and-marketplace.md` 补 0.2.6 发版记录（shasum、发布时间、成品审计）。

## 5. 未覆盖 / 已知残留

- 0.4.0-rc.1 上只验收了顶栏生成标题、会话行菜单生成标题、取消不写入三项主链路；菜单位置 / 窄窗口等交互项未逐项记录。
- `0.4.x` 后续预发布与 `0.5+` 仍未逐版实测，`dshReleases` 维持 `unknown` 或按实测补记。
- Client 半仍无自动化回归（延续 `docs/01` A7 起的缺口）；本版无代码改动，风险低。
- 仍未迁移到 `ctx.contextMenus`（本插件继续只注册 legacy Slot），留作后续独立改动。
