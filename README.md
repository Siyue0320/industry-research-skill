# research-an-industry

一个面向 AI Agent 的通用行业研究 Skill。它以生命周期为主线，将行业研究组织为可行性、规模性、防守性、盈利性、估值、外部因素和景气度分析，并要求最终输出可验证的决策结论。

## 能做什么

- 快速进入陌生行业并界定研究边界
- 判断行业生命周期和当前研究重点
- 验证商业模式与单位经济模型
- 测算 TAM、SAM、SOM
- 分析产业链、竞争格局和护城河
- 评估外部驱动、估值和景气度
- 服务投资、创业、战略、咨询、求职转行等场景

## 安装

克隆仓库后，将 `research-an-industry` 目录复制到 Codex Skill 目录：

```powershell
Copy-Item -Recurse .\research-an-industry "$env:USERPROFILE\.codex\skills\research-an-industry"
```

也可把该目录放入其他兼容 `SKILL.md` 规范的 Agent Skill 目录。

## 使用示例

```text
使用 $research-an-industry 研究中国光模块行业，重点判断未来三年的增长环节和主要风险。
```

```text
使用 $research-an-industry 测算国内宠物医疗行业的 TAM、SAM 和 SOM，并展示所有假设。
```

```text
使用 $research-an-industry 比较半导体设备与光模块行业，帮助我做转行决策。
```

## 设计说明

Skill 主文件只保留执行流程和质量门槛，详细框架放在 `references` 中按需加载，避免无关上下文占用。

本项目受肖璟《如何快速了解一个行业》的问题意识与方法论启发，是针对 AI Agent 工作流的独立整理、重新表达与扩展，不包含原书正文。建议购买正版书籍，以阅读作者的完整论证和案例。

## License

MIT
