# Cursor Rules

这是一个包含 Cursor IDE AI 助手规则的仓库，用于为 AI 编程助手提供项目特定的指导方针。

## 目录结构

```
cursor-rules/
├── README.md                                    # 仓库说明文档
├── flutter-core-rules.mdc                       # Flutter 核心目录规则 (lib/core/**/*.*)
├── flutter-feature-rules.mdc                    # Flutter 功能模块规则 (lib/features/**/*.*)
├── flutter-general-best-practices.mdc           # Flutter 通用最佳实践 (lib/**/*.*)
├── flutter-performance-rules.mdc                # Flutter 性能优化规则 (lib/**/*.*)
├── flutter-presentation-rules.mdc               # Flutter 展示层规则 (lib/features/**/presentation/**/*.*)
├── flutter-project-rules.mdc                    # Flutter 项目结构规则 (lib/**/*)
├── flutter-testing-rules.mdc                   # Flutter 测试规则 (test/**/*.*)
├── general-ai-assistant-instructions.mdc       # AI 助手通用指令 (*)
├── naming-conventions-rule.mdc                  # 命名规范规则 (**/*.{ts,tsx,js,jsx})
├── performance-optimization-rule.mdc            # 性能优化规则 (**/*.{ts,tsx,js,jsx})
├── react-and-typescript-general-rules.mdc      # React 和 TypeScript 通用规则 (**/*.{ts,tsx,js,jsx})
├── tech-stack-configuration.mdc                 # 技术栈配置 (*)
├── typescript-usage-rule.mdc                    # TypeScript 使用规则 (**/*.{ts,tsx})
└── ui-and-styling-rule.mdc                     # UI 和样式规则 (**/*.{ts,tsx,js,jsx})
```

## 规则说明

### Flutter 相关规则

| 文件名 | 描述 | 适用路径 |
|--------|------|----------|
| `flutter-core-rules.mdc` | 核心目录最佳实践 | `lib/core/**/*.*` |
| `flutter-feature-rules.mdc` | 功能模块架构规则 | `lib/features/**/*.*` |
| `flutter-general-best-practices.mdc` | 通用最佳实践 | `lib/**/*.*` |
| `flutter-performance-rules.mdc` | 性能优化指南 | `lib/**/*.*` |
| `flutter-presentation-rules.mdc` | 展示层规则 | `lib/features/**/presentation/**/*.*` |
| `flutter-project-rules.mdc` | 项目结构规范 | `lib/**/*` |
| `flutter-testing-rules.mdc` | 测试指南 | `test/**/*.*` |

### React/TypeScript 相关规则

| 文件名 | 描述 | 适用路径 |
|--------|------|----------|
| `naming-conventions-rule.mdc` | 命名约定 | `**/*.{ts,tsx,js,jsx}` |
| `performance-optimization-rule.mdc` | 性能优化 | `**/*.{ts,tsx,js,jsx}` |
| `react-and-typescript-general-rules.mdc` | 通用规则 | `**/*.{ts,tsx,js,jsx}` |
| `typescript-usage-rule.mdc` | TypeScript 使用 | `**/*.{ts,tsx}` |
| `ui-and-styling-rule.mdc` | UI 和样式 | `**/*.{ts,tsx,js,jsx}` |

### 通用规则

| 文件名 | 描述 | 适用路径 |
|--------|------|----------|
| `general-ai-assistant-instructions.mdc` | AI 助手指令 | `*` |
| `tech-stack-configuration.mdc` | 技术栈配置 | `*` |

## 在 Cursor 中使用

1. 克隆此仓库到本地
2. 将规则文件复制到 Cursor 的 rules 目录：
   - Windows: `C:\Users\<用户名>\.cursor\rules\`
   - macOS: `~/.cursor/rules/`
   - Linux: `~/.cursor/rules/`

## 添加新规则

1. 在此仓库中创建新的 `.mdc` 文件
2. 按照以下格式编写：

```markdown
---
description: 规则的简短描述
globs: 规则适用的文件路径模式
---
- 规则内容...
```

## 许可证

MIT License
