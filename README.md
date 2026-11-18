# Wanhang95 Plugins — DSH Plugin Index

GitHub: https://github.com/Wanhang95/dsh-plugin-index
镜像: https://gitee.com/hang2345/dsh-plugin-index

一个插件索引仓库：把万航（Wanhang95）开源的 DeepSeek Harness 插件汇总在 `plugin-index.json` 里，供 dsh 插件市场 / 目录站直接读取。

A plugin index repo: collects the open-source DeepSeek Harness plugins by Wanhang95 in `plugin-index.json`, ready to be consumed by a dsh plugin marketplace or directory site.

## 这是什么 / What it is

- `plugin-index.json`：索引数据。`format` 固定为 `1`，顶层字段为 `title` / `description` / `metadata` / `plugins`。
- `plugin-index.json`: the index data. `format` is always `1`; top-level keys are `title` / `description` / `metadata` / `plugins`.

每个插件包含本地化标题与描述（`en` / `zh`）、作者、主页、仓库、分类与关键词，以及按版本排列的 `versions[]`（`version`、`publishTimestamp`（Unix 秒）、`source`、`engines`）。

Each entry carries localized title/description (`en` / `zh`), author, homepage, repository, category and keywords, plus a `versions[]` array (`version`, `publishTimestamp` in Unix seconds, `source`, `engines`).

## 怎么用 / How to use

1. 直接读取文件 / Read the file directly:

   ```powershell
   $index = Get-Content .\plugin-index.json -Raw -Encoding UTF8 | ConvertFrom-Json
   $index.plugins | ForEach-Object { $_.name }
   ```

2. 目录站按 `metadata.categories` 分组，按 `metadata.labels` 打标签，按 `versions[-1].version` 取最新版本，用 `source.type = "npm"` 拼安装命令（如 `npm install dsh-vba-studio`）。

   Group by `metadata.categories`, tag by `metadata.labels`, take the newest entry from `versions[]`, and build install commands from `source.type = "npm"` (e.g. `npm install dsh-vba-studio`).

3. 只收录已在 npm 发布、且有公开仓库的插件；未发布的不进 `plugins`（见下方"即将发布"）。

   Only plugins that are actually published on npm and have a public repo are listed. Unreleased ones stay out of `plugins` (see "Coming soon").

## 插件列表 / Plugin list

| 插件 Plugin | 分类 Category | 版本 Version | 仓库 Repository |
| --- | --- | --- | --- |
| `dsh-vba-studio` — VBA 工作室 / VBA Studio | `office` | 0.1.0 | https://gitee.com/hang2345/dsh-vba-studio |
| `dsh-sidebar-pet` — 侧边栏桌宠 / Sidebar Pet: Big Fish | `mascot` | 0.6.3 | https://gitee.com/hang2345/dsh-sidebar-pet |

### 即将发布 / Coming soon

以下插件尚未发布（无仓库、未上 npm），因此**不写入 `plugins`、不写版本号、不给 npm 源**：

Not yet released (no repository, not on npm), so they are **not** in `plugins`, and carry no version or npm source:

- `dsh-browser-control` — Edge / 360 / QQ 三合一，共享 CDP 内核（分类 `browser`）
- `desktop-rpa` — Windows UIA 桌面自动化（分类 `desktop`）

> `metadata.categories` 里的 `browser` / `desktop` 与 `metadata.labels` 里的 `coming-soon` 是为它们预留的。发布后再补进 `plugins`。
> The `browser` / `desktop` categories and the `coming-soon` label are reserved for them; they will be added to `plugins` once released.

## 数据约定 / Data conventions

- `publishTimestamp` 为 Unix 秒。`dsh-sidebar-pet@0.6.3` 为真实发布时间戳；`dsh-vba-studio@0.1.0` 的值为**估计值**（vba-studio 发布当日，误差在数小时内）。
- `publishTimestamp` is Unix seconds. The value for `dsh-sidebar-pet@0.6.3` is the real publish time; the value for `dsh-vba-studio@0.1.0` is an **estimate** (same release day, accurate to within a few hours).
- `engines` 只填插件自己声明过的内容；`dsh-vba-studio` 的 `package.json` 未声明 `dsh` 版本约束，因此留空 `{}`，不做推测。
- `engines` only mirrors what the plugin itself declares. `dsh-vba-studio` declares no `dsh` constraint in its `package.json`, so it stays `{}` rather than guessing.
- 文件为 UTF-8、无 BOM、无尾逗号、无注释，可被 `ConvertFrom-Json` 严格解析。
- The file is UTF-8 without BOM, with no trailing commas and no comments, and parses strictly with `ConvertFrom-Json`.

## 提交 PR / Contributing

新增或更新插件请提 PR：

To add or update a plugin, open a PR:

1. 在 `plugins` 末尾追加一个对象，字段照现有条目填写（`name` 必须是 npm 包名）。
2. 只写**已发布**的版本，`versions` 按新到旧排序；`source` 目前只支持 `{ "type": "npm" }`。
3. 新分类 / 新标签要先加进 `metadata.categories` / `metadata.labels`。
4. 本地自检：`Get-Content .\plugin-index.json -Raw -Encoding UTF8 | ConvertFrom-Json` 无报错。
5. 一个 PR 只加一个插件，标题写 `add: <plugin-name>@<version>`。

1. Append one object to `plugins`, following the existing shape (`name` must be the npm package name).
2. List **published** versions only, newest first; `source` currently supports only `{ "type": "npm" }`.
3. Add any new category/label to `metadata.categories` / `metadata.labels` first.
4. Self-check locally: `Get-Content .\plugin-index.json -Raw -Encoding UTF8 | ConvertFrom-Json` must not throw.
5. One plugin per PR, titled `add: <plugin-name>@<version>`.

## 许可 / License

索引数据以 MIT 发布；各插件遵循各自仓库的许可（均为 MIT）。
Index data is MIT-licensed; each plugin follows its own repo license (all MIT).
