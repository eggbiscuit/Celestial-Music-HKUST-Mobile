# 28星宿天体音乐生成器 - 移动版 🌟🎵

[![GitHub stars](https://img.shields.io/github/stars/eggbiscuit/Celestial-Music-HKUST-Mobile?style=social)](https://github.com/eggbiscuit/Celestial-Music-HKUST-Mobile/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/eggbiscuit/Celestial-Music-HKUST-Mobile?style=social)](https://github.com/eggbiscuit/Celestial-Music-HKUST-Mobile/network)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Python](https://img.shields.io/badge/Python-3.8+-brightgreen.svg)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104+-green.svg)](https://fastapi.tiangolo.com)

基于传统中国天文学（二十八星宿、十二星次、二十四节气）和现代AI音乐生成的移动端H5应用，将古代天文智慧与现代技术完美融合。

## 🌌 项目简介

**28星宿天体音乐生成器（移动版）**是一个移动优先的跨学科项目，它：

- 🏛️ **传承古典文化**：基于中国传统天文学体系（28星宿、12星次、24节气）
- ☀️ **精确天文计算**：基于太阳黄经计算星次、节气和星宿位置
- 📅 **农历时辰系统**：完整支持天干地支、农历日期、十二时辰
- 🧠 **融合现代AI**：利用先进的音乐生成算法
- 🎵 **节气音乐生成**：根据二十四节气特性生成独特音乐
- 📱 **移动端优化**：完整的H5移动端体验，适配iOS/Android

## ✨ 核心功能

### 🧭 罗盘式时间选择
- **传统罗盘设计**：结合中国传统罗盘美学的时间选择界面
- **公历农历双历**：自动转换公历与农历日期
- **天干地支显示**：完整的农历年月日格式（如：甲辰年腊月初八）
- **十二时辰支持**：传统时辰系统（子時、丑時、寅時...）
- **时间范围**：支持1950-2050年间任意时刻

### ☀️ 太阳黄经计算
- **精确天文计算**：使用Astropy计算太阳在黄道上的精确位置
- **实时位置追踪**：基于用户选择的时间和地理位置
- **黄经度数显示**：显示太阳黄经的精确度数（0-360°）

### 🌟 十二星次系统
基于太阳黄经匹配中国传统十二星次：
- **玄枵**（300-330°）：小寒/大寒，女、虚、危宿
- **娵訾**（330-360°）：立春/雨水，室、壁宿
- **降娄**（0-30°）：惊蛰/春分，奎、娄宿
- **大梁**（30-60°）：清明/谷雨，胃、昴、毕宿
- **实沈**（60-90°）：立夏/小满，觜、参宿
- **鹑首**（90-120°）：芒种/夏至，井、鬼宿
- **鹑火**（120-150°）：小暑/大暑，柳、星、张宿
- **鹑尾**（150-180°）：立秋/处暑，翼、轸宿
- **寿星**（180-210°）：白露/秋分，角、亢宿
- **大火**（210-240°）：寒露/霜降，氐、房、心宿
- **析木**（240-270°）：立冬/小雪，尾、箕宿
- **星纪**（270-300°）：冬至/大雪，斗、牛宿

### 🌱 二十四节气精确定位
- **天文级精度**：基于太阳黄经15°间隔精确计算
- **描述性输出**：如"春分后期"、"接近清明"等
- **节气音乐映射**：每个节气对应独特的音乐风格和氛围

### 🎼 节气音乐生成
根据节气特性生成音乐：
- 🌸 **春季节气**：明亮、流动、新生（立春、雨水、惊蛰、春分、清明、谷雨）
- ☀️ **夏季节气**：热烈、激情、繁盛（立夏、小满、芒种、夏至、小暑、大暑）
- 🍂 **秋季节气**：清爽、成熟、收获（立秋、处暑、白露、秋分、寒露、霜降）
- ❄️ **冬季节气**：宁静、深沉、内敛（立冬、小雪、大雪、冬至、小寒、大寒）

### 📱 完整移动端流程

#### 1. 时间选择页面 (`compass-selector-mobile.html`)
- 罗盘式交互界面
- 公历日期选择
- 自动计算农历和天干地支
- 时辰选择（子时-亥时）

#### 2. 音乐生成页面 (`generation-loading-mobile.html`)
- 星空背景动画
- 液态金色blob加载动画
- 实时显示生成状态
- 失败重试功能

#### 3. 音乐播放页面 (`music-player-mobile.html`)
- Stellarium星空背景
- 黑胶唱片旋转动画
- 弧形进度条设计
- 日期信息：公历・农历格式（如：2025年1月7日・甲辰年腊月初八）
- 节气标签显示

#### 4. 保存下载页面 (`save-mobile.html`)
- 详细天文数据展示：
  - 太阳星次（十二星次之一）
  - 对应节气（二十四节气）
  - 太阳黄经（精确度数）
  - 对应星宿（二十八星宿）
  - 太阳黄道（西方星座）
- 音频下载功能
- 农历时辰显示

#### 5. 分享预览页面 (`share-mobile.html`)
- 纯农历格式显示（如：甲申年・五月初一）
- 节气标题
- 星空背景预览
- 多平台分享支持：
  - 微信、Instagram、WhatsApp
  - Telegram、Messenger、Twitter
  - iMessage、系统分享

### 🌍 天文数据可视化
- **Stellarium集成**：真实的天文软件渲染星空
- **28星宿星图**：完整的二十八星宿分布
- **黄道可视化**：太阳在黄道上的位置
- **西方星座对照**：同时显示中国星次和西方星座

## 🚀 技术栈

### 后端技术
- **FastAPI 0.104.1**: 高性能Python Web框架
- **Astropy 5.3.4**: 专业天文计算库（太阳位置、黄经计算）
- **zhdate**: 农历公历转换、天干地支计算
- **Pydantic**: 数据验证和序列化
- **Requests 2.31.0**: 外部音乐API调用

### 前端技术
- **HTML5**: 语义化标签，移动端优化
- **CSS3**:
  - Flexbox/Grid布局
  - CSS动画（旋转、脉动、渐变）
  - Backdrop blur毛玻璃效果
  - 响应式设计
- **Vanilla JavaScript ES6+**:
  - 无框架依赖
  - SessionStorage数据持久化
  - Canvas绘图
  - SVG动画
- **Stellarium Web Engine**: 天文可视化

### 核心算法
- **太阳黄经计算**: 基于Astropy的geocentrictrueecliptic坐标系
- **十二星次匹配**: 黄经区间映射算法（处理0°/360°边界）
- **节气精确定位**: 基于24节气标准黄经（15°间隔）
- **农历转换**: zhdate库实现公历↔农历双向转换
- **时辰计算**: 24小时制转十二时辰映射
- **音乐生成**: 外部AI音乐API集成

## 📦 安装指南

### 环境要求
- Python 3.8+
- 现代浏览器（支持ES6+、Canvas、SVG）

### 快速开始

1. **克隆项目**
```bash
git clone https://github.com/eggbiscuit/Celestial-Music-HKUST-Mobile.git
cd Celestial-Music-HKUST-Mobile
```

2. **安装依赖**
```bash
pip install -r requirements.txt
```

3. **启动服务**
```bash
uvicorn backend_app:app --reload --host 0.0.0.0 --port 8000
```

4. **访问应用**
- 本地访问：`http://localhost:8000/static/compass-selector-mobile.html`
- 移动端访问：使用手机浏览器访问局域网IP

5. **API文档**
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

## 📖 使用指南

### 完整使用流程

#### 第一步：选择时间 🧭
1. 打开罗盘时间选择器
2. 滑动选择年、月、日
3. 选择具体时辰（或24小时制时间）
4. 系统自动计算农历日期和天干地支
5. 点击"生成音乐"

#### 第二步：等待生成 ⏳
1. 观看星空背景和金色blob加载动画
2. 系统调用音乐生成API
3. 轮询生成状态（最多5分钟）
4. 生成完成后显示"进入星空"按钮
5. 如果失败，点击"重新生成"

#### 第三步：播放音乐 🎵
1. 查看完整日期信息（公历・农历格式）
2. 点击播放按钮欣赏节气音乐
3. 黑胶唱片旋转动画配合音乐播放
4. 弧形进度条显示播放进度
5. 可下载或分享音乐

#### 第四步：查看详情 📊
1. 点击下载按钮进入保存页面
2. 查看详细天文数据：
   - 太阳星次（如：析木星次）
   - 对应节气（如：小雪后期）
   - 太阳黄经（如：247.49°）
   - 对应星宿（如：尾・箕宿）
   - 太阳黄道（如：Sagittarius）
3. 下载音频文件（自动命名）

#### 第五步：分享作品 📤
1. 点击分享按钮
2. 预览分享卡片（纯农历格式）
3. 选择分享平台：
   - 社交媒体（微信、Instagram、WhatsApp等）
   - 即时通讯（Telegram、Messenger等）
   - 系统分享（iMessage、更多选项）

## 🔬 科学原理

### 天文计算核心

#### 1. 太阳位置计算
```python
# 使用Astropy计算太阳黄经
time = Time(timestamp, format='iso', scale='utc')
location = EarthLocation(lat=latitude*u.deg, lon=longitude*u.deg)
sun = get_sun(time)
ecliptic_longitude = sun.geocentrictrueecliptic.lon.degree % 360
```

关键点：
- 使用**地心坐标系**（geocentric）而非日心坐标系
- 使用**真黄道**（true ecliptic）坐标
- 考虑观测者的地理位置
- 输出范围：0-360度

#### 2. 十二星次匹配算法
```python
def match_zodiac_sign_interval(longitude):
    lon = float(longitude) % 360

    for sign_name, sign_data in TWELVE_ZODIAC_SIGNS.items():
        start, end = sign_data["start"], sign_data["end"]

        # 处理跨0度的情况（如娵訾 330-360度）
        if start > end:
            if lon >= start or lon < end:
                return sign_name, sign_data
        else:
            if start <= lon < end:
                return sign_name, sign_data
```

#### 3. 节气精确定位
24节气基于太阳黄经的固定值（每15度一个节气）：
- 春分: 0°, 清明: 15°, 谷雨: 30°
- 立夏: 45°, 小满: 60°, 芒种: 75°
- 夏至: 90°, 小暑: 105°, 大暑: 120°
- ... (共24个)

系统计算当前黄经与最近节气的距离，输出描述性结果。

### 传统文化体系

#### 28星宿系统
中国古代天文学将黄道和天赤道附近的星空分为28个区域：

**东方青龙七宿**：角、亢、氐、房、心、尾、箕
**北方玄武七宿**：斗、牛、女、虚、危、室、壁
**西方白虎七宿**：奎、娄、胃、昴、毕、觜、参
**南方朱雀七宿**：井、鬼、柳、星、张、翼、轸

#### 十二星次系统
将黄道360度分为12个不等分区段，每个星次：
- 对应特定的黄经范围
- 包含2个节气
- 关联若干星宿
- 具有独特的文化象征意义

#### 农历与时辰
- **天干地支纪年**：60年一循环（如：甲辰年）
- **农历月份**：正、二、三...冬、腊月
- **农历日期**：初一、初二...廿九、三十
- **十二时辰**：子、丑、寅、卯、辰、巳、午、未、申、酉、戌、亥

### 音乐生成理论

每个节气对应独特的音乐特征：

**春季节气**
- 立春: bright, energetic, new beginnings
- 雨水: gentle, flowing, refreshing
- 惊蛰: awakening, thunderous, dynamic
- 春分: balanced, harmonious, peaceful
- 清明: clear, serene, contemplative
- 谷雨: nurturing, growth, organic

**夏季节气**
- 立夏: warm, passionate, vibrant
- 小满: abundant, flourishing, rich
- 芒种: busy, productive, rhythmic
- 夏至: intense, powerful, climactic
- 小暑: warm, comfortable, gentle
- 大暑: hot, intense, fiery

**秋季节气**
- 立秋: cooling, transitional, nostalgic
- 处暑: relieving, peaceful, settling
- 白露: crystalline, pure, delicate
- 秋分: balanced, reflective, mature
- 寒露: cool, crisp, clear
- 霜降: chilly, preparing, anticipatory

**冬季节气**
- 立冬: quiet, introspective, still
- 小雪: gentle, soft, ethereal
- 大雪: heavy, profound, deep
- 冬至: minimal, essential, turning point
- 小寒: cold, stark, enduring
- 大寒: frozen, crystalline, waiting

## 📊 API文档

### 主要端点

#### 1. 音乐生成 API

```http
POST /api/generate_music
Content-Type: application/json

{
  "date": "2025-01-07T14:30:00",
  "is_lunar": false,
  "duration": 45,
  "lat": 22.3193,
  "lon": 114.1694
}
```

**响应数据结构**:
```json
{
  "success": true,
  "timestamp": "2025-01-07T14:30:00+00:00",
  "date_info": {
    "solar_year": 2025,
    "solar_month": 1,
    "solar_day": 7,
    "solar_formatted": "2025年1月7日",
    "lunar": {
      "year": 2024,
      "month": 12,
      "day": 8,
      "gz_year": "甲辰",
      "formatted": "甲辰年腊月初八"
    },
    "combined_formatted": "2025年1月7日・甲辰年腊月初八"
  },
  "astronomy": {
    "zodiac_sign": "星纪",
    "solar_term": "小寒后期",
    "sun_ecliptic_longitude": 286.23,
    "mansions_in_zodiac": ["斗", "牛"],
    "western_constellation": "Capricorn",
    "western_constellation_zh": "摩羯座"
  },
  "music": {
    "task_id": "abc123...",
    "download_url": "https://...",
    "original_url": "https://...",
    "pdf_download_url": "https://..."
  },
  "music_prompt": "Traditional Chinese music inspired by 小寒后期 solar term...",
  "parameters": {
    "prompt": "...",
    "duration": 45
  },
  // Top-level convenience fields
  "zodiac_sign": "星纪",
  "solar_term": "小寒后期",
  "sun_ecliptic_lon": 286.23,
  "mansions_in_zodiac": ["斗", "牛"],
  "western_constellation": "Capricorn",
  "music_url": "https://..."
}
```

#### 2. 音乐状态查询 API

```http
GET /api/music/status/{task_id}
```

**响应示例**:
```json
{
  "success": true,
  "status": "completed",
  "download_url": "https://...",
  "original_url": "https://...",
  "pdf_download_url": "https://..."
}
```

状态值：
- `processing`: 生成中
- `completed`: 已完成
- `failed`: 失败
- `error`: 错误

#### 3. 天文计算 API

```http
POST /api/astronomy/calculate
Content-Type: application/json

{
  "time_data": {
    "year": 2025,
    "month": 1,
    "day": 7,
    "hour": 14,
    "is_lunar": false
  },
  "location_data": {
    "latitude": 22.3193,
    "longitude": 114.1694,
    "address": "香港"
  }
}
```

### 前端数据流

```
用户选择时间
    ↓
sessionStorage.setItem('selectedTime', {...})
    ↓
导航到 generation-loading-mobile.html
    ↓
POST /api/generate_music
    ↓
轮询 GET /api/music/status/{task_id}
    ↓
sessionStorage.setItem('musicData', {...})
    ↓
导航到 music-player-mobile.html
    ↓
从 sessionStorage 读取数据
    ↓
显示日期、节气、播放音乐
```

## 📁 项目结构

```
Celestial-Music-HKUST-Mobile/
├── backend_app.py                    # FastAPI主应用
├── modules/
│   ├── __init__.py
│   ├── astronomy.py                  # 天文计算（太阳位置、星次、节气、农历）
│   ├── wuxing.py                     # 五行理论映射
│   ├── mapping.py                    # 音乐参数映射
│   └── generation.py                 # 音乐生成API调用
├── static/
│   ├── compass-selector-mobile.html  # 罗盘时间选择器
│   ├── generation-loading-mobile.html # 音乐生成加载页
│   ├── music-player-mobile.html      # 音乐播放器
│   ├── save-mobile.html              # 保存下载页
│   ├── share-mobile.html             # 分享预览页
│   ├── stellarium_web_engine.html    # Stellarium星空背景
│   └── assets/                       # 图片资源
│       ├── changpian.png             # 黑胶唱片
│       ├── cj2.png                   # 星空背景
│       ├── wechat.png                # 微信图标
│       ├── whatsapp.png              # WhatsApp图标
│       └── messages.png              # iMessage图标
├── requirements.txt                  # Python依赖                   
└── README.md                         # 本文件
```

## 🎨 设计特色

### 移动端优化
- **触摸优化**: 所有交互元素适配手指触摸
- **响应式布局**: 适配各种屏幕尺寸（iPhone SE到iPad）
- **性能优化**:
  - Canvas离屏渲染
  - 节流/防抖处理
  - 懒加载
- **视觉反馈**:
  - 触摸高亮效果
  - 振动反馈（navigator.vibrate）
  - 加载动画

### 视觉设计
- **中国传统美学**: 金色渐变、毛玻璃效果、水墨风格
- **现代扁平化**: 简洁图标、清晰层级、留白设计
- **动画效果**:
  - 黑胶唱片旋转（CSS animation）
  - 金色blob脉动（SVG + CSS）
  - 弧形进度条（SVG stroke-dashoffset）
  - 星空闪烁（CSS keyframes）

### 用户体验
- **无缝衔接**: 页面间平滑过渡，数据通过sessionStorage传递
- **状态保持**: 刷新页面不丢失数据
- **错误处理**: 友好的错误提示和重试机制
- **分享优化**: 支持主流社交平台和即时通讯工具

## 🔧 开发指南

### 本地开发

1. **启动后端**
```bash
uvicorn backend_app:app --reload --host 0.0.0.0 --port 8000
```

2. **访问前端**
```bash
# 直接在浏览器打开
open http://localhost:8000/static/compass-selector-mobile.html
```

3. **查看日志**
```bash
# 后端日志会显示：
# 🚀 启动音乐生成 API...
# ☀️ 太阳黄经计算成功: 286.23°
# 🌱 精确节气匹配: 286.23° → 小寒后期
# 🎵 音乐生成成功
```

### 调试技巧

**Chrome DevTools Mobile Mode**
1. 打开开发者工具（F12）
2. 点击设备工具栏图标（Ctrl+Shift+M）
3. 选择设备型号（推荐iPhone 12 Pro）
4. 刷新页面测试移动端表现

**SessionStorage调试**
```javascript
// 在Console查看存储的数据
console.log(JSON.parse(sessionStorage.getItem('selectedTime')));
console.log(JSON.parse(sessionStorage.getItem('musicData')));

// 清空数据重新测试
sessionStorage.clear();
```

**API测试**
```bash
# 使用curl测试API
curl -X POST "http://localhost:8000/api/generate_music" \
  -H "Content-Type: application/json" \
  -d '{
    "date": "2025-01-07T14:30:00",
    "is_lunar": false,
    "duration": 45,
    "lat": 22.3193,
    "lon": 114.1694
  }'
```

### 常见问题

**Q: 音乐生成失败怎么办？**
A:
1. 检查外部音乐API是否可用（https://yue-inst.ngrok.app）
2. 查看后端日志确认错误原因
3. 点击"重新生成"按钮重试
4. 如果持续失败，可能需要更换API或降低时长

**Q: 农历日期不正确？**
A:
1. 确认zhdate库版本是否最新
2. 检查公历日期是否在支持范围内（1901-2100）
3. 查看后端日志确认转换过程

**Q: Stellarium背景不显示？**
A:
1. 检查stellarium_web_engine.html文件是否存在
2. 确认浏览器支持iframe和WebGL
3. 查看浏览器Console是否有跨域错误

**Q: 移动端布局错位？**
A:
1. 检查viewport meta标签设置
2. 确认CSS单位使用vw/vh而非固定px
3. 测试不同屏幕尺寸的响应式表现

## 🤝 贡献指南

我们欢迎各种形式的贡献！

### 如何贡献
1. Fork 这个项目
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开一个 Pull Request

### 贡献领域
- 🐛 Bug修复和性能优化
- ✨ 新功能开发（如：更多分享平台、音乐风格）
- 📚 文档完善
- 🎨 UI/UX改进（动画、交互、视觉）
- 🧪 测试覆盖
- 🌍 国际化支持（英文版、繁体中文版）
- ♿ 无障碍优化（ARIA标签、语音提示）

### 代码规范
- Python: 遵循PEP 8规范
- JavaScript: 使用ES6+语法，避免var
- CSS: 使用语义化命名，模块化组织
- 提交信息: 使用emoji前缀（🐛 bugfix, ✨ feature, 📝 docs等）

## 📝 开发路线图

### v2.0 (已完成) ✅
- [x] 移动端H5完整实现
- [x] 农历系统集成
- [x] 十二时辰支持
- [x] 分享功能多平台支持
- [x] 音乐生成失败重试
- [x] Stellarium星空背景
- [x] 西方星座对照

### v2.1 (计划中)
- [ ] PWA支持（离线使用、安装到桌面）
- [ ] 音乐历史记录
- [ ] 用户收藏功能
- [ ] 社交分享优化（生成分享图片）
- [ ] 多语言支持（English, 繁體中文）

### v3.0 (远期规划)
- [ ] 用户账号系统
- [ ] 云端保存音乐作品
- [ ] 社区分享平台
- [ ] 实时音乐评论
- [ ] AR天文可视化
- [ ] 智能推荐算法

## 🏆 致谢

### 技术支持
- [Astropy](https://www.astropy.org/) - 专业天文计算库
- [FastAPI](https://fastapi.tiangolo.com/) - 高性能Web框架
- [zhdate](https://github.com/CutePandaSh/zhdate) - 农历转换库
- [Stellarium](https://stellarium-web.org/) - 开源天文软件

### 外部服务
- 音乐生成API: https://yue-inst.ngrok.app

### 文化顾问
- 中国传统天文学研究团队
- 二十四节气文化传承专家
- 传统历法研究者

### 特别感谢
感谢所有为传统文化与现代技术融合做出贡献的开发者和研究者。

## 📄 许可证

本项目基于 [MIT License](LICENSE) 开源协议。

## 📞 联系我们

- **项目主页**: [GitHub](https://github.com/eggbiscuit/Celestial-Music-HKUST-Mobile)
- **问题反馈**: [Issues](https://github.com/eggbiscuit/Celestial-Music-HKUST-Mobile/issues)
- **讨论交流**: [Discussions](https://github.com/eggbiscuit/Celestial-Music-HKUST-Mobile/discussions)

---

<div align="center">

**让古老的天文智慧奏响现代的乐章** 🌟

*基于太阳黄经的精确计算，传承二十八星宿、十二星次、二十四节气的千年文化*

如果这个项目对您有帮助，请给我们一个 ⭐️ Star！

</div>
