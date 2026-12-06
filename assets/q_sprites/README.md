# 尘世命轨 · Q 版卡牌对战精灵表整合资源包（v1.2 · 全量 111 条目）

本仓库存放《尘世命轨》战斗系统的 Q 版精灵图集与统一索引，包含 95 名正式角色、3 只彩蛋、7 组通用杂兵、2 名通用主角以及 4 套神级灵根主角全动作图集（时空 / 因果 / 混沌 / 轮回）。

## 目录结构

```text
assets/
└── q_sprites/
    ├── manifest.json                 # 统一总索引（111 个精灵条目 + 65 组别名 + 4 组神级灵根变体映射）
    ├── README.md                     # 本说明文件
    ├── 李沐子/
    │   └── atlas_8x12.webp           # 8×12 全 8 动作连续帧合图（待机/攻击/防御/受击/蓄力/胜利/战败/闪避）
    ├── 主角_男_时空/
    │   └── atlas_8x11.webp           # 8×11 神级·时空灵根主角全 8 动作连续帧合图
    ├── 主角_男_因果/
    │   ├── atlas_8x11.webp           # 8×11 神级·因果灵根主角全 8 动作连续帧合图
    │   └── manifest_entry.json       # 单角色索引定义
    ├── 主角_男_混沌/
    │   ├── atlas_8x11.webp           # 8×11 神级·混沌灵根主角全 8 动作连续帧合图
    │   └── manifest_entry.json       # 单角色索引定义
    ├── 主角_男_轮回/
    │   ├── atlas_8x11.webp           # 8×11 神级·轮回灵根主角全 8 动作连续帧合图
    │   └── manifest_entry.json       # 单角色索引定义
    ├── 主角_男/sprites_8f.webp       # 通用男性主角 8 帧标准精灵表
    ├── 主角_女/sprites_8f.webp       # 通用女性主角 8 帧标准精灵表
    ├── <其余 104 名角色/杂兵/彩蛋>/
    │   ├── sprites_8f.webp           # 2048×256 8 帧水平精灵表（每帧 256×256）
    │   └── sprites_8f.json           # 单角色帧定义（基础包原有 101 名角色自带）
```

## 内容统计
- **精灵条目总数**：111 组（95 名正式角色 + 3 只彩蛋 + 7 组通用杂兵 + 2 名通用主角 + 4 套神级灵根主角变体）
- **角色别名映射**：65 组（`manifest.json` 的 `aliases` 字段）
- **神级灵根变体映射**：`manifest.json` 的 `rootVariants`
  - `主角_男` + `时空` → `主角_男_时空`（`主角_男_时空/atlas_8x11.webp`）
  - `主角_男` + `因果` → `主角_男_因果`（`主角_男_因果/atlas_8x11.webp`）
  - `主角_男` + `混沌` → `主角_男_混沌`（`主角_男_混沌/atlas_8x11.webp`）
  - `主角_男` + `轮回` → `主角_男_轮回`（`主角_男_轮回/atlas_8x11.webp`）

## 云端加载地址（双线路自动回退）
- **主线路（jsDelivr CDN）**：`https://cdn.jsdelivr.net/gh/BlackTea-c/LIMIZI-BATTLELIHUI@main/assets/q_sprites/`
- **备用线路（GitHub Raw）**：`https://raw.githubusercontent.com/BlackTea-c/LIMIZI-BATTLELIHUI/main/assets/q_sprites/`
- 角色卡 `尘世命轨_新版战斗终版.json` 已切换为纯云端加载（`Q_SPRITE_CONFIG.mode = 'github'`），自动对中文/空格路径逐段 `encodeURIComponent` 编码，主线路失败时平滑切换至备用线路。
