# iOS App — App Store 发布规范

> Magic Elements 发布检查清单

---

## 项目信息

| 字段 | 值 |
|------|-----|
| App 名称 | `Magic Elements` |
| Bundle ID | `com.company.magicelements` |
| 版本号 | `1.0.0` |
| 构建号 | `1` |
| 版权 | `© 2026 Magic Elements` |
| App Store Connect Team | `待填入` |

---

## 输出文件目录结构

```
publish/magic-elements/
├── index.html              # 游戏介绍页（全英文）
├── privacy.html            # 隐私政策页（全英文）
├── PUBLISH_CHECKLIST.md    # 本清单
├── screenshots_65/         # iPhone 6.5寸 (1284×2778) — 5 张
│   ├── 01_menu.png
│   ├── 02_gameplay.png
│   ├── 03_paused.png
│   ├── 04_level_select.png
│   └── 05_level_clear.png
└── screenshots_55/         # iPhone 5.5寸 (1242×2208) — 5 张
    ├── 01_menu.png
    ├── 02_gameplay.png
    ├── 03_paused.png
    ├── 04_level_select.png
    └── 05_level_clear.png
```

---

## 1. Archive 构建

### 构建命令
```bash
cd /path/to/project
xcodebuild -project MagicElements.xcodeproj \
  -scheme MagicElements \
  -configuration Release \
  clean archive \
  -archivePath build/MagicElements.xcarchive
```

### Archive 检查清单
- [ ] `productName` = `MagicElements`（project.pbxproj）
- [ ] `PRODUCT_BUNDLE_IDENTIFIER` = `com.company.magicelements`
- [ ] `CFBundleDisplayName` = `Magic Elements`（Info.plist）
- [ ] App Icon 无 Alpha 通道（RGB 模式，非 RGBA）
- [ ] `ITSAppUsesNonExemptEncryption` = false（Info.plist）

---

## 2. 上传方式

### Transporter（推荐）
1. Mac App Store 下载 [Transporter](https://apps.apple.com/us/app/transporter/id1450874784)
2. 打开后拖入 `.xcarchive` 文件
3. 点击 Deliver

---

## 3. App Store Connect 填写规范

### 基本信息

| 字段 | 填写内容 |
|------|---------|
| App 名称 | `Magic Elements` |
| 副标题 | `Match-3 Puzzle Adventure` |
| 主语言 | `English` |
| Bundle ID | `com.company.magicelements` |
| 版本号 | `1.0.0` |
| 隐私政策 URL | `https://your-domain.com/privacy.html` |

### 关键词（100字符限制，逗号分隔无空格）
```
match3,puzzle,candy,swap,board,logic,casual,brain,mind,tile,merge,colorful
```
> 字符数：~80（含逗号）

### 推广文本（170字符）
```
Swap, match & pop your way through 50 colorful puzzle levels! A sweet match-3 adventure in a candy kingdom. Free, offline, no ads.
```

### 描述（4000字符）
```
Magic Elements is a delightful match-3 puzzle game set in a beautiful candy kingdom. Swap colorful tiles, create magical combos, and clear challenging objectives across 50 unique levels!

★ CLASSIC MATCH-3 GAMEPLAY
Swap adjacent tiles to create rows of 3 or more matching pieces. Simple to learn, endlessly satisfying to play. Every match brings you closer to clearing each level's objectives.

★ 50 UNIQUE LEVELS
Progressively challenging puzzles with different goals and time limits. From gentle introductions to brain-teasing challenges — there's always a new level to conquer.

★ STAR RATING SYSTEM
Earn up to 3 stars per level based on your score. Replay levels to improve your performance and achieve perfect ratings across all 50 stages.

★ CANDY KINGDOM THEME
Explore a whimsical world filled with candy castles, pastel landscapes, and charming details. A visual feast that makes every level a delight to play.

★ SCORE & TIME CHALLENGE
Beat the clock and chase high scores. Each level tests both your puzzle-solving skills and your ability to think quickly under pressure.

★ 100% FREE — NO ADS
No in-app purchases. No advertisements. No login required. No data collection. Play anytime, anywhere — completely offline.

Whether you're a casual player looking for a relaxing puzzle game or a seasoned match-3 veteran seeking a new challenge, Magic Elements offers a sweet experience for everyone. Download now and start your candy kingdom adventure!
```

### 版权
```
© 2026 Magic Elements
```

### 审核备注
```
This is a single-player puzzle game with no login, no ads, no in-app purchases, and no data collection. All 50 levels are available offline.
```

---

## 4. 加密文稿（第1页）

| 字段 | 选择 |
|------|------|
| 你的 App 是否使用加密？ | **否** |

---

## 5. 截图规格

### 必填尺寸

| 类型 | 尺寸 | 文件夹 |
|------|------|--------|
| iPhone 6.5寸 | **1284×2778 px** | `screenshots_65/` |
| iPhone 5.5寸 | **1242×2208 px** | `screenshots_55/` |

### 截图内容（5 张）

| 编号 | 文件名 | 说明 |
|------|--------|------|
| 01 | `01_menu.png` | 主菜单 — 糖果城堡背景，Play/Level/Settings 按钮 |
| 02 | `02_gameplay.png` | 核心玩法 — 三消棋盘，展示分数和步数 |
| 03 | `03_paused.png` | 暂停界面 — Resume/Restart/Quit 选项 |
| 04 | `04_level_select.png` | 关卡选择 — 50关的关卡选择界面，分页浏览 |
| 05 | `05_level_clear.png` | 过关画面 — "Level Clear!" 得分和星级展示 |

---

## 6. App 预览视频（可选）

本游戏暂无 App 预览视频。

---

## 7. 隐私政策页面 (privacy.html)

- [ ] `privacy.html` 已生成并部署到 `https://your-domain.com/privacy.html`
- [ ] 声明"不收集、不存储、不传输任何个人信息"
- [ ] 声明不含广告 SDK、分析工具等第三方集成
- [ ] 声明适合所有年龄用户
- [ ] 声明游戏数据仅存储在设备本地

---

## 8. 游戏介绍页面 (index.html)

- [ ] `index.html` 已生成，全英文
- [ ] 引用 `screenshots_65/` 目录下的截图
- [ ] 包含游戏描述、功能特性

---

## 9. 提交流程

- [ ] 准备输出文件目录（截图 + index.html + privacy.html）
- [ ] 执行 Archive 构建并验证检查清单
- [ ] 通过 Transporter 上传 `.xcarchive`
- [ ] 登录 App Store Connect 创建 App
- [ ] 填写基本信息（名称、Bundle ID、关键词、描述等）
- [ ] 上传截图（6.5寸 + 5.5寸，各 5 张）
- [ ] 填写加密文稿（选"否"）
- [ ] 填写隐私政策 URL
- [ ] 提交审核

---

## 10. 快速复制汇总

| 字段 | 内容 |
|------|------|
| **App 名称** | `Magic Elements` |
| **副标题** | `Match-3 Puzzle Adventure` |
| **Bundle ID** | `com.company.magicelements` |
| **版本号** | `1.0.0` |
| **版权** | `© 2026 Magic Elements` |
| **关键词** | `match3,puzzle,candy,swap,board,logic,casual,brain,mind,tile,merge,colorful` |
| **推广文本** | `Swap, match & pop your way through 50 colorful puzzle levels! A sweet match-3 adventure in a candy kingdom. Free, offline, no ads.` |
| **隐私政策** | `https://your-domain.com/privacy.html` |
| **加密** | 否 |
| **审核备注** | `This is a single-player puzzle game with no login, no ads, no in-app purchases, and no data collection.` |

---

## 11. 描述全文（直接复制用）

```
Magic Elements is a delightful match-3 puzzle game set in a beautiful candy kingdom. Swap colorful tiles, create magical combos, and clear challenging objectives across 50 unique levels!

★ CLASSIC MATCH-3 GAMEPLAY
Swap adjacent tiles to create rows of 3 or more matching pieces. Simple to learn, endlessly satisfying to play. Every match brings you closer to clearing each level's objectives.

★ 50 UNIQUE LEVELS
Progressively challenging puzzles with different goals and time limits. From gentle introductions to brain-teasing challenges — there's always a new level to conquer.

★ STAR RATING SYSTEM
Earn up to 3 stars per level based on your score. Replay levels to improve your performance and achieve perfect ratings across all 50 stages.

★ CANDY KINGDOM THEME
Explore a whimsical world filled with candy castles, pastel landscapes, and charming details. A visual feast that makes every level a delight to play.

★ SCORE & TIME CHALLENGE
Beat the clock and chase high scores. Each level tests both your puzzle-solving skills and your ability to think quickly under pressure.

★ 100% FREE — NO ADS
No in-app purchases. No advertisements. No login required. No data collection. Play anytime, anywhere — completely offline.

Whether you're a casual player looking for a relaxing puzzle game or a seasoned match-3 veteran seeking a new challenge, Magic Elements offers a sweet experience for everyone. Download now and start your candy kingdom adventure!
```
