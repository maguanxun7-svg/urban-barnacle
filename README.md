# urban-barnacle — 创意生产 Skills

这是一个面向中文创意设计、图片修整以及印刷生产工作流的 Agent Skills 项目，当前处于初始发布阶段。

## 已发布技能

| Skill | 用途 | 文件 |
| --- | --- | --- |
| photoshop-retouching | 提供 Adobe Photoshop 2026 的分步骤修图指导、参数建议、非破坏性工作流与导出检查 | [SKILL.md](.agents/skills/photoshop-retouching/SKILL.md) |

## 如何使用

1. 克隆此仓库，并在支持 Agent Skills 的 Codex 项目环境中打开。
2. 技能位于 `.agents/skills/` 目录。可按名称调用，或描述需要的修图任务。
3. 提供原始图片或截图、目标效果、输出尺寸及用途。此技能提供指导，不会直接修改 Photoshop 文档，也不要求第三方付费 API。

示例：

```text
$photoshop-retouching 为这张产品图规划非破坏性修图流程，保留真实材质，并检查印刷输出。
```

## 维护范围

- 逐步完善创意设计和印刷生产相关工作流。
- 欢迎通过 Issues 提交可复现的问题、建议和使用反馈。
- 当前尚未声明广泛采用或活跃用户数据；请以仓库公开记录为准。

## 许可证

仓库目前公开可读；正式开源许可证尚待维护者选定。
