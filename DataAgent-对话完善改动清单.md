# DataAgent 前端改动汇总清单

> 项目：`/Users/a1/Desktop/DataAgent`（Next.js 16 + React 19 + antd 6）
> 范围：本轮对话涉及的全部代码新增 / 修改 / 删除建议
> 状态：已完成并验证

**一句话背景**：后端 `FLOW_EXECUTE_INTELLIGENT_DATA_TASKS` 报 `java.nio.file.NoSuchFileException .../prediction.csv`（`status: 700`），属服务器文件系统异常，前端改不了。因此确认按钮先走本地模拟（mock），数据文件的读取与计算改为纯浏览器方案。

---

## 一、已完成的改动（"确认智能体 → 提交执行"链路）

| 编号 | 文件 | 位置 | 类型 | 目的（一句话） |
|---|---|---|---|---|
| A1 | `src/components/IntelligentAgentSelectComponent/types.tsx` | Props 定义 | 改 | 给确认卡片补上 `dialogueTask`、`taskInput`、`confirmPanelVisibleControl`、`selectedAgentIds`、`onToggleAgent`、`confirming`、`confirmed`、`onConfirm` 八个字段，使卡片能接收真实数据与回调 |
| A2 | `src/components/ReplyIndividualComponent/index.tsx` | 第 73-77 行 | 改 | 渲染确认卡片时把 `props.entity?.dialogueTask` 传进去，卡片才知道"这条回复有没有任务" |
| A3 | `src/components/IntelligentAgentSelectComponent/wrapper.tsx` | 第 8-12 行 | 改 | 引入 `useSelector`、`useSearchParams`、`message`、`LayoutState`（改从 `@/models/store` 取，修掉 ts(2307)）、`flowExecuteIntelligentDataTasks` |
| A4 | 同上 | 第 23-29 行 | 改 | 由 `dialogueTask` 推导 `taskInput` 与 `confirmPanelVisibleControl`（无任务或 `state==='301'` 则不显示卡片） |
| A5 | 同上 | 第 30-38 行 | 改 | 新增 `selectedAgentIds` 状态与 `toggleAgent`，记录勾选了哪些智能体 |
| A6 | 同上 | 第 39-45 行 | 改 | 读取登录用户与会话 ID（`?id=`），并新增 `confirming`（提交中转圈） |
| A7 | 同上 | 第 46 行附近 | 改 | 新增 `confirmed` 状态，成功后按钮变灰、文案改为"已确认，等待执行"，防止重复提交 |
| A8 | 同上 | 第 79-121 行 | 改 | 新增 `onConfirm`：四项前置校验（任务 ID / 至少选一个 / 登录 / 会话 ID）→ 组装 payload → 提交 |
| A9 | 同上 | 第 10 行后 | 改 | 新增 `MOCK_CONFIRM` 开关：`true` 时用 1.2 秒定时器模拟成功，不发请求；后端修好后改 `false` 即恢复真实调用 |
| A10 | 同上 | mock 分支内 | 改 | 成功后派发 `window` 自定义事件 `mock:agent-confirmed`，用于联动右侧面板动画 |
| A11 | `src/components/IntelligentAgentSelectComponent/index.tsx` | 组件首行 | 改 | 加早退 `if (!props.confirmPanelVisibleControl) return null;`，无任务时整张卡片不渲染 |
| A12 | 同上 | 第 127-131 行 | 改 | 把写死的"某高校期末考试监考安排表"示例文案换成 `{props.taskInput}`，显示你真实输入的指令 |
| A13 | 同上 | 第 97-100 行 | 改 | 候选智能体列表的 `map` 补 `key`、`selected`、`onToggle`，让勾选状态受控 |
| A14 | 同上 | 第 151-156 行 | 改 | "确认"按钮补 `onClick`、`loading`、`disabled`，文案随状态在"确认 / 已确认，等待执行"间切换 |
| A15 | `src/components/IntelligentAgentSingleComponent/types.tsx` | Props 定义 | 改 | 补 `selected: boolean` 与 `onToggle: () => void` 两个字段 |
| A16 | `src/components/IntelligentAgentSingleComponent/wrapper.tsx` | 第 31 行 | 改 | `intelligentAgentSelectVisible` 初值由 `false` 改为 `true`（这是"选择"复选框一直不显示的原因） |
| A17 | 同上 | return 段 | 改 | 透传 `selected` 与 `onToggle` 给展示组件 |
| A18 | `src/components/IntelligentAgentSingleComponent/index.tsx` | 第 82-95 行 | 改 | 复选框由"常量 `checked` 无 `onChange`"改为受控 + `onChange`，真正可点 |
| A19 | `src/components/CollaborativeFlow/wrapper.tsx` | 第 2 行 | 改 | `import React, { useEffect, useMemo }`，补上 `useEffect` |
| A20 | 同上 | 第 113 行后 | 改 | 监听 `mock:agent-confirmed` 事件并调用 `onPlay()`，点确认后右侧协作面板自动播放动画（可选叠加 `onReset()` 实现每次从头播） |

---

## 二、待做的改动（"本地读取数据文件 → 真实计算"方案）

> 目标：不连后端，浏览器里真实解析表格、真实计算、真实出图。不是造假数据。这一步考虑mock后再接本地工作量有点大且没有必要，且设计数据分析可能触及底层算法不敢轻易修改，因此只提出想法。

### 阶段 0：依赖与总开关

| 编号 | 文件 | 位置 | 类型 | 目的 |
|---|---|---|---|---|
| B1 | `package.json` | dependencies | 改（命令） | `pnpm add papaparse` + `pnpm add -D @types/papaparse`，用于解析 CSV；装完需重启 `pnpm dev` |
| B2 | `src/localTask/config.ts` | 整个文件 | 新建 | 只放一个 `export const LOCAL_TASK_MODE = true;`，作为"是否走本地模式"的总开关 |

### 阶段 1：让文件不上传也能留在手里

| 编号 | 文件 | 位置 | 类型 | 目的 |
|---|---|---|---|---|
| B3 | `src/components/DroppedUploadInput/wrapper.tsx` | 第 5 行后 | 改 | 引入 `LOCAL_TASK_MODE` |
| B4 | 同上 | 第 159-173 行 | 改 | 本地模式下不把文件推进上传队列、状态直接置 `done`、`url` 用本地 `blob:` 预览地址 |
| B5 | 同上 | 第 178-180 行 | 改 | 条件改为 `uploadTargets.length > 0 || LOCAL_TASK_MODE`，本地模式也展开附件面板 |

**验收**：选 CSV → 卡片显示已完成 → Network 面板里没有 `upload` 请求。

### 阶段 2：把"指令 + 表格"变成一条本地任务

| 编号 | 文件 | 位置 | 类型 | 目的 |
|---|---|---|---|---|
| B6 | `src/localTask/store.ts` | 整个文件 | 新建 | 极简订阅器（`getLocalTask` / `setLocalTask` / `subscribeLocalTask`），跨组件共享当前任务，避免层层传 props |
| B7 | `src/localTask/parseFile.ts` | 整个文件 | 新建 | 用 PapaParse 读 CSV 为 `{columns, rows}`，并清洗 BOM 与列名空格 |
| B8 | `src/localTask/createLocalTask.ts` | 整个文件 | 新建 | 组装任务：有文件则解析并写状态，无文件则提示"还没上传 CSV" |
| B9 | `src/components/Dialogue/actions/dialogueContainerDiv0Div2Div0/onSubmitTask.tsx` | 函数开头 | 改 | 本地模式下拦截：取 `attachments[0].originFileObj` → 调 `createLocalTask` → `return`，不再调用 `flowOnSubmitTask`（这是 700 的入口） |
| B10 | 同上 | 顶部 import | 改 | 引入 `LOCAL_TASK_MODE` 与 `createLocalTask` |

**验收**：选 CSV + 输入指令 + 点发送 → Network 里没有 `flow` 请求、控制台不报红。

### 阶段 3：把结果画出来

| 编号 | 文件 | 位置 | 类型 | 目的 |
|---|---|---|---|---|
| B11 | `src/components/LocalTaskPanel/index.tsx` | 整个文件 | 新建 | 订阅本地任务并渲染：指令、状态文案、前 5 行真实数据表格 |
| B12 | `src/components/Dialogue/index.tsx` | 第 68-71 行消息列表之后 | 改 | 挂载 `<LocalTaskPanel />`，让"执行痕迹"出现在对话区 |
| B13 | `src/localTask/analyze.ts` | 整个文件 | 新建 | 真实计算：猜日期列/金额列、把多种日期格式归一到月份、按月求和并统计跳过的坏行 |
| B14 | `src/components/LocalTaskPanel/index.tsx` | 面板内 | 改 | 加"按月汇总"按钮，展示汇总结论（哪个月最高、金额多少） |
| B15 | 同上 | 面板内 | 改（可选） | 用项目已有的 ECharts 画折线图，`echarts.init(ref).setOption(...)` |

**验收**：图表与用 Excel 手算的结果一致。

### 阶段 4：把"确认"接回本地执行

| 编号 | 文件 | 位置 | 类型 | 目的 |
|---|---|---|---|---|
| B16 | `src/components/IntelligentAgentSelectComponent/wrapper.tsx` | `onConfirm` 的 mock 分支 | 改 | 由"定时器假装成功"改为"真正跑 `analyze` 并把结果写入 `setLocalTask`"，让确认按钮产生真实结果 |

---

## 三、只诊断、未改动的隐患（供以后处理）

| 编号 | 文件 | 位置 | 问题 |
|---|---|---|---|
| C1 | `src/components/Dialogue/flows/OnSubmitTask/codes/FlowNodeSubmitTaskPreparationParameters.tsx` | 第 47-54 行 | `fileUrl` 用 `substring(lastIndexOf('fileName=') + 9)` 截取，未 `decodeURIComponent`、未处理额外查询参数，可能生成错误的文件标识 |
| C2 | `src/components/Dialogue/actions/dialogueContainerDiv0Div2Div0/onSubmitTask.tsx` | 第 31-33 行 | 提交失败只 `console.error`，界面无任何提示 → 这就是"点发送后毫无反应"的直接原因 |
| C3 | `src/models/connect` | 全项目缺失 | 11 个文件 `import type ... from '@/models/connect'` 但模块不存在；因是纯类型导入，运行不受影响，只报 ts(2307) ｜
| C4 | `next.config.ts` | `rewrites()` | 只有 5 条代理，缺 `/intelligentAgentPlatform-taskScheduling`，直接调该服务在 dev 下会 404 |
| C5 | `src/components/TaskItems/index.tsx` | 第 20-30 行 | 任务行复选框写死 `checked={false}` 且无 `onChange`；右侧"XX智能体"徽标来自 `SimplificationOfIntelligentAgents/index.tsx:28` 的硬编码文本 |
| C6 | `src/components/CollaborativeFlow/wrapper.tsx` | 第 18-68 行 | 右侧面板的 6 个智能体、3 个场景、协作步骤全是硬编码演示数据，与左侧勾选无关 |

---

## 四、整体验收清单

- [ ] 勾选智能体 → 点"确认" → 按钮转圈 → 变灰显示"已确认，等待执行"
- [ ] Network 中没有 `flow` 请求（证明未走后端）
- [ ] 右侧协作面板自动播放流程动画（面板需切到"智能体"标签）

---

## 五、回滚方法

| 想恢复什么 | 怎么做 |
|---|---|
| 恢复真实接口调用 | `MOCK_CONFIRM = false` |
| 恢复文件上传到服务器 | `LOCAL_TASK_MODE = false` |
| 彻底移除本地模式 | 删 `src/localTask/`、`src/components/LocalTaskPanel/`，撤销 B3-B5、B9、B12 五处编辑（如果下一阶段还没接后端的话就先放着） |

---

## 附：700 的最终结论（与前端无关）

起因：勾选验证智能体的步骤链路已经做好了，但是后端有问题导致确认智能体后报错，为了可视化先做了mock，勾选后可以确认成功，并自动触发右侧智能体演示动画（目前必须先点开智能体栏目，选择对应数据处理专项，然后从头开始播放智能体协作动画，比较鸡肋，但目前也只能做到这里了）
响应正文原文：

```
"status": 700,
"message": "[Runtime]java.nio.file.NoSuchFileException:
   /tmp/soan-flow/0C5473D954A2434099649ACE3F2D8145/output/0C5473D954A2434099649ACE3F2D8145/prediction.csv"
```

`700` 是平台自定义的"业务运行时异常"码，不是 HTTP 状态码。`prediction.csv` 与 `soan-flow` 在前端代码里 0 命中，说明路径由后端流程引擎自行拼接。需要后端确认两件事：该输出目录由谁创建；`prediction.csv` 这个文件名从哪来（很可能是某个智能体任务模板里写死的示例）。
