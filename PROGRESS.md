# PlumeDrop 项目进度追踪

> 深度 Windows 桌面助手 · AI 驱动的下一代体验

## 📌 项目愿景

PlumeDrop 是一款基于 AI 的 Windows 深度桌面助手，目标是成为用户的"数字第二大脑"：

- **核心定位**: 不是剪切板工具，而是深度电脑管家
- **差异化**: AI 原生 + 炫酷动画 + 社交属性
- **致敬**: OpenClaw 进阶版，融合猫羽雫特质
- **愿景**: 让 AI 成为每日陪伴的生活伙伴

## 🎯 功能规划

### Phase 1: 核心框架 (MVP)
- [x] 项目架构搭建 (Avalonia UI)
- [ ] 迁移 FluentClip 核心业务逻辑
- [ ] 基础 UI 框架 (窗口、主题、导航)
- [ ] 剪切板历史管理
- [ ] AI 对话界面

### Phase 2: AI 能力集成
- [ ] MCP 连接 (图片理解 + 网络搜索)
- [ ] TTS 语音合成 (`speech-2.8-hd`)
- [ ] 图片生成 (`image-01`)
- [ ] 音乐生成 (`music-2.5`)
- [ ] Web Search 集成

### Phase 3: 创新功能
- [ ] 每日电台节目 (晨间/夜间)
  - [ ] AI 生成播报稿
  - [ ] TTS 语音播报
  - [ ] 背景音乐生成
  - [ ] 定时任务调度
- [ ] AI 社交网络 (远期)
  - [ ] AI Persona 系统
  - [ ] AI 朋友圈动态
  - [ ] 点赞/评论互动

### Phase 4: 体验打磨
- [ ] 动画效果系统
- [ ] 自定义主题
- [ ] MSI 打包分发

## 🛠️ 技术栈

| 层级 | 技术 | 说明 |
|-----|------|------|
| UI 框架 | Avalonia UI 11.3 | 跨平台 .NET UI |
| 动画引擎 | Skia + 内置过渡 | 游戏级渲染 |
| 核心逻辑 | .NET 9 | 跨平台运行时 |
| AI 集成 | MiniMax API | Token Plan |
| MCP | stdio JSON-RPC | 工具调用 |
| 打包 | WiX Toolset | MSI 安装包 |

## 📁 项目结构

```
PlumeDrop/
├── PlumeDrop.sln
├── PlumeDrop.Core/                    # 核心业务逻辑
│   ├── Models/
│   ├── Services/
│   └── ViewModels/
├── PlumeDrop.Desktop/                  # Avalonia UI
│   ├── Views/
│   ├── Controls/
│   ├── Themes/
│   └── Assets/
└── PROGRESS.md
```

## ✅ 已验证可用 (从 FluentClip 移植)

| 功能 | 模型 | 端点 | 状态 |
|-----|------|------|------|
| TTS | `speech-2.8-hd` | `/v1/t2a_v2` | ✅ |
| 图片生成 | `image-01` | `/v1/image_generation` | ✅ |
| 音乐生成 | `music-2.5` | `/v1/music_generation` | ✅ |
| 网络搜索 | MCP web_search | - | ✅ |
| 图片理解 | MCP understand_image | - | ✅ |

## 🐛 问题与解决方案

| 日期 | 问题 | 解决方案 |
|-----|------|--------|
| 2026-03-27 | 音乐生成失败 | 使用 `music-2.5` 而非 `music-01/music-2.0` |
| 2026-03-27 | TTS API 404 | 使用 `/v1/t2a_v2` 而非 `/v1/text_to_speech` |
| 2026-03-27 | API 认证失败 | 添加 `MM-API-Source: Minimax-MCP` header |

## 📅 里程碑

- [ ] **M1**: 可运行的 Avalonia Shell (1-2天)
- [ ] **M2**: 剪切板 + AI 对话 MVP (3-4天)
- [ ] **M3**: 完整 AI 功能集成 (2-3天)
- [ ] **M4**: 每日电台功能 (3-4天)
- [ ] **M5**: 动画效果打磨 (2-3天)
- [ ] **M6**: MSI 发布 (1天)

---

*最后更新: 2026-03-27*
