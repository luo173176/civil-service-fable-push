# civil-service-fable-push：四川事业单位综合岗寓言训练

> 每天中午 **12:00**（北京时间），围绕四川事业单位综合岗公共科目《综合知识》的一个模块或题型，先用一篇寓言帮助理解，再给出考点、解题步骤和原创训练题，推送到手机上。

## 内容形式

每次推送包含：

1. **寓言故事**：用村落、机关、集市、驿站等具体场景呈现一个知识点或做题陷阱；
2. **题型与考点揭晓**：说明所属模块、适用题型和核心考点；
3. **题型拆解**：把审题、排除和作答步骤讲清楚；
4. **必背清单**：整理成考前可快速复习的短句；
5. **四川考场提醒**：结合四川《综合知识》考试范围；
6. **训练题**：提供判断、单选、多选、判断简析、案例分析或写作训练，并附答案解析。

寓言是理解工具，不是把考试知识改写成故事就结束；每篇文章必须回到题型、依据和作答方法。

## 训练范围

训练主题库依据四川省人力资源和社会保障厅发布的《四川省事业单位公开招聘工作人员公共科目〈综合知识〉笔试考试大纲》设计，覆盖：

- 思想政治与时事知识；
- 宪法、行政法、民法典、刑法、监察法和公职人员政务处分等法律常识；
- 经济和管理常识，包括供求、宏观调控、公共管理、公共政策和危机管理；
- 科技与文化常识；
- 国情、省情和四川区域发展；
- 公文文种、格式和撰写；
- 职业能力测试中的言语理解、判断推理、数量关系与资料分析；
- 判断简析、案例分析（含材料评价分析）和综合知识写作。

四川官方大纲明确，《综合知识》包含客观性和主观性试题，题型包括判断题、填空题、单项选择题、多项选择题、判断简析题、案例分析（含材料评价分析）题、写作题等。具体考试科目、时间和题型安排仍以当次招聘公告为准。

## 功能特性

- **寓言辅助理解**：先讲故事，再揭晓题型和考点，帮助建立场景记忆。
- **训练主题循环**：随机选择未使用主题，记录在 `state/used_concepts.json`，用完一轮自动循环。
- **LLM 生成**：支持任意 OpenAI 兼容接口。
- **无 Key 兜底**：未配置 `LLM_API_KEY` 时，从 `stories/pregenerated/` 按文件名顺序推送人工准备的训练文章。
- **多渠道推送**：支持 Server酱、PushPlus、Bark、Telegram、企业微信、钉钉、飞书和 SMTP 邮件。
- **自动闭环**：GitHub Actions 定时触发 → 生成寓言训练 → 推送 → 自动提交文章与状态。

## 目录结构

```text
civil-service-fable-push/
├── .github/workflows/push.yml       # 定时生成与推送
├── config/concepts.yaml             # 四川综合知识训练主题库
├── prompts/story_prompt.md          # 寓言+题型训练提示词
├── scripts/main.py                  # 选主题、生成、保存、推送、记状态
├── scripts/llm.py                   # LLM 调用与文章结构校验
├── scripts/push.py                  # 多渠道推送与格式适配
├── stories/pregenerated/            # 无 LLM Key 时的人工兜底文章
├── state/used_concepts.json         # 主题循环和推送历史
└── tests/                            # 回归测试
```

## 五步部署

### 1. 配置仓库

可以直接 Fork 本仓库或使用模板创建自己的仓库。Fork 后需要在 Actions 页面点击 **Enable scheduled workflows**，否则定时任务不会运行。

### 2. 配置 Secrets

最小配置为：

- `LLM_API_KEY`：任意 OpenAI 兼容模型的 API Key；
- `LLM_BASE_URL`：接口地址；
- `LLM_MODEL`：模型名称；
- `PUSH_CHANNEL`：如 `serverchan`；
- 对应渠道的 Token 或 Webhook。

高级配置还包括 `LLM_TEMPERATURE`、`LLM_MAX_TOKENS`、`LLM_TIMEOUT`、`LLM_MAX_RETRIES`。推送时间相关配置为 `SLOT_TIMES` 和 `SLOT_WINDOW_MINUTES`，详见 `.env.example`。

### 3. 检查 Actions

确认工作流“每日寓言推送”处于启用状态。GitHub 的 schedule 是尽力而为调度，工作流每 15 分钟触发，并在 12:00 附近增加错峰触发；档期错过后默认持续补发，避免整天漏推。

### 4. 手动运行测试

在 **Actions → 每日寓言推送 → Run workflow** 手动运行一次，检查日志中是否出现：

- “本次概念”对应一个四川综合知识训练主题；
- 文章包含寓言、题型拆解、必背清单、四川考场提醒和训练题；
- 渠道显示推送成功或明确的跳过/失败原因；
- `stories/` 和 `state/used_concepts.json` 有更新。

### 5. 每日接收

默认每天北京时间 12:00 推送一篇。GitHub 调度可能延迟，但不会因为错过固定窗口而放弃当天补发。若必须分钟级准点，可使用外部定时服务调用 `workflow_dispatch`。

## 本地运行

```bash
pip install -r requirements.txt
cp .env.example .env                 # 填写 LLM 和推送渠道配置
python scripts/main.py               # 完整流程
python scripts/main.py --dry-run     # 生成保存，不推送、不写状态
python scripts/main.py --concept administrative-law
python scripts/main.py --list-concepts
```

`--concept` 仍然保留这个参数名以兼容既有使用方式，但它现在表示训练主题 ID，而不是旧项目的学术概念 ID。

## 添加训练主题

编辑 `config/concepts.yaml`，保持以下字段完整，`id` 必须唯一：

```yaml
- id: your-topic-id
  name: 训练主题名称
  discipline: 四川综合知识模块
  difficulty: 适用题型
  one_liner: 主题在考试中的核心定位。
  key_points:
    - 必背要点一
    - 必背要点二
    - 必背要点三
  exam_relevance: 四川综合知识中的考法和应用。
  misconception: 常见错误理解或干扰项。
  metaphor_hint: 寓言场景设计建议。
```

提示词模板会把这些字段交给模型，生成“寓言+题型训练”文章。新增主题时，优先写清楚容易混淆的边界、适用题型和答题步骤，不要只写宽泛定义。

## 人工预生成文章

把文章放进 `stories/pregenerated/`，并在正文中使用以下任一种标记，让程序能识别训练主题：

```markdown
**训练主题：行政处罚与行政强制**
```

也兼容 `**主题：主题名**` 和旧格式 `**概念：主题名**`。预生成文章应保留以下章节：

```text
## 寓言故事
## 题型与考点揭晓
## 题型拆解
## 必背清单
## 四川考场提醒
## 训练题
```

## 参考依据

本项目按四川省人力资源和社会保障厅 2024 年发布的大纲设计。大纲自 2024 年 5 月 1 日起用于全省事业单位公招公共科目《综合知识》命题，内容和题型以官方文件及当次招聘公告为准。

- [四川省人力资源和社会保障厅：关于印发《四川省事业单位公开招聘工作人员公共科目〈综合知识〉笔试考试大纲》的通知](https://rst.sc.gov.cn/rst/gsgg/2024/2/21/064e5c7b998b473b9a333b1a50b24432.shtml)
- [中国国家人才网转载：四川事业单位招聘笔试考什么？最新考纲](https://www.ncss.cn/ncss/jydt/jy/202402/20240227/2293258243.html)
- [四川省人事考试中心：相关招聘公告示例](https://www.scpta.com.cn/front/News/info/381b9f40a7d84167b0140f42819d4100?t=72)

## 注意事项

- 训练文章用于学习和复习，不保证覆盖具体岗位当次考试，也不声称押中真题。
- 时事主题应定期更新；历史事实、法律规定和政策表述如发生变化，应以最新官方文件为准。
- 题型、考试科目、时间和分值可能随招聘单位和当次公告变化，不能仅凭本项目 README 判断。
- 密钥只放 GitHub Secrets 或本地 `.env`，不要写进代码、README 或 Issue。
