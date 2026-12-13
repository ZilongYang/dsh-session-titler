# dsh-session-titler 0.2.5 发版 / 验收清单

> 主题：**DSH `0.x` 全程兼容** —— `engines.dsh` / `dsh.compatibility.dsh` 上界由 `<0.4.0-0` 放宽到 `<1.0.0-0`，下界保持 `>=0.2.0-rc.1`，无功能代码变更。
> 依据见 `docs/01` 附录 **A11**。
>
> 发版日期：2026-12-13 ｜ 基线：`eccb373`（0.2.4 发版提交，0.2.5 发版提交为其直接后继）

## 1. 代码 / 声明改动

- [x] `package.json`：`version` `0.2.4` → `0.2.5`。
- [x] `package.json`：`engines.dsh` 与 `dsh.compatibility.dsh` 改为 `>=0.2.0-rc.1 <1.0.0-0`（下界不变）。
- [x] `package.json`：`dsh.compatibility.dshReleases` 中 `0.3.0-rc.1: compatible` 保留（0.2.4 已实测标注），其它历史条目不动。
- [x] 功能代码：`index.js` / `client.js` / `title.js` / `fence.js` **零改动**。
- [x] 0.3.0 删除 / 改名 API 复查（`ctx.rewind`、rewind Remote、`sessionActivities`、`ctx.sessionProjections` 的 `checkpoint` / `restore` / `hydrate` / `cachedSnapshot`、`sessionProjectionCache.cachedPredecessorTitle`、`evaluateState`）：命中 **0 处**，无需迁移。
- [x] `README.md`：兼容表新增 `0.4.x – 0.9.x` 声明行、不支持边界改为 `>= 1.0.0-0`、补「0.2.5 改了什么」与范围语义、文档索引挂本清单。
- [x] 文档：`docs/01` 附录 A11、本清单；`docs/02` 发版记录等 publish 后补。

## 2. 本地自检

- [x] `node --check index.js` / `client.js` / `title.js` / `fence.js` 通过（`CHECK_OK`）。
- [x] `npm test` = `node --test` **31 条全绿**（行为未变，无新增 / 删除用例）。
- [x] semver 复核（`includePrerelease: true`，范围 `>=0.2.0-rc.1 <1.0.0-0`）：
  - [x] `0.2.1-rc.5` 在范围内。
  - [x] `0.3.0-rc.1` 在范围内。
  - [x] `0.9.0-rc.1` 在范围内。
  - [x] `0.9.9` 在范围内。
  - [x] `1.0.0-alpha.0` 被拒。
  - [x] `1.0.0` 被拒。
- [x] `npm --cache /tmp/dsh-npm-cache pack --dry-run`：**13 个文件**、`version: 0.2.5`（`package size 63.5 kB`，白名单与 0.2.4 相同）。
- [ ] 覆盖到 desktop / main / web 三个 profile 的 `node_modules/dsh-session-titler/`（发版后执行）。

## 3. 实机验收

- [ ] 桌面版 DSH `0.3.0-rc.1`：确认升级到 0.2.5 后「生成标题」与「确认修改」主链路仍正常（本版无代码改动，属回归确认）。
- [ ] 若子龙手头已有更高 `0.x` 版本（0.4+），装一次确认不再被判 incompatible（可选，非阻塞）。

## 4. 发布（**验收通过后**才执行；由子龙执行）

- [ ] `npm --cache /tmp/dsh-npm-cache publish` → `+ dsh-session-titler@0.2.5`；版本端点转 200 后核对 `dist-tags.latest = 0.2.5` 与 shasum。
- [ ] `git tag -a v0.2.5` + `gh release create`（tgz 资产，sha256 / sha512 核对）。
- [ ] `git push origin main v0.2.5`。
- [ ] `docs/02-open-source-and-marketplace.md` 补 0.2.5 发版记录（shasum、发布时间、成品审计）。

## 5. 未覆盖 / 已知残留

- `0.4.x – 0.9.x` 未逐版实机验收，属**声明可用**而非「已验证可用」；`dshReleases` 仍按实测情况逐条标注。
- `1.0.0` 的 API 变化未核对；升级到 1.0.0 线时必须重新评估上界，不能直接沿用 `<1.0.0-0`。
- Client 半仍无自动化回归（延续 `docs/01` A7 起的缺口）；本版无代码改动，风险低。
- 仍未迁移到 `ctx.contextMenus`（本插件继续只注册 legacy Slot），留作后续独立改动。
