# dsh-session-titler 0.2.4 发版 / 验收清单

> 主题：**兼容 DSH 0.3.0-rc.1** —— `engines.dsh` / `dsh.compatibility.dsh` 上界由 `<0.3.0-0` 放宽到 `<0.4.0-0`，无功能代码变更。
> 依据见 `docs/01` 附录 **A10**。
>
> 发版日期：2026-12-13 ｜ 基线：`efae671`（0.2.4 发版提交为其直接后继）

## 1. 代码 / 声明改动

- [x] `package.json`：`version` `0.2.3` → `0.2.4`。
- [x] `package.json`：`engines.dsh` 与 `dsh.compatibility.dsh` 改为 `>=0.2.0-rc.1 <0.4.0-0`（下界不变）。
- [x] `package.json`：`dsh.compatibility.dshReleases` 新增 `0.3.0-rc.1: compatible`（子龙实机验收通过后标 `compatible`）。
- [x] 功能代码：`index.js` / `client.js` / `title.js` / `fence.js` **零改动**。
- [x] `README.md`：兼容表 `0.3.0-rc.1` 改「已验证可用」、补「0.2.4 改了什么」、文档索引挂本清单。
- [x] 文档：`docs/01` 附录 A10、本清单；`docs/02` 发版记录等 publish 后补。

## 2. 本地自检

- [x] `node --check index.js` / `client.js` / `title.js` / `fence.js` 通过。
- [x] `npm test` = `node --test` **31 条全绿**（行为未变，无新增 / 删除用例）。
- [x] `npm --cache /tmp/dsh-npm-cache pack --dry-run`：**13 个文件**、`version: 0.2.4`（`package size 61.9 kB`，白名单与 0.2.3 相同）。
- [ ] 覆盖到 desktop / main / web 三个 profile 的 `node_modules/dsh-session-titler/`（发版后执行）。

## 3. 实机验收

### 3.1 桌面版 DSH `0.3.0-rc.1`

- [x] 点「生成标题」能正常生成提案（2026-12-13 子龙验收）。
- [x] 「确认修改」后标题真的改变，应用正常（2026-12-13 子龙验收）。
- [ ] 菜单行位置、取消 / Esc 不写、窄窗口等交互项未逐项记录（见 §5）。

## 4. 发布（**验收通过后**才执行；由子龙执行）

- [ ] `npm --cache /tmp/dsh-npm-cache publish` → `+ dsh-session-titler@0.2.4`；版本端点转 200 后核对 `dist-tags.latest = 0.2.4` 与 shasum。
- [ ] `git tag -a v0.2.4` + `gh release create`（tgz 资产，sha256 / sha512 核对）。
- [ ] `git push origin main v0.2.4`。
- [ ] `docs/02-open-source-and-marketplace.md` 补 0.2.4 发版记录（shasum、发布时间、成品审计）。

## 5. 未覆盖 / 已知残留

- Client 半仍无自动化回归（延续 `docs/01` A7 起的缺口）；本版无代码改动，风险低。
- 0.3.0-rc.1 上只验收了标题生成与写入主链路，菜单位置 / 窄窗口等未逐项记录。
- 仍未迁移到 `ctx.contextMenus`（本插件继续只注册 legacy Slot），留作后续独立改动。
- `0.2.1-alpha.3/4/5`、`0.2.1-rc.1/3/4/5`、`0.2.2-alpha.2/3` 等历史版本在 `dshReleases` 里仍为 `unknown`。
