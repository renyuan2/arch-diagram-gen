# arch-diagram-gen

根据对话上下文或用户提供的功能清单和配色主题，自动生成带多层嵌套结构的 SVG 分层架构图。

## 功能特点

- **参数驱动**：接受功能清单（层级+模块+子模块）和配色主题作为输入参数
- **二级嵌套**：支持业务服务层、数据存储层的二级嵌套结构
- **配色主题**：蓝色深浅、多彩、自定义三种配色模式
- **Dark/Light 双主题**：自动适配 IDE 主题
- **左侧层级标签**：层级名称统一放在左侧 sidebar，仅中文
- **SVG 内联渲染**：通过 WorkBuddy Visualizer 直接在对话中渲染

## 使用方式

在 WorkBuddy 对话中输入触发词（如"架构图"、"画架构"、"生成架构图"）即可激活技能。

也可直接提供功能清单和配色主题：

```
画一个IBMS架构图，业务服务层包含通行管理(门禁/访客/停车/通道闸)...
配色主题：蓝色深浅
```

## 安装方式

### 方式一：本地导入

1. 下载 `arch-diagram-gen.zip`
2. 在 WorkBuddy 中进入技能管理 → 导入 → 选择 zip 文件

### 方式二：GitHub URL 导入

1. 在 WorkBuddy 技能管理中选择「通过 URL 导入」
2. 输入本仓库地址

### 方式三：手动安装

将 `SKILL.md` 和 `references/` 目录复制到 `~/.workbuddy/skills/arch-diagram-gen/`

## 文件结构

```
arch-diagram-gen/
├── SKILL.md                          # 核心技能说明（触发规则、工作流、SVG 设计规范）
└── references/
    └── architecture_patterns.md      # 功能清单格式、配色主题定义、布局算法、SVG 模板
```

## License

MIT
