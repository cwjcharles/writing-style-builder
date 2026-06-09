# 文风 Skill 构建器

版本：1.0  
作者：Charles Chen

`writing-style-builder` 是一个用于创建和迭代个人 AI 文风 Skill 的元技能。它不会直接替用户写文章，而是引导用户把自己的写作偏好、表达习惯、结构判断、禁用表达和自检标准沉淀成一份可复用的 `SKILL.md`。

这个技能依据《如何建立自己的 AI 文风 Skill.md》整理而成，适合希望降低 AI 写作同质化、让 AI 初稿更接近个人表达习惯的用户。

## 适用场景

- 想建立一份自己的 AI 写作风格 Skill。
- 想让 AI 写得更像本人，而不是默认的平均风格。
- 已经有几篇代表作，希望提炼个人文风规则。
- 已经有 AI 初稿和人工改稿，希望从差异中更新文风 Skill。
- 想把“去 AI 味”从一次性提示词升级为可长期迭代的写作规则。

## 核心思路

很多“去 AI 味”提示词只是在替换表层词汇，例如删除“综上所述”“首先其次最后”“赋能闭环”等表达。但真正的问题不是几个词，而是 AI 默认输出的是安全、顺滑、正确但缺少个人判断的平均风格。

这个 Skill 的目标是把用户隐性的写作判断显性化，包括：

- 开头如何进入主题。
- 小标题像判断还是像目录。
- 句子节奏偏短促还是展开。
- 观点表达应该直接还是留余地。
- 哪些词、句式、结构绝对不用。
- 什么样的例子和材料才算有效。
- 写完以后如何自检是否仍然像本人。

## 工作流程

`writing-style-builder` 支持两种入口。

### 从零创建

适合还没有个人文风 Skill 的用户。

1. 通过访谈挖出写作偏好。
2. 分析 3-5 篇用户认可的代表作。
3. 生成第一版文风 Skill。
4. 用真实选题试写，暴露问题。
5. 让用户人工改稿，形成 AI 稿和人工稿对照。
6. 从改稿差异中提炼候选规则。
7. 经用户确认后合并进长期文风 Skill。
8. 补充四层自检系统。
9. 交付最终 `SKILL.md`。

### 迭代已有 Skill

适合已经有 AI 初稿和人工改稿，想更新文风规则的用户。

1. 读取现有文风 Skill。
2. 对比 AI 初稿和人工改稿。
3. 区分文风修改、内容修改、事实修正和素材补充。
4. 提炼可执行的候选文风规则。
5. 经用户确认后合并回原 Skill。

## 目录结构

```text
writing-style-builder/
├── SKILL.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── style-skill-template.md
├── references/
│   ├── interview-questions.md
│   ├── iteration-loop.md
│   └── self-check-system.md
└── 如何建立自己的 AI 文风 Skill.md
```

主要文件说明：

- `SKILL.md`：技能主体，定义触发场景、工作流程、检查点和异常处理。
- `agents/openai.yaml`：面向 OpenAI/Codex 界面的展示元数据。
- `assets/style-skill-template.md`：生成个人文风 Skill 时使用的模板。
- `references/interview-questions.md`：自我访谈问题清单。
- `references/iteration-loop.md`：改稿对照、差异分析和规则迭代流程。
- `references/self-check-system.md`：四层自检系统说明。
- `如何建立自己的 AI 文风 Skill.md`：本技能的原始方法论来源文档。

## 安装方式

将本仓库放入 Codex 的 skills 目录，或复制到你当前 Agent 支持的技能目录中。

示例：

```powershell
git clone <your-repo-url> writing-style-builder
```

然后将目录移动或复制到对应的 skills 路径。安装后，Agent 会根据 `SKILL.md` frontmatter 中的 `name` 和 `description` 判断何时触发。

## 使用方式

安装后，可以用类似下面的方式调用：

```text
Use $writing-style-builder to help me build a personal writing-style skill.
```

中文也可以直接说：

```text
帮我建立一个自己的 AI 文风 Skill。
```

或者：

```text
这是 AI 初稿，这是我改过的版本，帮我提炼成文风规则并更新我的 Skill。
```

## 注意事项

- 第一版文风 Skill 不追求完美，只要能跑起来即可。
- 真正让 Skill 变准的是用户亲手改过的稿子。
- 不要把事实修正、临时素材和敏感原文误写成长期文风规则。
- 成品文风 Skill 只写“这个人怎么写”，不要写“如何维护这份 Skill”的元流程。
- 文风 Skill 不是自动写作按钮，最终立场、真实体验和终审仍然需要用户自己完成。

## 版本信息

- 当前版本：1.0
- 作者：Charles Chen
- 类型：AI Skill / Meta Skill
- 语言：中文
