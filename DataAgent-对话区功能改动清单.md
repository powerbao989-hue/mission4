# DataAgent 左侧对话区功能改动清单

- **项目路径**：`/Users/a1/Desktop/DataAgent`
- **技术栈**：Next.js 16（App Router）+ React 19 + antd v6 + redux-toolkit + Horsecoder 流程化代码生成
- **整理时间**：2026-11-27
- **状态说明**：✅ 已落地并验证为"代码已生效" ｜ ❌ 本阶段不做（依赖后端）

本次共涉及三块功能：**删除对话**、**检索对话**、**新增对话时自定义名称**；另有"已有对话改名"因依赖后端而搁置。

---

## 一、删除对话（前端已完成，后端空实现）

入口：鼠标悬停左侧对话卡片 → 卡片右侧出现 🗑️ → 点击 → Popconfirm 二次确认 → 调后端删除流程 → 成功后 toast 提示并刷新列表。

| # | 文件 | 位置 | 改动内容 | 目的 | 状态 |
|---|---|---|---|---|---|
| 1 | `src/components/DialogueCardSingleItem/types.tsx` | 末尾 | 新增 prop 类型 `onDeleteDialogueCard: () => Promise<void>` | 让卡片组件能向外触发删除 | ✅ |
| 2 | `src/components/DialogueCardSingleItem/wrapper.tsx` | `[YOUR CODE HERE]` 区（约 23–40 行） | 新增 `onDeleteDialogueCard` 处理函数：调用 `flowDeleteConversationFacade({ sessionId: entity.imConversationId })` → `message.success('对话已删除')` → 若删除的是当前选中对话则 `forwardIndexMain()` → `dispatch(refreshLeftComponentComponentDialogueListRefreshSignalState(...))`；失败时 `message.error('删除失败，请稍后重试')` | 打通删除动作与后端、删完刷新列表 | ✅ |
| 3 | `src/components/DialogueCardSingleItem/index.tsx` | 卡片容器内、`.dialogueCardSingleItem` 之后（约 73–89 行） | 新增 `.dialogueCardActions` 容器（`onClick` 阻止冒泡）+ `Popconfirm`（title `删除该对话？`）+ `DeleteOutlined` 图标 | 提供悬停删除入口与二次确认 | ✅ |
| 4 | `src/components/DialogueCardSingleItem/index.module.css` | 文件末尾（142–168 行） | 新增 `.dialogueCardActions`（`position:absolute`、默认 `opacity:0`）、`.dialogueCardSingleItemDiv:hover .dialogueCardActions`（`opacity:1`）、`.dialogueCardDeleteIcon` 及 hover 变红 | 图标平时隐藏、悬停才显现 | ✅ |

> **注意事项**：前端链路完整，但后端流程 `@com.horsecoder.im/FLOW_DELETE_CONVERSATION` 是空实现——传入真实 `sessionId` 返回 `200 成功`，数据一条未删。功能"看起来无效"的原因在后端，已列入待办。

---

## 二、检索对话（已完成，含两处 bug 修复）

入口：左侧搜索框输入关键词 → 列表实时过滤 → 无命中时显示"未找到相关对话"。

| # | 文件 | 位置 | 改动内容 | 目的 | 状态 |
|---|---|---|---|---|---|
| 5 | `src/components/LeftComponent/types.tsx` | 组件 props 类型 | 新增 `searchKeyword` / `setSearchKeyword` | 关键词可在父子组件间传递 | ✅ |
| 6 | `src/components/LeftComponent/setter.tsx` | setter 定义 | 新增 `setSearchKeyword` | 生成代码的 setter 与实际状态对齐 | ✅ |
| 7 | `src/components/LeftComponent/wrapper.tsx` | 第 56 行 | 新增 `const [searchKeyword, setSearchKeyword] = useState<string>('')` | 保存输入的关键词 | ✅ |
| 8 | `src/components/LeftComponent/wrapper.tsx` | 第 65–81 行 | 新增 `filteredDialogueCardList` 的 `useMemo`：按 `name` 与"解析后的消息文本"过滤 | 按关键词筛选卡片 | ✅ |
| 9 | `src/components/LeftComponent/wrapper.tsx` | 第 138、140–141 行 | 渲染时传 `dialogueCardList={filteredDialogueCardList}`，并传 `searchKeyword` / `setSearchKeyword` | 把过滤结果与受控值接入渲染层 | ✅ |
| 10 | `src/components/LeftComponent/index.tsx` | 第 199–205 行 | 搜索框改为受控 `Input`：`value` + `onChange` + `allowClear` | 输入即触发过滤、支持一键清空 | ✅ |
| 11 | `src/components/LeftComponent/index.tsx` | 第 211、217 行 | 卡片映射加 `key`；新增"未找到相关对话"空态 | 避免列表错位、无结果有提示 | ✅ |
| 12 | `src/components/LeftComponent/wrapper.tsx` | 第 65–81 行（修复） | 过滤逻辑改为 `JSON.parse(item.recentMessageContent).message` 再匹配，解析失败则只按 `name` | 修复"输入 c/d 全部命中"：原逻辑拿整段 JSON 匹配，命中的是 `conversationId`、`content` 等字段名 | ✅ |
| 13 | `src/components/LeftComponent/wrapper.tsx` | 第 82 行（修复） | `eventsLeftComponentDiv1Div1Div1Div1Div0(...)` 入参由 `dialogueCardList` 改为 `filteredDialogueCardList` | 修复"搜索状态下点卡片跳到错误对话"（索引与过滤后列表不匹配） | ✅ |

**修复后的过滤逻辑**

```ts
const filteredDialogueCardList = useMemo(() => {
  const keyword = searchKeyword.trim().toLowerCase();
  if (!keyword) return dialogueCardList;
  return dialogueCardList.filter((item) => {
    const name = (item.name || '').toLowerCase();
    let messageText = '';
    try {
      const raw = item.recentMessageContent || '';
      const parsed = typeof raw === 'string' ? JSON.parse(raw) : raw;
      messageText = (parsed?.message || '').toString().toLowerCase();
    } catch (error) {
      messageText = '';
    }
    return name.includes(keyword) || messageText.includes(keyword);
  });
}, [dialogueCardList, searchKeyword]);
```

---

## 三、新增对话时自定义名称（不依赖后端，真正落库）

入口：点左上角 **+** → 弹输入框 → 输入名称 → 确定；点"取消"则放弃创建；留空则使用默认的"用户名-时间"。

| # | 文件 | 位置 | 改动内容 | 目的 | 状态 |
|---|---|---|---|---|---|
| 14 | `src/components/LeftComponent/actions/addNewConversation/onNewConversation.tsx` | 第 25–26 行 | 调流程前插入 `window.prompt` 收集名称，并 `sessionStorage.setItem('pendingConversationName', ...)`；`null`（取消）则 `return` | 在"新建对话"入口收集用户输入 | ✅ |
| 15 | `src/components/LeftComponent/flows/OnNewConversation/codes/FlowCodePrepareCreateSessionParameters.tsx` | 第 44–46 行 | `name` 改为"优先取 sessionStorage 中的名字，否则回退 `loggedinUser.name + '-' + 时间`"，用后 `removeItem` 清理 | 把自定义名传给创建接口的 `name` 参数（该参数最终存入 `conversationName`，即卡片标题） | ✅ |

**取值逻辑**

```ts
const pendingName = typeof window !== 'undefined'
  ? (sessionStorage.getItem('pendingConversationName') || '')
  : '';
name = pendingName || (loggedinUser.name + '-' + formatDateTime(new Date()));
if (typeof window !== 'undefined') sessionStorage.removeItem('pendingConversationName');
```

> 该改动为真实生效：名称写入后端 `im_user_conversation`，刷新、换设备均保持。

---

## 四、已有对话改名（❌ 本阶段不做，依赖后端）

**结论**：改名必须修改后端 `im_user_conversation` 表的 `name` / `conversation_name` 列，而前端能调用的流程中不存在该能力——IM 服务（`:41329`）与 mall.dialogue 服务（`:30432`）共 16 个候选流程 ID 全部返回 `[Runtime]流程未找到`。前端无法绕过，因此**不在本阶段实现**。

以下为已评估但**未实施**的"本地改名"方案（仅存 `localStorage`，换浏览器/清缓存失效，属于假功能，故放弃）：

| 序号 | 文件 | 拟定改动 | 目的 |
|---|---|---|---|
| — | `src/components/LeftComponent/flows/OnInitializeUserDialogueCardList/codes/FlowNodeConvertDialogueCardList.tsx` | `displayName` 前插入从 `localStorage.conversationNameMap` 取自定义名 | 显示本地改过的名字 |
| — | `src/components/DialogueCardSingleItem/types.tsx` | 新增 `onRenameDialogueCard` | 类型占位 |
| — | `src/components/DialogueCardSingleItem/wrapper.tsx` | 新增写 `localStorage` 的改名处理函数 | 改名仅存本机 |
| — | `src/components/DialogueCardSingleItem/index.tsx` | 新增 `EditOutlined` 铅笔图标 | 改名入口 |
| — | `src/components/DialogueCardSingleItem/index.module.css` | `.dialogueCardActions` 加 `display:flex; gap:6px`，新增 `.dialogueCardEditIcon` | 两图标并排显示 |

---

## 五、后端待办（诊断结论，供后续对接）

### 5.1 删除流程为空实现

- 流程：`@com.horsecoder.im/FLOW_DELETE_CONVERSATION`（节点代码 `@com.horsecoder.im/FLOW_CODE_DELETE_CONVERSATION`）
- 现象：传真实 `sessionId` 返回 `{"result":true,"status":200,"data":{"value":{}}}`，但随后
  - `FLOW_SEARCH_IM_CHAT_RECORDS_BASED_ON_ID`（`queryFilter.sessionId` 相同）仍能查到全部消息；
  - `FLOW_QUERY_USER_CONVERSATION_LIST_BASED_ON_USER_ID_LIST` 仍返回该对话。
- 期望：按 `sessionId` 删除消息记录，并删除/标记 `user_conversation` 关联行（列表查询的就是这张表，字段 `id` = userConversationId），必要时清理 session 主记录。
- 复现命令：

```bash
curl -X POST http://30.0.0.58:41329/api/engine/flow \
  -H 'Content-Type: application/json' \
  -d '{"flowId":"@com.horsecoder.im/FLOW_DELETE_CONVERSATION","params":{"sessionId":"<真实会话ID>"}}'
```

### 5.2 缺少改名流程

- 需要新增：`@com.horsecoder.im/FLOW_UPDATE_CONVERSATION_NAME`
- 入参：`sessionId`（即 `imConversationId`）、`name`（新名称）
- 实现：`update im_user_conversation set name = #{name}, conversation_name = #{name} where im_conversation_id = #{sessionId}`
- 上线后前端改动极小：卡片铅笔图标的处理函数中调用该流程（`flowUpdateConversationNameFacade({ sessionId, name })`），其余 UI 已具备（可复用删除图标的容器与样式）。

---

## 六、验收清单（人工自测）

- [ ] 搜索框输入某条对话名片段 → 只显示匹配项
- [ ] 搜索状态下点击卡片 → 右侧打开的是被点击的那条对话（不是第一条）
- [ ] 点搜索框右侧 × → 列表恢复全量
- [ ] 点 **+** → 输入 `XXX` → 确定 → 列表新卡片标题为 `XXX`
- [ ] 点 **+** → 点"取消" → 不创建新对话
- [ ] 鼠标悬停卡片 → 出现 🗑️ 图标 → 点击弹出确认框（当前因后端空实现，确认后会提示成功但数据仍在）
- [ ] 刷新页面 → 卡片名称与列表状态保持

---

## 七、改动文件总表（共 13 个 + 1 个未实施区）

```
src/components/LeftComponent/types.tsx
src/components/LeftComponent/setter.tsx
src/components/LeftComponent/wrapper.tsx
src/components/LeftComponent/index.tsx
src/components/LeftComponent/actions/addNewConversation/onNewConversation.tsx
src/components/LeftComponent/flows/OnNewConversation/codes/FlowCodePrepareCreateSessionParameters.tsx
src/components/DialogueCardSingleItem/types.tsx
src/components/DialogueCardSingleItem/wrapper.tsx
src/components/DialogueCardSingleItem/index.tsx
src/components/DialogueCardSingleItem/index.module.css
```

## 八、回滚方式

```bash
cd /Users/a1/Desktop/DataAgent
git status --short                # 查看被修改的文件
git diff --stat                   # 查看每个文件改动行数
git diff <文件路径>                # 查看单个文件的具体改动
git checkout -- <文件路径>         # 撤销某个文件的改动
```

> 提示：`flows/codes/` 与 `actions/` 下的文件属于 Horsecoder 生成的"参考代码生成区域"，若重新生成组件，上述自定义改动可能被覆盖，建议将本清单与关键代码片段另行留存。

---

## 附：排查过程中确认的关键数据链路

| 环节 | 说明 |
|---|---|
| 对话列表数据来源 | `src/components/LeftComponent/wrapper.tsx` → `onInitializeUserDialogueCardList` → `flowQueryUserConversationListBasedOnUserIdList`（`userIdList` + 分页） |
| 卡片字段映射 | `FlowNodeConvertDialogueCardList.tsx`：`name = conversationName \|\| name`、`recentMessageContent = latestMessage.content`（**原始 JSON 字符串**） |
| 选中对话 | URL query `?id=<imConversationId>`（`useSearchParams` 读取） |
| 列表刷新机制 | dispatch `refreshLeftComponentComponentDialogueListRefreshSignalState(<string>)` → wrapper 的 `useEffect` 依赖 `dialogueListRefreshSignal` 重新拉取 |
| 接口代理 | `next.config.ts` 开发期 rewrite：`/app-im/*` → `http://30.0.0.58:41329`，`/mall-dialogue/*` → `http://30.0.0.58:30432` |
| 流程调用统一入口 | 各 flow 目录下 `index.ts` 向 `/xxx/api/engine/flow` POST `{ flowId, params }`，facade 解包 `data.value` |
