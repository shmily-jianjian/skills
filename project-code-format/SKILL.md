---
name: project-code-format
description: Formats code using the project's own tools (package.json scripts like format/lint) after code changes. Falls back to editor formatting or common formatters if none exist. Use when AI has finished editing code, when user asks to format or lint, or when ensuring style consistency.
---

# 项目代码格式化工具

在完成代码修改后，按本规则执行格式化和注释规范。

## 1. 格式化执行顺序

按以下优先级执行（可组合：如先 format 再 lint）：

### 1.1 优先使用项目自带脚本

1. 查看项目根目录 `package.json` 的 `scripts` 字段。
2. 按以下优先级识别并执行：
   - **format**：若有 `format`，执行 `npm run format`（或 `pnpm run format` / `yarn format`，与项目包管理器一致）。若项目用 `format:check` 且无写回命令，可只运行检查，不强制覆盖。
   - **lint** / **lint:fix**：若没有 format 但有 `lint` 且支持自动修复（如 ESLint `--fix`），执行 `npm run lint` 或等价的 `lint:fix`。
   - **format + lint 可组合**：若同时存在 `format` 与 `lint`/`lint:fix`，先执行 format 再执行 lint（多数项目已用 eslint-config-prettier 避免冲突）。
   - **prettier** / **eslint**：若 scripts 里显式有 `prettier --write` 或 `eslint --fix`，执行对应命令。
3. 执行时优先只格式化**本次改动涉及的文件**（传入具体文件路径），以节省时间；若项目脚本只支持全量（如 `**/*.ts`），再执行全量；全量时避免格式化 `node_modules`、`dist`、`.git` 等目录（一般工具默认已排除）。**生成/构建产物**（如 `dist/`、`*.min.js`、codegen 输出）不参与格式化，若本次只改了这类文件则可不执行或说明后跳过。
4. 命令在**包含改动文件的 package 所在目录**执行：单包项目在仓库根；monorepo 则在对应 app/package 的目录下执行（即该目录的 `package.json` 中定义了 format/lint 的目录）。**包管理器**：根据仓库根目录的 lock 文件判断——存在 `pnpm-lock.yaml` 用 `pnpm run`，`yarn.lock` 用 `yarn`，否则用 `npm run`。

### 1.2 无项目脚本时

- 使用**编辑器自带格式化**：提示用户使用 IDE 的“格式化文档”功能（如 VS Code / Cursor 的 Format Document），并说明已完成的修改建议用户本地格式化。
- 若仍无法格式化（如无 IDE、用户明确要求由 AI 处理）：使用**通用方案**——对常见语言使用通用约定（如 Prettier 默认风格、ESLint 推荐）在生成代码时直接按统一风格书写，并在回复中说明“已按通用风格书写，建议项目接入 Prettier/ESLint 后使用项目脚本格式化”。
- **非 JS/TS 项目**：若项目无 package.json 但存在其他生态配置，可建议或执行对应命令，例如：Python 项目有 `pyproject.toml` 或 `setup.cfg` 时用 `black`/`ruff format`；Go 项目用 `gofmt -w`；Rust 项目用 `cargo fmt`。仍以“项目已有脚本或配置”优先。

## 2. 注释规范

- **能省则省**：自解释的代码不写注释；仅对“为什么这样做”或“非显然逻辑”加简短注释。
- **工具函数必须写 JSDoc**：工具函数、公共 API、复杂函数需有 JSDoc 风格说明，包含：
  - `@description` 或首行一句话描述
  - `@param` 各参数类型与含义
  - `@returns` 返回值含义
  - 若涉及泛型或复杂类型，可简要注明
- 注释语言与项目一致（项目多为中文则用中文，否则英文）。

示例（工具函数）：

```ts
/**
 * 将列表按 key 分组为 Map。
 * @param list - 待分组列表
 * @param key - 分组键的取值函数
 * @returns 以 key 结果为键的 Map
 */
export function groupBy<T, K>(list: T[], key: (x: T) => K): Map<K, T[]> {
  // ...
}
```

## 3. 补充约定

- **改完再格式化**：在“所有相关代码修改完成”之后再执行 format/lint，避免中间状态多次格式化。
- **不引入额外依赖**：仅使用项目已有脚本或编辑器能力，不主动添加新的格式化依赖（除非用户明确要求）。
- **报错要处理**：若执行 `format` 或 `lint` 报错，在回复中说明错误原因并给出修复建议或直接修复；不要忽略错误。
- **与“保存时格式化”的关系**：若用户已开启编辑器的“保存时格式化”，可在回复中说明“保存后会自动格式化当前文件”；执行项目脚本仍适用于未保存的修改、或一次格式化多个已改文件。”
- **回复从简**：执行完 format/lint 后一句话带过即可（如“已执行 `npm run format`”），无需大段重复说明；有报错再展开。
- **不修改项目格式化配置**：不主动改 `.prettierrc`、`.eslintrc.*`、`prettier`/`eslintConfig` 等；沿用项目现有配置。

## 4. 何时触发本 skill

- AI 刚完成对项目代码的编辑（单文件或多文件）。
- 用户明确要求“格式化”“跑一下 lint”“按项目规范整理代码”等。
- 用户要求“按项目规范”且项目存在 format/lint 脚本时。

**何时可不执行或仅提示**：用户只问了“解释/阅读代码”未改代码；或本次只改了注释、文档、配置（如只改 README 或 .json）且未改源码时，可不执行 format，仅在用户明确要求时再执行。

## 5. 典型场景示例

- 用户：“帮我格式化一下” / “跑一下 format” → 识别项目脚本（如 `npm run format`），对本次改动文件或全量执行，并简要说明结果。
- 用户：“按项目规范整理下代码” → 先按规范完成逻辑修改，再执行 format（及若有 lint:fix 则执行），最后回复“已按项目规范整理并执行 format”。
- AI 刚改完多个文件 → 在回复末尾提示“已执行 `npm run format`”或“建议保存后使用编辑器格式化文档”；若有报错则一并说明并修复。
