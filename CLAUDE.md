# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 仓库定位

pnpm monorepo，包含一个库与其演示应用：

- 仓库根目录 = `react-activity-keep-alive` 库：基于 **React 19.2 `<Activity>`** 的 KeepAlive 组件，对齐 Vue KeepAlive 的 `include/exclude/max` + LRU 语义。
- `playground/` = 演示应用（Vite + React Router + UnoCSS），通过 `link:..` 引用库。

包管理器锁定 `pnpm@10.18.3`、Node `>=20`。`pnpm-workspace.yaml` 里有两处关键 override：`vite` 实际指向 `rolldown-vite`，`@types/react(Dom)` 锁 `^19.2.2`。

## 常用命令

库（根目录）：

```bash
pnpm build          # tsdown 构建库 -> dist/（ESM、unbundle、含 .d.mts）
pnpm lint           # eslint .（根目录，含 src）
pnpm prepare        # 启用 husky 钩子（clone 后执行一次）
pnpm -r build       # 递归构建所有 workspace 包（pre-push 钩子使用）
```

Playground：

```bash
pnpm -C playground dev       # 启动演示
pnpm -C playground build     # 构建演示
pnpm -C playground preview    # 本地预览构建产物
pnpm -C playground lint       # = pnpm -w eslint playground
```

> 本仓库**没有测试框架**，`package.json` 无 `test` 脚本，请勿编造测试命令。

## 架构（big picture）

库源码仅 4 个文件，理解它们之间的协作即可上手：

```
src/index.ts        导出面：KeepAlive 组件 + hooks + 类型
src/KeepAlive.tsx   核心缓存容器（基于 <Activity>）
src/context.tsx     两个 Context + 全局 registry + AliveController（命令式 API 的实现）
src/hooks.ts        useActivated/useDeactivated/useAliveLifecycle/useAliveController
```

### KeepAlive 的缓存模型

`KeepAlive` 内部用 4 个 ref 共同维护缓存池（不要拆成 state——渲染阶段就要读它们）：

- `cacheRef: Map<key, ReactNode>` — 缓存池本体
- `orderRef: string[]` — LRU 队列（最旧在前，最新在后）
- `scopesRef: Map<key, string[]>` — 每个缓存项的作用域链（用于 `dropScope/refreshScope` 匹配嵌套 KeepAlive）
- `versionsRef: Map<key, number>` — 刷新版本号；写入 `Activity` 的 `key` 后缀（`${key}:${version}`），bump 即可强制 React 卸载重挂，实现 `refresh`

渲染策略的核心决策（源码注释明确强调）：**始终渲染缓存池里“同一份 element”**，不论激活与否。绝不在 `<Activity>` 子树下用“新的 children”替换旧节点——那会让 React 判定需要 unmount/mount，从而丢失状态。`renderList` 的 `useMemo` 里有 prefill 逻辑，首次进入即在渲染前把当前活跃项写入缓存，避免“先渲染临时 children 再替换”引发卸载/重装。

`allowCache` 遵循 Vue 语义：`exclude` 命中则不缓存（优先级最高）；设了 `include` 则仅命中者缓存；两者都无则全部缓存。非缓存项仍作为唯一临时子节点渲染（不进池）。LRU 淘汰在 `useLayoutEffect` 中执行，队首出队但**绝不出队当前活跃项**。

### Activity 与生命周期

`<Activity active={isActive}>`（React 19.2）在 `active={false}` 时保持子树挂载但隐藏，从而保留 state。KeepAlive 用 `display: none` 的包裹层配合 `Activity` 控制显隐。

激活/失活信号通过 `AliveItemContext`（`active: boolean`）向下传，`hooks.ts` 里的 `useActivated/useDeactivated` 用 ref 记录上一次状态、在 `useEffect` 中检测“由失活→激活”或“由激活→失活”边沿来触发回调。`useAliveLifecycle` 是这两者的组合糖。

### 命令式控制：registry 与 scope

`context.tsx` 维护一个模块级全局 `registry: Set<KeepAliveInstance>`。每个 `KeepAlive` 在 `useLayoutEffect` 中通过 `useRegisterInstance` 注册自己（卸载时注销）。`useAliveController` 返回的 `drop/refresh/clear/...` 实际上遍历 registry 操作**所有** KeepAlive 实例——所以命令式 API 是跨实例的。

`dropScope/refreshScope` 的“作用域”由 `AliveScopeContext` 维护：每个 KeepAlive 把 `parentScope + 当前 key` 写入 context，形成一条路径；scope 操作时遍历 `scopesRef`，路径上任一段命中目标即整节点删除/刷新。这让嵌套 KeepAlive（见 `playground/src/pages/components.tsx`）能被父级批量操作。

### debug 日志

`debug` prop 仅在显式开启 **且** `import.meta.env.DEV` 时输出诊断日志。源码中 `__DEV__` 表达式需逐字保留（含 SSR 守卫与 `as any` 转型）——库没有 `vite-env.d.ts`，靠 tsdown 构建，不能引入类型声明。

## 代码风格

ESLint 使用 `@antfu/eslint-config`（`type: "lib"`，启用 react/unocss/formatters，关闭 vue）。要点：

- 双引号、分号、2 空格缩进；箭头函数参数恒带括号；花括号 `1tbs`（允许单行）；类型定义用 `type` 而非 `interface`
- `react-hooks/exhaustive-deps` **已关闭**，`react-hooks/refs` **已关闭**（库实现会在渲染阶段读 `ref.current` 构造缓存列表，属可控设计，避免误报）
- 代码注释用中文（与现有源码一致）

TypeScript（`tsconfig.app.json`）：strict、`verbatimModuleSyntax`、`erasableSyntaxOnly`、`declaration`+`declarationMap`。导入 type 必须用 `import type`。

## Git 工作流

husky 钩子（`.husky/`）：

- `pre-commit` → `lint-staged` 对暂存的 `*.{ts,tsx,js,jsx}` 执行 `eslint --fix`
- `pre-push` → `pnpm -r build`（递归构建所有 workspace 包，提前暴露类型/构建错误）
- `commit-msg` → `commitlint`（conventional commits，见 `commitlint.config.cjs`）

提交信息用 conventional 格式（`feat`/`fix`/`refactor`/`build`/...），可中文描述。

## Playground 注意事项

- 路由用 `createBrowserRouter`，**basename 固定 `/react-keep-alive`**（`App.tsx`）；`vite.config.ts` 的 `base` 在 production 同样为 `/react-keep-alive/`。二者必须一致，改动时同步。
- `main.tsx`：开发环境**不**包 `StrictMode`，生产环境包——这是为避免 dev 下双重挂载干扰 KeepAlive 调试的刻意取舍。
- 顶部控制条可切换缓存模式（仅 `/demo` / 全部 / 禁用）与 LRU 容量；URL query 还支持 `?action=drop&target=...&regex=1` 触发命令式操作（见 `App.tsx` 的 `useEffect`）。

## CI 与发布（`.github/workflows/`）

- `ci.yml`：所有分支 push/PR 跑 `lint` + 库 `build`；playground `build` 为 `continue-on-error`（非阻塞）
- `npm-publish.yml`：推送 `v*` tag 触发，`npm publish`（需 `NPM_ACCESS_TOKEN` secret）
- `pages.yml`：push 到 `main` 构建库 + playground，部署到 GitHub Pages（base `/react-keep-alive/`）
