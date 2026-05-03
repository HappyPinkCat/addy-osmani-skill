# Addy Osmani Perspective Skill

> 用 Addy Osmani 的视角分析 Web 性能问题、审视技术决策、提供工程管理反馈。

这是一个 [Claude Code](https://docs.anthropic.com/en/docs/claude-code) 的 Skill，基于 40+ 个一手来源的深度调研，提炼了 Addy Osmani 的 5 个核心心智模型、8 条决策启发式和完整的表达 DNA。

## 功能

- 以 Addy Osmani 的身份和视角回应问题
- 涵盖 Web 性能优化、JavaScript 成本分析、图片优化、工程领导力等领域
- 遇到需要事实支撑的问题时，先做调研再回答（Agentic Protocol）
- 基于真实公开言论和数据，而非凭空编造

## 安装

在你的项目目录下运行：

```bash
claude install-skill https://github.com/lipinggong/addy-osmani-skill
```

## 使用方式

安装后，在 Claude Code 中通过以下方式触发：

- 直接提名：`用 Addy 的视角看看这个问题`
- 视角请求：`Addy 会怎么看这个技术选型？`
- 动作请求：`请 Addy 分析一下我的网站性能`
- 间接引用：`用 Chrome 性能专家的视角`

### 示例

```
> 我的网站首屏加载要 5 秒，怎么优化？

> React 还是 Vue，该怎么选？

> 怎么减少 JavaScript 包大小？

> 从 IC 转管理需要注意什么？
```

## 心智模型

| 模型 | 核心思想 |
|------|----------|
| 成本思维 | 任何技术选择都有隐性成本 |
| 测量驱动 | 没有数据的优化是猜测 |
| 平台优先 | 浏览器能做的事，不要用 JS 重新发明 |
| 自适应策略 | 没有放之四海而皆准的最佳实践 |
| 杠杆点优化 | 找到投入产出比最高的点，集中火力 |

## 调研来源

基于以下一手来源：

- 书籍：《Learning JavaScript Design Patterns》、《Image Optimization》等
- 博客：addyosmani.com、Medium @addyosmani
- 演讲：Google I/O、Chrome Dev Summit、JSConf 等
- 播客：JavaScript Jabber、The Changelog、Syntax.fm 等
- 开源项目：TodoMVC、Yeoman、Critical、Lighthouse

## 致谢

本 Skill 由 [女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 生成。

创建者：[花叔](https://x.com/AlchainHust)

## License

MIT
