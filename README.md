# DevFlow - AI 驱动的智能 iOS 开发助手

> 让 AI 接管 iOS 开发中的重复劳动，专注于真正的创造。

[![Platform](https://img.shields.io/badge/platform-macOS%2014%2B-brightgreen)](https://developer.apple.com/macos/)
[![Swift](https://img.shields.io/badge/swift-6.0-orange)](https://swift.org)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

## 概述

DevFlow 是一款面向 iOS 开发者的 AI 驱动效率工具，深度集成大模型能力，覆盖从设计稿到代码、从本地化到发布的全链路开发工作流。

### 核心功能

| 模块 | 功能 | 依赖模型 |
|------|------|----------|
| Design2Code | Figma 设计稿截图 → SwiftUI 代码 | 多模态模型 |
| SmartLocalize | 一键多语言翻译 + 布局适配 | 文本模型 |
| AppStoreGen | 自动生成商店描述、截图、关键词 | 文本模型 |
| VoiceDebug | 语音播报调试日志和状态 | 语音合成 |
| CodeReview | Git diff 智能审查，检测 iOS 特有问题 | 推理模型 |

## 系统架构

```mermaid
graph TB
    subgraph 用户层
        A[Figma 设计稿]
        B[Xcode 项目]
        C[Git 仓库]
    end

    subgraph DevFlow 核心
        D[Design2Code 引擎]
        E[Localize 引擎]
        F[AppStore 引擎]
        G[VoiceDebug 引擎]
        H[CodeReview 引擎]
    end

    subgraph AI 层
        I[MiMo 多模态模型]
        J[MiMo 推理模型]
        K[MiMo 语音合成]
    end

    subgraph 输出层
        L[SwiftUI 代码]
        M[多语言文件]
        N[商店素材]
        O[语音播报]
        P[审查报告]
    end

    A --> D --> I --> L
    B --> E --> J --> M
    B --> F --> J --> N
    B --> G --> K --> O
    C --> H --> J --> P
```

## 技术栈

- **语言**: Swift 6
- **UI 框架**: SwiftUI
- **数据层**: SwiftData
- **响应式**: Combine
- **AI 接口**: MiMo API / Claude API / OpenAI API
- **最低系统**: macOS 14+

## 快速开始

```bash
git clone https://github.com/YOUR_USERNAME/DevFlow.git
cd DevFlow
open DevFlow.xcodeproj
```

在 Xcode 中配置 API Key 后即可运行。

## 开发路线图

- [x] 项目架构设计
- [x] Design2Code POC 验证
- [ ] MiMo API 集成
- [ ] SmartLocalize 模块开发
- [ ] AppStoreGen 模块开发
- [ ] VoiceDebug 模块开发
- [ ] CodeReview 模块开发
- [ ] Mac App Store 上架

## 为什么选择 MiMo

- **多模态能力**: MiMo V2.5 多模态模型可直接解析 UI 设计稿截图，生成高质量 SwiftUI 代码
- **成本优势**: 相比 Claude/GPT-4o，MiMo API 推理成本预计降低 50%+
- **语音合成**: MiMo 语音合成模型可实现自然的调试日志语音播报
- **中文优化**: 对中文技术文档、注释、本地化字符串的理解更精准

## 许可证

MIT License

## 联系方式

- 作者: [Jentle]
- 邮箱: [juntaozhi@163.com]
- 博客: []