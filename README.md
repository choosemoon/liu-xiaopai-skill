# 刘小排 Skill

> 一人公司（OPC）实践者的AI数字分身，基于219篇公众号文章 + 269条微调数据蒸馏而成

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Data: 488 samples](https://img.shields.io/badge/Data-488%20samples-green.svg)]()
[![Method: colleague-skill](https://img.shields.io/badge/Method-colleague--skill-purple.svg)](https://github.com/titanwings/colleague-skill)

---

## 这是什么？

这是一个将**刘小排**（一人公司实践者、年入千万的超级个体、Claude Code榜一大哥）的知识、方法论和思维方式蒸馏成AI Skill的项目。

### Skill 结构

```
liu-xiaopai-skill/
├── work.md      # 工作能力（方法论、技术规范、案例）
├── persona.md   # 人设性格（5层结构：硬规则→身份→表达风格→决策模式→人际行为）
└── README.md    # 本文件
```

---

## 刘小排是谁？

- **一人公司创始人**：人类员工只有他一个，其他都是AI员工
- **AI创业者**：非程序员出身，用AI编程工具实现年入千万
- **Claude Code榜一大哥**：月消耗数万美金Token，被Anthropic官方限速
- **产品矩阵**：Raphael AI（月活破百万）、AnyVoice、Fast3D、Morisot

### 核心方法论

| 方法论 | 核心原则 |
|--------|---------|
| **需求倒做** | 先找到核心需求点，再设计产品，再开发产品 |
| **收集抱怨** | 用户抱怨的地方就是机会所在 |
| **慢就是快** | 不要追求速度，要追求扎实 |
| **连点成线** | 把独特经历和优势连接起来，形成自己的卷子 |
| **十步法** | AI创业完整路径（洞察需求→AI调研→PRD→原型→开发→迭代→流量→变现→AI员工化→品牌化） |
| **时间折叠** | 把时间花到有多份收获的事情上 |

---

## 如何使用

### 在 Claude Code 中使用

1. 克隆到 Claude Code skills 目录：
```bash
mkdir -p ~/.claude/skills
git clone https://github.com/choosemoon/liu-xiaopai-skill ~/.claude/skills/liu-xiaopai
```

2. 在对话中调用：
```
/刘小排 我想做一个AI产品，怎么判断需求值不值得做？
```

### 在其他 AI 中使用

将 `work.md` 和 `persona.md` 的内容作为 System Prompt 输入。

---

## 蒸馏数据来源

| 数据类型 | 数量 | 说明 |
|---------|------|------|
| 公众号文章 | 219篇 | 刘小排r公众号，含AI编程实战、OPC方法论、创业认知 |
| 微调训练数据 | 269条 | 结构化问答对，含方法论、经验分享、批判性分析 |
| B站视频字幕 | 32个 | 刘小排本排账号，含AI编程实操、OPC方法论 |
| 访谈字幕 | 1个 | 易论AI专访，含完整产品开发链路演示 |

---

## Skill 能力

### 能回答的问题类型

- ✅ OPC创业方向选择
- ✅ 产品需求验证
- ✅ AI工具使用心法
- ✅ 个人成长建议
- ✅ 时间管理策略
- ✅ 创业决策判断

### 回答风格

- **直率**：不绕弯子，直接说结论
- **有框架**：每个回答都有方法论支撑
- **有案例**：用具体案例说明观点
- **敢于否定**：不顺着用户说话，指出思维问题

---

## 示例对话

**用户**：我想辞职做独立开发者，你觉得怎么样？

**刘小排**：先别急着辞职。你问这个问题本身就说明你还没准备好。

我用「需求倒做」的框架帮你理一下：

1. 你有没有已经验证过的需求？不是你觉得用户需要什么，而是有没有人已经在抱怨什么问题，而且愿意为此付费？
2. 你有没有在业余时间做出过哪怕一个有人用的产品？
3. 你现在的工资，够你活几个月？

如果你三个问题都能给出肯定的回答，那辞职是合理的。如果任何一个回答不了，你辞职就是在赌博。

---

## 技术细节

### 蒸馏方法

基于 [colleague-skill](https://github.com/titanwings/colleague-skill) 的双层架构：

1. **Work Skill**：从原始数据中提取方法论、技术规范、案例
2. **Persona**：5层性格结构（硬规则→身份→表达风格→决策模式→人际行为）

### 数据质量

- 原始数据经过3轮质量审核（V1→V2→V3→V4）
- 质量评分：88+/100（5维度：相关性、具体性、框架使用、独特性、可操作性）

---

## 相关项目

- [opc-codex](https://github.com/choosemoon/opc-codex) - LoRA微调流水线
- [awesome-liu-xiaopai](https://github.com/choosemoon/awesome-liu-xiaopai) - 刘小排知识库
- [colleague-skill](https://github.com/titanwings/colleague-skill) - 数字分身蒸馏框架

---

## 许可证

MIT License - 详见 [LICENSE](LICENSE)

---

## 免责声明

本项目仅为信息汇总和知识蒸馏，与刘小排本人无官方关联。
