# 尘世命轨 · Q 版卡牌对战精灵表整合资源包（v1.1 · 全量 108 条目）

本资源包已将基础 107 名角色包、`李沐子` 全 8 动作升级包与 `主角_男_时空` 全 8 动作灵根变体包完整合并，并清理了旧版 `李沐子/atlas_8x6.webp` 冗余文件。

## 目录结构

```text
assets/
└── q_sprites/
    ├── manifest.json                 # 统一总索引（108 个精灵条目 + 65 组别名 + rootVariants 灵根变体映射）
    ├── README.md                     # 本说明文件
    ├── 李沐子/
    │   └── atlas_8x12.webp           # 8×12 全 8 动作连续帧合图（待机/攻击/防御/受击/蓄力/胜利/战败/闪避）
    ├── 主角_男_时空/
    │   └── atlas_8x11.webp           # 8×11 神级·时空灵根主角全 8 动作连续帧合图
    ├── 主角_男/sprites_8f.webp       # 通用男性主角 8 帧标准精灵表
    ├── 主角_女/sprites_8f.webp       # 通用女性主角 8 帧标准精灵表
    ├── <其余 104 名角色/杂兵/彩蛋>/
    │   ├── sprites_8f.webp           # 2048×256 8 帧水平精灵表（每帧 256×256）
    │   └── sprites_8f.json           # 单角色帧定义（基础包原有 101 名角色自带）
```

## 内容统计
- **精灵条目总数**：108 组（95 名正式角色 + 3 只彩蛋 + 7 组通用杂兵 + 2 名通用主角 + 1 个灵根变体 `主角_男_时空`）
- **角色别名映射**：65 组（`manifest.json` 的 `aliases` 字段）
- **灵根变体映射**：`manifest.json` 的 `rootVariants`（`主角_男` + `时空` → `主角_男_时空`）
- **已清理冗余**：已移除旧版 `李沐子/atlas_8x6.webp`

## 使用方式

### 1. 当前阶段：本地内嵌使用
- 将本包解压到本地工作目录（保持 `assets/q_sprites/` 相对路径不变），配合配套的 `agy` 指令将 `manifest.json` 与所需角色的 WebP 精灵表转换为本地内嵌资源（或通过本地脚本打包进 `data.battle` / `tavern_helper`）。

### 2. 后续阶段：一键上传 GitHub 仓库
- 本压缩包解压在 `BlackTea-c/LIMIZI-BATTLELIHUI` 仓库根目录，`assets/q_sprites/` 即资源根，推送到 `main` 分支。
- 线上访问地址（已写入 `manifest.json`）：
  - GitHub Raw：`https://raw.githubusercontent.com/BlackTea-c/LIMIZI-BATTLELIHUI/main/assets/q_sprites/manifest.json`
  - jsDelivr CDN 兜底：`https://cdn.jsdelivr.net/gh/BlackTea-c/LIMIZI-BATTLELIHUI@main/assets/q_sprites/manifest.json`
- 上传完成后，只需把战斗模块里的 `Q_SPRITE_CONFIG.mode` 从 `'local'` 改为 `'github'`（或 `'auto'`），无需改动其他代码。
