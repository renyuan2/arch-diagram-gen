# 架构图生成参考手册

本文档定义了多层嵌套分层架构图的完整 SVG 模板、布局算法、配色主题规范、功能清单输入格式和组件分类关键词表。

---

## 1. 功能清单输入格式

### 标准格式

功能清单用以下格式描述，每一层包含模块列表，模块可选包含子模块列表实现二级嵌套：

```yaml
功能清单:
  - 层名: 前端展示层
    模块列表:
      - Web Dashboard
      - Mobile App
      - 3D 可视化
      - 数据大屏
      - 运维后台

  - 层名: 业务服务层
    模块列表:
      - 模块名: 通行管理
        子模块列表: [门禁管理, 访客管理, 停车管理, 通道闸管理]
      - 模块名: 安防管理
        子模块列表: [视频监控, 入侵检测, 巡更管理, 周界防护]
      - 模块名: 品质管理
        子模块列表: [环境监测, 保洁管理, 绿化管理, 投诉处理]
      - 模块名: 能源管理
        子模块列表: [能耗监测, 电费分析, 水费分析, 碳排放管理]
      - 模块名: 设施管理
        子模块列表: [设备台账, 维保管理, 巡检管理, 备件管理]
      - 模块名: 空间管理
        子模块列表: [租赁管理, 会议室管理, 工位管理, 空间规划]
      - 模块名: 资产管理
        子模块列表: [资产登记, 资产盘点, 折旧计算, 资产处置]
      - 模块名: 消防管理
        子模块列表: [火灾报警, 消防联动, 烟感监测, 应急预案]

  - 层名: 中间件层
    模块列表:
      - Redis
      - Kafka
      - MQTT Broker
      - Nacos
      - RabbitMQ

  - 层名: 数据存储层
    模块列表:
      - 模块名: 关系型数据库
        子模块列表: [MySQL, PostgreSQL]
      - 模块名: 时序数据库
        子模块列表: [InfluxDB, TDengine]
      - 模块名: 文档数据库
        子模块列表: [MongoDB, Elasticsearch]
      - 模块名: 缓存数据库
        子模块列表: [Redis, Memcached]
      - 模块名: 对象存储
        子模块列表: [MinIO, Ceph]

  - 层名: 接入网关层
    模块列表:
      - BACnet网关
      - Modbus网关
      - OPC UA网关
      - MQTT网关
      - RTSP网关
      - SNMP网关

  - 层名: 弱电子系统
    模块列表:
      - BAS自控
      - 门禁系统
      - CCTV监控
      - 消防系统
      - 停车系统
      - 照明系统
      - 电梯系统
      - 空调系统
```

### 自然语言解析

用户可能在对话中用自然语言描述功能清单，例如：

> "业务服务层包含通行管理（门禁、访客、停车、通道闸）、安防管理（视频监控、入侵检测、巡更、周界）..."

解析规则：
- 遇到"包含"、"有"、"包括"等词后的括号内容 → 子模块列表，逗号/顿号分隔
- 层级关键词（前端、服务、中间件、存储、网关、子系统）→ 触发层级归类

---

## 2. 配色主题定义

### 蓝色深浅主题 (blue-gradient)

全图统一使用单一蓝色色系，通过不同透明度和亮度档位区分层级和模块。

#### Dark Theme 色档位表

| 档位名 | hex 值 | 用途 |
|--------|--------|------|
| `blue-light` | `#85B7EB` | 第1层指示条、浅色模块标题头、层间箭头三角形 |
| `blue-mid-light` | `#6B9FDB` | 第2层指示条 |
| `blue-mid` | `#378ADD` | 第3层指示条、中色模块标题头、层背景统一色 |
| `blue-mid-dark` | `#2970B8` | 第4层指示条 |
| `blue-dark` | `#185FA5` | 第5层指示条、深色模块标题头 |
| `blue-deep` | `#0C447C` | 第6层指示条 |

#### Light Theme 色档位表

| 档位名 | hex 值 | 用途 |
|--------|--------|------|
| `blue-light` | `#5B9BD5` | 第1层指示条、浅色模块标题头 |
| `blue-mid-light` | `#4A8DC4` | 第2层指示条 |
| `blue-mid` | `#2E75B6` | 第3层指示条、中色模块标题头 |
| `blue-mid-dark` | `#1F5F99` | 第4层指示条 |
| `blue-dark` | `#164B7E` | 第5层指示条、深色模块标题头 |
| `blue-deep` | `#0D3560` | 第6层指示条 |

#### 模块标题头交替规则

模块标题头用上述档位循环交替，避免全部同一色造成视觉单调。交替模式：

```
4模块行: light → mid → dark → mid-light
8模块(2行):
  行1: light → mid → dark → mid-light
  行2: light → mid → dark → mid-light
```

**文字配色规则**：
- 浅色头 (`blue-light`, `blue-mid-light`) → 配深色文字 `#1a1b2e`
- 深色头 (`blue-mid`, `blue-dark`, `blue-deep`) → 配白色文字 `#ffffff`

#### 层背景

统一使用 `blue-mid` (#378ADD dark / #2E75B6 light) 作为层背景色，各层通过不同 opacity 区分：

| 层 | opacity (dark) | opacity (light) |
|----|----------------|-----------------|
| 展示层 | 0.08 | 0.06 |
| 服务层 | 0.06 | 0.04 |
| 中间件层 | 0.08 | 0.06 |
| 存储层 | 0.06 | 0.04 |
| 网关层 | 0.08 | 0.06 |
| 子系统层 | 0.06 | 0.04 |

层描边：主色 + opacity 0.15 (dark) / 0.20 (light), stroke-width 0.5

### 多彩主题 (multi-color)

每层用不同颜色系，各层视觉区分明显。

#### Dark Theme 各层色值

| 层 | 主色 hex | 层背景 opacity | 模块头色 | 指示条色 |
|----|---------|---------------|---------|---------|
| 展示层 | `#378ADD` | 0.08 | 蓝 | `#378ADD` |
| 服务层 | `#1D9E75` | 0.06 | 各模块独立色 | `#1D9E75` |
| 中间件层 | `#BA7517` | 0.08 | 琥珀 | `#BA7517` |
| 存储层 | `#E24B4A` | 0.06 | 各DB类独立色 | `#E24B4A` |
| 网关层 | `#7F77DD` | 0.08 | 紫 | `#7F77DD` |
| 子系统层 | `#639922` | 0.06 | 绿 | `#639922` |

#### 业务服务层模块独立色（8模块）

| 模块 | 色值 |
|------|------|
| 通行管理 | `#378ADD` 蓝 |
| 安防管理 | `#E24B4A` 红 |
| 品质管理 | `#639922` 绿 |
| 能源管理 | `#BA7517` 琥珀 |
| 设施管理 | `#7F77DD` 紫 |
| 空间管理 | `#85B7EB` 天蓝 |
| 资产管理 | `#D85A30` 橙 |
| 消防管理 | `#F0997B` 浅珊瑚 |

#### 数据存储层DB类独立色（5类）

| DB类型 | 色值 |
|--------|------|
| 关系型数据库 | `#378ADD` 蓝 |
| 时序数据库 | `#BA7517` 琥珀 |
| 文档数据库 | `#639922` 绿 |
| 缓存数据库 | `#7F77DD` 紫 |
| 对象存储 | `#E24B4A` 红 |

### 自定义主题

用户指定一个主色 hex 值（如 `#E85D3A`），系统自动衍生 6 个深浅档位：

衍生算法：
1. 将 hex 转 HSL
2. 保持 hue，调整 lightness 生成 6 个档位：L+20%, L+15%, L+10%, L+5%, L-5%, L-10%
3. 用于各层指示条和模块标题头交替

层背景统一使用主色 + 低 opacity（同蓝色深浅主题规则）。

---

## 3. 布局算法

### 画布尺寸

- 宽度：固定 680
- 高度计算：`标题栏(42) + Σ(各层高度) + Σ(层间间距)` + 底部padding(10)

### 标题栏

```
位置: y=0, height=42
背景: sidebar色 (dark: #22243a, light: #e8eaed)
标题文字: 居中 x=340, y=27, font-size=15, font-weight=500
圆角: rx=10 (顶部两角), 底部两角用补丁矩形覆盖圆角
```

### 左侧栏

```
位置: x=0, y=42, width=90, height=画布高度-42
背景: sidebar色
分隔线: x=90, stroke=分隔线色 (dark: #3d3f5c, light: #dadce0), stroke-width=1
```

### 层级标签（左侧栏内）

每层对应一个指示条 + 层名文字：

```
指示条: x=2, width=5, height=层高度, fill=该层主色, rx=2
层名文字: x=47, text-anchor=middle, font-size=13, font-weight=500
  - 垂直居中于该层的y范围: y = 层起始y + 层高度/2 - 4
  - 仅中文，不放英文翻译
```

### 层布局规则

#### 平铺层（无嵌套）

用于前端展示层、中间件层、网关层等，模块无子模块，一行平铺。

```
层背景矩形:
  x=94, width=576, height=58, rx=6
  fill=主色 + opacity, stroke=主色 + 0.15opacity, stroke-width=0.5

节点矩形:
  每个节点: width=108, height=40, rx=5
  填充: card色 (dark: #2a2d45, light: #ffffff)
  描边: border色 (dark: #3d3f5c, light: #dadce0), stroke-width=0.5

节点间距: 6px
节点起始x: 98
节点y: 层起始y + 6

5节点一行: 5×108 + 4×6 = 564, 从x=98到x=662（在576宽度内）
6节点一行: 6×88 + 5×6 = 558, 从x=98到x=656（节点width缩小为88）
8节点一行: 8×66 + 7×6 = 558, 从x=99到x=657（节点width缩小为66）
```

#### 二级嵌套层 — 业务服务型

用于业务服务层，每个模块是一个卡片，内有标题头 + 子模块列表。

```
层背景矩形:
  x=94, width=576, height=计算值, rx=6

模块卡片:
  width=136, height=110, rx=5
  填充: card色

  标题头矩形:
    x=卡片x+2, width=132, height=22, rx=3
    fill=模块对应的配色档位

  子模块节点:
    x=卡片x+4, width=128, height=18, rx=3
    fill=node色 (dark: #1e2138, light: #f0f2f5)
    stroke=border色, stroke-width=0.5

  子模块间距: 2px（垂直排列）
  第1个子模块y: 卡片y + 26
  后续子模块y: 递增20px

一行4模块: 4×136 + 3×8 = 568, 从x=98开始
模块间距: 8px
两行8模块:
  行1起始y: 层起始y + 8
  行2起始y: 行1起始y + 118
  层总高度: 8 + 110 + 8 + 110 + 8 = 244
```

#### 二级嵌套层 — 数据存储型

用于数据存储层，按数据库类型分类，每类是一个卡片，内有类型名 + 具体选型。

```
模块卡片:
  width=106, height=86, rx=5

  标题头矩形:
    x=卡片x+2, width=102, height=22, rx=3
    fill=DB类型对应的配色档位

  选型节点:
    x=卡片x+4, width=98, height=24, rx=3
    fill=node色, stroke=border色

  选型间距: 4px（垂直排列）
  第1个选型y: 卡片y + 26
  后续选型y: 递增28px

一行5模块: 5×106 + 4×8 = 562, 从x=101开始
层总高度: 8 + 86 + 8 = 100
```

#### 子系统层

用于弱电子系统等底部层，小尺寸节点一行排列。

```
节点: width=66, height=30, rx=4
一行8节点: 8×66 + 7×6 = 558, 从x=99开始
层背景: height=82, 内含标题文字(y=634) + 节点行(y=644)
```

### 层间间距与箭头

每两层之间放置 6px 间距，中间用 3 个三角形箭头表示数据流方向：

```
三角形: polygon points="x,y x+4,y+6 x+8,y"
3个三角形均匀分布在主内容区:
  x1 = 218 (1/4 处)
  x2 = 338 (1/2 处)
  x3 = 458 (3/4 处)
y = 上层底部y + 3 (三角形尖端朝下)

箭头色: 主色浅变体, opacity=0.5

网关→子系统间: 可额外放文字标注
  "↑ 数据采集 · ↓ 指令下发" 居中, font-size=11
```

---

## 4. 完整 SVG 结构模板

以下是 Dark 主题 + 蓝色深浅配色的完整 SVG 结构骨架，生成架构图时必须遵循此结构顺序：

```svg
<svg viewBox="0 0 680 [总高度]" width="100%" xmlns="http://www.w3.org/2000/svg" role="img">
  <title>[系统名称] 分层架构图</title>
  <desc>[简短描述]</desc>
  <defs>
    <!-- 箭头 marker（可选，层间连线用） -->
  </defs>

  <!-- 1. 画布背景 -->
  <rect width="680" height="[总高度]" fill="#1a1b2e" rx="10"/>

  <!-- 2. 标题栏 -->
  <rect x="0" y="0" width="680" height="42" fill="#22243a" rx="10"/>
  <rect x="0" y="32" width="680" height="10" fill="#22243a"/>
  <text x="340" y="27" text-anchor="middle" fill="#e6edf3" font-size="15" font-weight="500">
    [系统名称] · 分层架构图
  </text>

  <!-- 3. 左侧栏 -->
  <rect x="0" y="42" width="90" height="[总高度-42]" fill="#22243a"/>
  <line x1="90" y1="42" x2="90" y2="[总高度]" stroke="#3d3f5c" stroke-width="1"/>

  <!-- 4. 逐层渲染 -->
  <!-- === 第N层 === -->
  <!-- 层背景 -->
  <rect x="94" y="[层y]" width="576" height="[层高]" fill="#378ADD" fill-opacity="[层opacity]" rx="6" stroke="#378ADD" stroke-opacity="0.15" stroke-width="0.5"/>
  <!-- 指示条 -->
  <rect x="2" y="[层y]" width="5" height="[层高]" fill="[指示条色]" rx="2"/>
  <!-- 层名文字（仅中文） -->
  <text x="47" y="[层y+层高/2-4]" text-anchor="middle" fill="#e6edf3" font-size="13" font-weight="500">[层名]</text>

  <!-- === 平铺节点（无嵌套层） === -->
  <rect x="[节点x]" y="[节点y]" width="108" height="40" fill="#2a2d45" rx="5" stroke="#3d3f5c" stroke-width="0.5"/>
  <text x="[节点x+54]" y="[节点y+23]" text-anchor="middle" fill="#c9d1d9" font-size="13" font-weight="400">[节点名]</text>

  <!-- === 二级嵌套模块（业务服务型） === -->
  <rect x="[卡片x]" y="[卡片y]" width="136" height="110" fill="#2a2d45" rx="5"/>
  <!-- 标题头 -->
  <rect x="[卡片x+2]" y="[卡片y+2]" width="132" height="22" fill="[模块头色]" rx="3"/>
  <text x="[卡片x+68]" y="[卡片y+17]" text-anchor="middle" fill="[头文字色]" font-size="13" font-weight="500">[模块名]</text>
  <!-- 子模块 -->
  <rect x="[卡片x+4]" y="[子模块y]" width="128" height="18" fill="#1e2138" rx="3" stroke="#3d3f5c" stroke-width="0.5"/>
  <text x="[卡片x+68]" y="[子模块y+13]" text-anchor="middle" fill="#c9d1d9" font-size="11" font-weight="400">[子模块名]</text>

  <!-- === 二级嵌套模块（数据存储型） === -->
  <rect x="[卡片x]" y="[卡片y]" width="106" height="86" fill="#2a2d45" rx="5"/>
  <rect x="[卡片x+2]" y="[卡片y+2]" width="102" height="22" fill="[DB类头色]" rx="3"/>
  <text x="[卡片x+53]" y="[卡片y+17]" text-anchor="middle" fill="[头文字色]" font-size="11" font-weight="500">[DB类型名]</text>
  <rect x="[卡片x+4]" y="[选型y]" width="98" height="24" fill="#1e2138" rx="3" stroke="#3d3f5c" stroke-width="0.5"/>
  <text x="[卡片x+53]" y="[选型y+16]" text-anchor="middle" fill="#c9d1d9" font-size="11" font-weight="400">[选型名]</text>

  <!-- === 层间箭头 === -->
  <polygon points="218,[y] 222,[y+6] 226,[y]" fill="#85B7EB" opacity="0.5"/>
  <polygon points="338,[y] 342,[y+6] 346,[y]" fill="#85B7EB" opacity="0.5"/>
  <polygon points="458,[y] 462,[y+6] 466,[y]" fill="#85B7EB" opacity="0.5"/>

  <!-- === 网关→子系统间标注 === -->
  <text x="340" y="[y]" text-anchor="middle" fill="#85B7EB" font-size="11" font-weight="400" opacity="0.8">↑ 数据采集 · ↓ 指令下发</text>
</svg>
```

### Light Theme 替换色值

将上述骨架中的 Dark 色值替换为：

| Dark 色值 | Light 替换 |
|-----------|-----------|
| `#1a1b2e` 画布背景 | `#f8f9fa` |
| `#22243a` 标题栏/侧栏 | `#e8eaed` |
| `#3d3f5c` 分隔线/描边 | `#dadce0` |
| `#2a2d45` 卡片底色 | `#ffffff` |
| `#1e2138` 子模块底色 | `#f0f2f5` |
| `#e6edf3` 层标题文字 | `#202124` |
| `#c9d1d9` 主文字 | `#1a1a2e` |
| `#85B7EB` 箭头/浅色头 | `#5B9BD5` |
| `#378ADD` 中色头/层背景 | `#2E75B6` |
| `#185FA5` 深色头 | `#164B7E` |

---

## 5. IBMS 实例参考

以下是一个完整的 IBMS 智能楼宇管理系统架构图 SVG 实例（Dark + 蓝色深浅主题），可作为生成同类架构图时的参考。

### 布局参数

```
总高度: 720
标题栏: y=0, h=42
左侧栏: x=0, y=42, w=90, h=678

展示层: y=46, h=58
层间箭头: y=106
业务服务层: y=114, h=244 (2行×110+间距)
层间箭头: y=360
中间件层: y=368, h=58
层间箭头: y=428
数据存储层: y=436, h=100
层间箭头: y=538
接入网关层: y=546, h=58
标注文字: y=612
弱电子系统层: y=620, h=82
```

### 关键设计决策

1. **左侧标签仅中文** — 不放英文翻译，简洁专业
2. **业务服务层二级嵌套** — 8个模块分2行×4列，每个模块卡片内有4个子模块
3. **数据存储层按DB类型分类** — 5类数据库分1行×5列，每类卡片内有2个选型
4. **接入网关在最底部** — 对接现场弱电子系统
5. **配色用蓝色深浅变化** — 模块标题头3档蓝色交替，子模块统一中性底色

---

## 6. 组件分类关键词表

分析上下文时，以下关键词有助于将组件归类到正确的层：

### 展示层关键词
Web、前端、页面、SPA、H5、小程序、App、React、Vue、Angular、Electron、UI、客户端、Browser、Frontend、Dashboard、Portal、可视化、大屏、运维后台

### 业务服务层关键词
Service、服务、API、Controller、Handler、Server、后端、Backend、微服务、业务逻辑、Business Logic、Module、Processor、管理、监控、告警、工单、报表、通行、安防、品质、能源、设施、空间、资产、消防

### 中间件层关键词
Redis、MQ、Kafka、RabbitMQ、消息队列、缓存、Cache、Zookeeper、注册中心、Registry、Consul、Eureka、Etcd、配置中心、Config Center、Nacos、Sidecar、Envoy、MQTT Broker

### 数据存储层关键词
MySQL、PostgreSQL、MongoDB、数据库、Database、ES、Elasticsearch、Search Engine、对象存储、OSS、S3、HDFS、ClickHouse、TDengine、InfluxDB、时序数据库、关系型数据库、文档数据库、缓存数据库、MinIO、Ceph

### 接入网关层关键词
Gateway、网关、Nginx、代理、Proxy、LB、负载均衡、BACnet、Modbus、OPC UA、RTSP、SNMP、协议适配、数据采集、边缘网关

### 现场子系统关键词
BAS、自控、门禁、CCTV、消防、停车、照明、电梯、空调、弱电、子系统、传感器、执行器、PLC、DDC
