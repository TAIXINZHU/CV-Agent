# AI 无限画布 Agent 项目计划书（Codex 执行版）

> 目标：复刻一个类似 Lovart / ChatCanvas 的 AI 无限画布创作系统。  
> 形式：Web 应用，支持无限画布、AI 生成节点、Prompt 对话、项目保存、素材管理、Demo 模式。  
> 开发方式：让 Codex / AI Agent 按本文档分阶段完成开发、调试、验收。  
> 注意：本项目用于内部学习和个人开发，不使用 Lovart 的品牌、Logo、文案、受保护素材；功能和交互逻辑对齐，视觉风格可参考但需重新设计。

---

## 0. 项目一句话定位

做一个「AI 创意无限画布 Agent」：用户在一个无限画布中输入需求，AI 自动拆解任务、生成图片/文案/视觉方案，并把生成结果以节点形式放到画布上；用户可以继续选中节点进行二次编辑、扩展、生成变体、保存项目。

核心链路：

```text
用户输入创意需求
→ AI Agent 拆解任务
→ 生成图片/文案/方案
→ 结果自动落到无限画布
→ 用户拖拽、缩放、整理、选择节点
→ 对指定节点继续编辑/生成变体
→ 保存项目，下次继续打开
```

---

## 1. 产品目标

### 1.1 核心目标

实现一个类似 Lovart ChatCanvas 的 AI 无限画布系统，必须包含：

1. 无限画布
2. 图片节点
3. 文本节点
4. Prompt 输入框
5. AI 生成任务
6. 生成结果自动上画布
7. 节点选中后二次编辑
8. 项目保存 / 加载
9. Demo 模式
10. 本地可运行，不依赖必须登录

### 1.2 第一版不要做太复杂

第一版重点是跑通链路，不要一开始做大而全。

第一版必须完成：

- 可以打开首页
- 可以进入无限画布
- 可以拖拽 / 缩放画布
- 可以添加文本节点
- 可以添加图片节点
- 可以输入 Prompt
- 可以模拟 AI 生成图片
- 可以把生成结果放到画布
- 可以保存项目到本地或数据库
- 可以重新加载项目
- 没有 API Key 时进入 Demo 模式

第一版暂时不做：

- 多人协作
- 复杂权限系统
- 复杂图层系统
- 视频生成
- Photoshop 级别精修
- 商业化支付
- 模板市场

---

## 2. 技术路线

### 2.1 推荐技术栈

```text
前端框架：Next.js + React + TypeScript
画布引擎：tldraw 优先，Excalidraw 备选
样式方案：Tailwind CSS
数据库：Supabase / PostgreSQL
文件存储：Supabase Storage，本地 Demo 模式使用 public/demo-assets
AI API：先写统一 Provider 接口，第一阶段用 Mock Provider
状态管理：Zustand 或 React Context
接口层：Next.js API Routes / Server Actions
部署方式：本地开发优先，后续可部署 Vercel
```

### 2.2 画布库选择

优先使用 tldraw。

原因：

- 本身就是 React 无限画布 SDK
- 支持自定义 shape
- 支持图片、文本、选择、移动、缩放
- 适合做产品化无限画布
- 后续方便扩展 AI 节点、自定义节点面板、上下文菜单

Excalidraw 作为备选。

Excalidraw 优点：

- 开源白板成熟
- 支持无限画布
- 支持图片、形状、文本、导出

缺点：

- 默认手绘风格强
- 产品化自定义成本可能高于 tldraw

### 2.3 Supabase 用途

Supabase 负责：

- 用户项目保存
- 节点数据保存
- 图片资源保存
- Prompt 记录保存
- 生成任务记录保存
- 后续登录鉴权

但必须提供 Demo 模式：

```text
如果没有 Supabase 配置：
使用 localStorage + 本地示例图

如果有 Supabase 配置：
使用 Supabase 保存项目和资源
```

---

## 3. 项目目录结构

Codex 必须按这个结构创建 / 整理项目：

```text
ai-infinite-canvas-agent/
├─ app/
│  ├─ page.tsx
│  ├─ layout.tsx
│  ├─ globals.css
│  ├─ canvas/
│  │  └─ page.tsx
│  └─ api/
│     ├─ generate/
│     │  └─ route.ts
│     ├─ projects/
│     │  └─ route.ts
│     └─ assets/
│        └─ route.ts
│
├─ components/
│  ├─ canvas/
│  │  ├─ CanvasEditor.tsx
│  │  ├─ CanvasToolbar.tsx
│  │  ├─ CanvasNodePanel.tsx
│  │  ├─ ImageNode.tsx
│  │  ├─ TextNode.tsx
│  │  └─ NodeContextMenu.tsx
│  │
│  ├─ prompt/
│  │  ├─ PromptBox.tsx
│  │  ├─ PromptHistory.tsx
│  │  └─ ModelSelector.tsx
│  │
│  ├─ layout/
│  │  ├─ AppShell.tsx
│  │  ├─ LeftSidebar.tsx
│  │  ├─ RightInspector.tsx
│  │  └─ TopBar.tsx
│  │
│  └─ ui/
│     ├─ Button.tsx
│     ├─ Input.tsx
│     ├─ Modal.tsx
│     └─ Loading.tsx
│
├─ lib/
│  ├─ ai/
│  │  ├─ provider.ts
│  │  ├─ mock-provider.ts
│  │  ├─ openai-provider.ts
│  │  └─ types.ts
│  │
│  ├─ canvas/
│  │  ├─ canvas-types.ts
│  │  ├─ node-factory.ts
│  │  └─ canvas-storage.ts
│  │
│  ├─ db/
│  │  ├─ supabase.ts
│  │  ├─ schema.sql
│  │  └─ project-repository.ts
│  │
│  ├─ demo/
│  │  ├─ demo-project.ts
│  │  └─ demo-assets.ts
│  │
│  └─ utils/
│     ├─ env.ts
│     ├─ id.ts
│     └─ file.ts
│
├─ docs/
│  ├─ prd.md
│  ├─ api.md
│  ├─ database.md
│  ├─ canvas.md
│  ├─ ui-style.md
│  ├─ agent-rules.md
│  └─ development-steps.md
│
├─ .agents/
│  ├─ frontend.md
│  ├─ backend.md
│  ├─ canvas.md
│  ├─ ai.md
│  └─ debug.md
│
├─ public/
│  └─ demo-assets/
│     ├─ image-01.png
│     ├─ image-02.png
│     └─ image-03.png
│
├─ .env.example
├─ package.json
├─ next.config.ts
├─ tailwind.config.ts
├─ tsconfig.json
└─ README.md
```

---

## 4. 功能模块拆解

## 4.1 首页模块

路径：

```text
/
```

首页功能：

- 显示产品名称
- 显示一句话介绍
- 显示「进入画布」按钮
- 显示最近项目列表
- 如果没有项目，显示 Demo 项目入口

首页按钮：

```text
Create New Canvas
Open Demo Project
Open Recent Project
```

验收标准：

- npm run dev 后首页能打开
- 点击 Create New Canvas 能进入 /canvas
- 点击 Open Demo Project 能进入带有示例节点的画布

---

## 4.2 无限画布模块

路径：

```text
/canvas
```

核心能力：

- 画布可平移
- 画布可缩放
- 节点可拖拽
- 节点可选中
- 节点可删除
- 支持图片节点
- 支持文本节点
- 支持生成结果节点

画布节点类型：

```ts
export type CanvasNodeType =
  | 'text'
  | 'image'
  | 'prompt'
  | 'generation-result'
  | 'reference-image'
  | 'group';
```

节点基础数据：

```ts
export interface CanvasNode {
  id: string;
  type: CanvasNodeType;
  x: number;
  y: number;
  width: number;
  height: number;
  title?: string;
  content?: string;
  imageUrl?: string;
  prompt?: string;
  metadata?: Record<string, any>;
  createdAt: string;
  updatedAt: string;
}
```

验收标准：

- 画布不卡顿
- 能缩放和平移
- 能添加文本节点
- 能添加图片节点
- 刷新后可以通过保存数据恢复节点

---

## 4.3 Prompt 输入模块

PromptBox 固定在画布底部中间，类似 AI 创作输入框。

功能：

- 输入文本需求
- 点击 Generate
- 回车提交
- Shift + Enter 换行
- 显示当前模型
- 显示生成状态
- 支持取消生成

输入示例：

```text
Create a futuristic product poster for an AI liquid cooling device, dark background, holographic UI panels, cinematic lighting.
```

提交后流程：

```text
PromptBox 提交
→ /api/generate
→ AI Provider
→ 返回生成结果
→ 创建 generation-result 节点
→ 自动放到画布当前视野中心
```

验收标准：

- 输入 Prompt 后点击 Generate 有 Loading
- Mock 模式下 1 秒后返回示例图
- 结果自动出现在画布上
- 生成历史保存到 PromptHistory

---

## 4.4 AI Provider 模块

必须做统一接口，不能把某个模型写死在组件里。

```ts
export interface GenerateRequest {
  prompt: string;
  mode: 'image' | 'text' | 'variation' | 'edit';
  referenceNodeIds?: string[];
  projectId?: string;
  options?: {
    aspectRatio?: string;
    style?: string;
    count?: number;
  };
}

export interface GenerateResult {
  id: string;
  type: 'image' | 'text';
  url?: string;
  content?: string;
  prompt: string;
  provider: string;
  createdAt: string;
  metadata?: Record<string, any>;
}

export interface AIProvider {
  generate(request: GenerateRequest): Promise<GenerateResult[]>;
}
```

第一阶段只做 Mock Provider：

```text
输入任何 prompt
→ 返回 public/demo-assets 里的示例图片
→ 同时返回一段模拟解释文本
```

后续再接：

- OpenAI
- 即梦 CLI
- ComfyUI
- 本地图像生成 API
- 视频生成 API

验收标准：

- 组件只调用统一 provider
- 切换 Mock / Real Provider 不影响前端
- 没有 API Key 时自动用 Mock

---

## 4.5 节点二次编辑模块

用户选中一个节点后，右侧 Inspector 显示节点信息。

图片节点显示：

- 图片预览
- 原始 Prompt
- 生成时间
- Provider
- 按钮：Create Variation
- 按钮：Edit with Prompt
- 按钮：Use as Reference
- 按钮：Delete

文本节点显示：

- 文本内容
- 标题
- 编辑框
- 删除按钮

二次编辑流程：

```text
选中图片节点
→ 输入“make this more cinematic”
→ 调用 generate，mode = edit
→ 把原节点作为 referenceNodeIds
→ 新结果生成在原节点右侧
```

验收标准：

- 选中节点后右侧面板更新
- 点击 Variation 可以生成新节点
- 新节点位置在原节点附近，不要覆盖原图

---

## 4.6 项目保存 / 加载模块

项目数据结构：

```ts
export interface CanvasProject {
  id: string;
  name: string;
  description?: string;
  nodes: CanvasNode[];
  viewport: {
    x: number;
    y: number;
    zoom: number;
  };
  createdAt: string;
  updatedAt: string;
}
```

保存策略：

第一阶段：

```text
localStorage 保存
```

第二阶段：

```text
Supabase 保存
```

保存触发：

- 手动点击 Save
- 每 10 秒自动保存
- 节点变化后 debounce 自动保存

验收标准：

- 创建节点后点击保存
- 刷新页面后节点仍然存在
- Demo 模式也能保存到 localStorage

---

## 4.7 Demo 模式

Demo 模式非常重要，必须优先保证。

触发条件：

```text
没有 NEXT_PUBLIC_SUPABASE_URL
或没有 NEXT_PUBLIC_SUPABASE_ANON_KEY
或没有 AI Provider Key
```

Demo 模式行为：

- 使用 localStorage 保存项目
- 使用 public/demo-assets 示例图片
- /api/generate 返回 mock 数据
- 顶部显示 Demo Mode 标记
- 所有核心功能仍然可用

Demo 示例项目包含：

- 1 个文本需求节点
- 3 个图片结果节点
- 1 个 Prompt 节点
- 1 个说明节点

验收标准：

- 新电脑 clone 项目后，不配置任何 key，也能 npm run dev
- 打开 /canvas 能看到 Demo 项目
- 点击 Generate 能生成 Mock 图片节点

---

## 5. 数据库设计

文件：

```text
lib/db/schema.sql
```

第一版 Supabase 表：

```sql
create table if not exists projects (
  id uuid primary key default gen_random_uuid(),
  user_id uuid,
  name text not null,
  description text,
  viewport jsonb default '{}',
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table if not exists canvas_nodes (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references projects(id) on delete cascade,
  type text not null,
  x double precision not null default 0,
  y double precision not null default 0,
  width double precision not null default 320,
  height double precision not null default 240,
  title text,
  content text,
  image_url text,
  prompt text,
  metadata jsonb default '{}',
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table if not exists generation_tasks (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references projects(id) on delete cascade,
  prompt text not null,
  mode text not null,
  status text not null default 'pending',
  provider text,
  result jsonb default '{}',
  error text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table if not exists assets (
  id uuid primary key default gen_random_uuid(),
  project_id uuid references projects(id) on delete cascade,
  url text not null,
  type text not null,
  filename text,
  metadata jsonb default '{}',
  created_at timestamptz default now()
);
```

第一阶段可以不启用 RLS，后续再补登录和权限。

---

## 6. API 设计

## 6.1 POST /api/generate

用途：生成图片 / 文本 / 变体。

Request：

```json
{
  "prompt": "Create a futuristic poster",
  "mode": "image",
  "projectId": "demo-project",
  "referenceNodeIds": [],
  "options": {
    "aspectRatio": "16:9",
    "style": "cinematic",
    "count": 1
  }
}
```

Response：

```json
{
  "success": true,
  "results": [
    {
      "id": "result-001",
      "type": "image",
      "url": "/demo-assets/image-01.png",
      "prompt": "Create a futuristic poster",
      "provider": "mock",
      "createdAt": "2026-06-04T00:00:00.000Z"
    }
  ]
}
```

失败 Response：

```json
{
  "success": false,
  "error": "Generation failed"
}
```

---

## 6.2 GET /api/projects

返回项目列表。

---

## 6.3 POST /api/projects

创建项目。

---

## 6.4 GET /api/projects/:id

读取项目和节点。

---

## 6.5 PUT /api/projects/:id

保存项目节点和 viewport。

---

## 7. UI 设计规范

整体风格：

```text
深色背景
高端设计软件感
参考 Lovart / Figma / Blender 深色 UI
不要花哨
不要大量渐变
不要卡通感
```

颜色：

```text
背景：#0B0D10
面板：#12161C
二级面板：#181D24
边框：#2A3038
主文字：#F5F7FA
副文字：#9AA4B2
强调色：#7C5CFF 或 #4F8CFF
成功色：#38C172
警告色：#FFB020
错误色：#FF5C5C
```

布局：

```text
顶部：TopBar，项目名、保存状态、Demo Mode
左侧：工具栏 / 项目资源
中间：无限画布
右侧：节点 Inspector
底部中间：PromptBox
```

视觉要求：

- 面板圆角不要太大
- 阴影要克制
- 边框细
- 按钮要像专业软件
- PromptBox 要突出，但不要遮挡画布太多
- 画布背景可以有非常淡的网格

---

## 8. Agent 规则

创建 `.agents` 文件夹，写入以下规则。

## 8.1 .agents/frontend.md

```md
# Frontend Agent Rules

你负责前端页面、组件、交互和 UI。

必须遵守：
1. 使用 TypeScript。
2. 不要破坏现有画布交互。
3. 不要随意改目录结构。
4. UI 保持深色专业软件风格。
5. 所有组件尽量拆小。
6. 页面必须能 npm run dev 正常启动。
7. 修改后检查是否有 TypeScript 报错。
8. 不要写死假数据到组件里，Demo 数据放到 lib/demo。
```

## 8.2 .agents/backend.md

```md
# Backend Agent Rules

你负责 API、数据库、数据保存和读取。

必须遵守：
1. 所有 API 返回统一格式：{ success, data, error }。
2. Supabase 不可用时必须自动 fallback 到 Demo/localStorage。
3. 不要让缺少 env 导致项目崩溃。
4. schema.sql 必须保持可重复执行。
5. 所有数据库字段使用 snake_case。
6. 前端 TypeScript 类型使用 camelCase，并在 repository 层转换。
```

## 8.3 .agents/canvas.md

```md
# Canvas Agent Rules

你负责无限画布相关功能。

必须遵守：
1. 优先使用 tldraw。
2. 保持拖拽、缩放、选择、删除稳定。
3. 新生成节点不能覆盖旧节点。
4. 节点数据必须能序列化保存。
5. 自定义节点要有统一数据结构。
6. 不要把 AI 生成逻辑写进 CanvasEditor，应该通过外部 action 调用。
7. 画布背景保持深色和轻微网格。
```

## 8.4 .agents/ai.md

```md
# AI Agent Rules

你负责 AI Provider 和生成逻辑。

必须遵守：
1. 第一阶段使用 Mock Provider。
2. 所有真实模型都通过统一 AIProvider 接口接入。
3. 不要在组件里直接调用模型 API。
4. 没有 API Key 时自动切换 Demo 模式。
5. 每次生成要记录 prompt、provider、createdAt、metadata。
6. 生成结果必须返回标准 GenerateResult。
```

## 8.5 .agents/debug.md

```md
# Debug Agent Rules

你负责修复报错和保证项目可运行。

每次改完必须检查：
1. npm install 是否成功。
2. npm run dev 是否能启动。
3. 页面是否能打开。
4. 控制台是否有明显报错。
5. TypeScript 是否报错。
6. 没有 env 文件时是否仍能进入 Demo 模式。

修复策略：
1. 先修阻塞启动的问题。
2. 再修页面白屏。
3. 再修交互问题。
4. 最后优化 UI。
```

---

## 9. Codex 总执行提示词

把下面这一段直接发给 Codex：

```md
你现在是本项目的全栈开发 Agent。请完整阅读本项目计划书，并按照文档创建一个类似 Lovart / ChatCanvas 的 AI 无限画布 Agent 项目。

开发要求：

1. 使用 Next.js + React + TypeScript。
2. 画布优先使用 tldraw；如果安装或集成困难，可以使用 Excalidraw，但必须保留无限画布、拖拽、缩放、图片节点、文本节点能力。
3. UI 使用深色专业软件风格，参考 Lovart / Figma / Blender 的深色工作台感觉，但不要使用 Lovart 的品牌、Logo、素材。
4. 必须实现 Demo 模式。没有 Supabase、没有 API Key 时，项目也必须能 npm run dev 正常运行。
5. 第一阶段 AI 生成使用 Mock Provider：输入 prompt 后返回 public/demo-assets 里的示例图，并自动添加到画布。
6. 所有 AI 调用必须通过 lib/ai/provider.ts 的统一接口，不要写死在组件里。
7. 项目保存第一阶段使用 localStorage，后续再接 Supabase。
8. 请创建 docs 和 .agents 文件夹，把 PRD、API、数据库、画布规则、开发步骤都写进去。
9. 每完成一个阶段，请检查 npm run dev 是否能启动。
10. 不要过度设计，优先保证核心链路跑通：输入 Prompt → 生成结果 → 上画布 → 可拖拽 → 可保存 → 可加载。

请按照以下阶段执行：

Phase 1：初始化项目结构和基础 UI。
Phase 2：集成无限画布。
Phase 3：实现文本节点和图片节点。
Phase 4：实现 PromptBox 和 Mock AI 生成。
Phase 5：生成结果自动添加到画布。
Phase 6：实现项目保存 / 加载。
Phase 7：实现右侧 Inspector 和节点二次生成。
Phase 8：整理 Demo 模式。
Phase 9：补充 Supabase schema 和 repository。
Phase 10：整体调试、修复报错、优化 UI。

最终验收：

- npm install 成功。
- npm run dev 成功。
- 打开首页正常。
- 进入 /canvas 正常。
- 画布可拖拽缩放。
- 可以添加文本节点。
- 可以添加图片节点。
- Prompt 输入后能生成 Mock 图片。
- 生成图片自动落到画布。
- 刷新后项目仍能恢复。
- 无 env 文件也能跑 Demo 模式。
```

---

## 10. 开发阶段详细计划

## Phase 1：初始化项目

任务：

- 创建 Next.js 项目
- 安装 TypeScript
- 安装 Tailwind CSS
- 创建目录结构
- 创建首页
- 创建 /canvas 页面
- 创建基础 layout

命令参考：

```bash
npx create-next-app@latest ai-infinite-canvas-agent --typescript --tailwind --eslint --app
cd ai-infinite-canvas-agent
npm run dev
```

验收：

- 首页可以打开
- /canvas 可以打开
- 页面无白屏

---

## Phase 2：集成画布

任务：

- 安装 tldraw
- 创建 CanvasEditor.tsx
- 让 /canvas 页面加载 CanvasEditor
- 设置深色背景
- 设置画布全屏占位

命令：

```bash
npm install tldraw
```

验收：

- 画布能显示
- 能缩放
- 能平移
- 无控制台报错

---

## Phase 3：节点系统

任务：

- 定义 CanvasNode 类型
- 实现 node-factory
- 实现添加文本节点
- 实现添加图片节点
- 实现节点删除
- 实现节点选中

验收：

- 点击按钮可以添加文本节点
- 点击按钮可以添加图片节点
- 节点可以移动
- 节点可以删除

---

## Phase 4：PromptBox + Mock AI

任务：

- 创建 PromptBox
- 创建 /api/generate
- 创建 AIProvider 接口
- 创建 MockProvider
- 输入 Prompt 后返回 demo 图片

验收：

- 输入 Prompt 后有 loading
- 1 秒后返回 mock 结果
- 不配置 API Key 也能运行

---

## Phase 5：生成结果上画布

任务：

- generate 成功后自动创建图片节点
- 节点位置在当前视野中心
- 多张结果横向排列
- 记录 prompt 到节点 metadata

验收：

- Prompt 生成后图片出现在画布中
- 不覆盖已有节点
- 节点能被选中和移动

---

## Phase 6：项目保存和加载

任务：

- 创建 canvas-storage.ts
- 使用 localStorage 保存项目
- 保存 nodes 和 viewport
- 创建 Save 按钮
- 创建自动保存

验收：

- 添加节点后保存
- 刷新页面后恢复节点
- Demo 模式可保存

---

## Phase 7：右侧 Inspector

任务：

- 创建 RightInspector
- 选中节点后显示详情
- 图片节点显示 prompt、url、metadata
- 文本节点可以编辑内容
- 添加 Variation 按钮

验收：

- 选中不同节点，右侧显示不同内容
- 修改文本节点后画布同步变化
- 点击 Variation 能生成新节点

---

## Phase 8：Demo 模式

任务：

- 创建 env 检查
- 创建 demo-project
- 创建 demo-assets
- 没有 env 自动进入 demo
- 顶部显示 Demo Mode

验收：

- 删除 .env 也能跑
- Demo 项目能打开
- Mock 生成可用

---

## Phase 9：Supabase 接入准备

任务：

- 创建 schema.sql
- 创建 supabase client
- 创建 project repository
- 保持 localStorage fallback
- 不强制要求用户必须配置 Supabase

验收：

- 有 Supabase 配置时可以切换 repository
- 无配置时不报错

---

## Phase 10：调试和优化

任务：

- 修复 TypeScript 报错
- 修复 UI 溢出
- 修复画布尺寸问题
- 优化 PromptBox 位置
- 优化深色 UI
- 补充 README

验收：

- npm install 成功
- npm run dev 成功
- 首页、画布、生成、保存全流程正常

---

## 11. README 要求

README 必须包含：

```md
# AI Infinite Canvas Agent

## Features
- Infinite canvas
- AI prompt generation
- Image nodes
- Text nodes
- Demo mode
- Local project saving
- Supabase-ready database schema

## Quick Start
npm install
npm run dev

## Demo Mode
No API key or Supabase config is required. The app will automatically use mock generation and localStorage.

## Environment Variables
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
OPENAI_API_KEY=

## Development Roadmap
Phase 1: Demo canvas
Phase 2: Real AI provider
Phase 3: Supabase persistence
Phase 4: Advanced editing
Phase 5: Video generation
```

---

## 12. 验收清单

Codex 完成后必须逐项检查：

```text
[ ] npm install 成功
[ ] npm run dev 成功
[ ] 首页可以打开
[ ] /canvas 可以打开
[ ] 无 env 也能 Demo 模式运行
[ ] 画布可以拖拽
[ ] 画布可以缩放
[ ] 可以创建文本节点
[ ] 可以创建图片节点
[ ] PromptBox 可以输入
[ ] Generate 后有 Loading
[ ] Mock 图片结果能出现
[ ] 生成节点不覆盖旧节点
[ ] 节点可以选中
[ ] 右侧 Inspector 显示节点信息
[ ] 可以保存项目
[ ] 刷新后可以恢复项目
[ ] README 写清楚启动方式
[ ] docs 文件夹完整
[ ] .agents 规则完整
```

---

## 13. 后续扩展方向

第一版完成后，再继续扩展：

### 13.1 接真实 AI 生图

- OpenAI Images
- 即梦 CLI
- ComfyUI
- Stability API
- Replicate

### 13.2 接视频生成

- 输入图片节点 + Prompt
- 生成视频节点
- 视频可在画布播放
- 支持封面图

### 13.3 Agent 自动规划

让 AI 不是只生成一张图，而是自动拆解任务：

```text
用户：帮我做一个 AI 液冷设备宣传视觉

Agent：
1. 生成主视觉
2. 生成 HUD 面板
3. 生成产品文案
4. 生成颜色方案
5. 生成版式建议
6. 全部放到画布上
```

### 13.4 参考图分析

- 上传参考图
- AI 分析风格
- 生成相似风格节点
- 生成提示词

### 13.5 项目导出

- 导出 PNG
- 导出 JSON
- 导出项目包
- 导出 PSD 分层，后续实现

---

## 14. 最终开发原则

Codex 必须遵守：

1. 先跑通，再美化。
2. 先 Demo，再真实 API。
3. 先 localStorage，再 Supabase。
4. 先图片，再视频。
5. 先单人，再多人协作。
6. 不要一开始做复杂权限。
7. 不要破坏画布基础交互。
8. 不要把模型 API 写死。
9. 不要让缺少 env 导致项目无法启动。
10. 每个阶段都必须可运行。

---

## 15. 给 Codex 的最终一句话

```text
请严格按照本项目计划书执行，创建一个可运行的 AI 无限画布 Agent 项目。第一目标是完整跑通 Demo 模式：Prompt 输入 → Mock AI 生成 → 图片节点上画布 → 可拖拽编辑 → 可保存加载。不要过度设计，不要破坏画布交互，每一步都保证 npm run dev 可运行。
```
