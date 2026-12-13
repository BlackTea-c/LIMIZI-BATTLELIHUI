# 尘世命轨 · Q 版卡牌对战精灵表整合资源包（v2.1 · 男女神级灵根区分 & 旧版全兼容）

本仓库存放《尘世命轨》战斗系统的 Q 版精灵图集与统一索引，包含正式角色、彩蛋、通用杂兵、男/女通用主角及神级灵根主角全动作图集。

## 目录结构与上传规则（v2.1 · 兼容旧版）

```text
assets/
└── q_sprites/
    ├── manifest.json                 # 统一总索引（characters / aliases / rootVariants / uploadRules）
    ├── README.md                     # 本上传规范文档
    ├── 李沐子/
    │   └── atlas_8x12.webp           # 8×12 特殊扩展帧表（96 格，每帧 192×192）
    ├── 主角_男/
    │   ├── atlas_8x11.webp           # 通用男性主角 8×11 全动作合图（必留，缺省回退）
    │   └── manifest_entry.json
    ├── 主角_女/
    │   ├── atlas_8x11.webp           # 通用女性主角 8×11 全动作合图（必留，缺省回退）
    │   └── manifest_entry.json
    ├── 主角_男_<神级灵根>/            # 男性神级灵根变体：时空 / 因果 / 混沌 / 轮回 / 太初
    │   ├── atlas_8x11.webp
    │   └── manifest_entry.json
    ├── 主角_女_<神级灵根>/            # 女性神级灵根变体：时空 / 因果 / 混沌 / 轮回 / 太初
    │   ├── atlas_8x11.webp
    │   └── manifest_entry.json
    └── <角色名>/
        ├── atlas_8x11.webp           # 标准 8×11 全 8 动作 84 帧连续动画合图（1536×2112，每帧 192×192）
        └── manifest_entry.json
```

### 一、标准帧表规格（新旧通用）
- **推荐格式（v2.0+）**：`atlas_8x11.webp`（8 列 × 11 行，单帧 `192×192`，整图 `1536×2112`），包含 8 动作区间：`idle(0~7)`、`attack(8~23)`、`charge/windup(24~31)`、`dodge(32~39)`、`guard(40~51)`、`hurt(52~59)`、`victory(60~75)`、`defeat(76~83)`。
- **扩展格式（可选）**：如 `李沐子/atlas_8x12.webp`，需在 `manifest.json` 对应条目中显式注明 `cols`、`rows` 与 `clips`。
- **旧版兼容格式（v1.x）**：仍兼容 `<角色名>/sprites_8f.webp`（单行 8 帧静态/基础精灵表）及不含 `rootVariants["主角_女"]` 的旧版 `manifest.json`。

### 二、主角神级灵根男女区分与上传规范
1. **目录与键名命名铁律**：
   - 男性神级灵根：`主角_男_时空`、`主角_男_因果`、`主角_男_混沌`、`主角_男_轮回`、`主角_男_太初`
   - 女性神级灵根：`主角_女_时空`、`主角_女_因果`、`主角_女_混沌`、`主角_女_轮回`、`主角_女_太初`
2. **上传新变体步骤（上传后前后端自动识别）**：
   - 第一步：在 `assets/q_sprites/` 下新建对应目录（如 `主角_女_时空/`），放入 `atlas_8x11.webp` 与 `manifest_entry.json`。
   - 第二步：在 `assets/q_sprites/manifest.json` 的 `characters` 对象中追加对应键（例如 `"主角_女_时空": { "file": "主角_女_时空/atlas_8x11.webp", "cols": 8, "rows": 11, "frameWidth": 192, "frameHeight": 192, "root": "时空", "gender": "女", "clips": ... }`），并递增顶层 `version`（如 `"2.1"` → `"2.2"`）。
   - 第三步：`rootVariants` 中已预先登记 `主角_男` 与 `主角_女` 的五大神级灵根映射；只需补齐 `characters` 中的文件条目并推送至 `main` 分支，战斗前端即自动拉取生效。
3. **男女隔离与平滑回退铁律**：
   - 战斗前端按「`actor.性别` → `stat_data.主角.性别` → 开局聊天变量 `命轨.档案.gender` → 首轮开场简报 `性别` → 衣着/身份线索」识别主角性别。
   - **严禁跨性别混用**：女性主角仅匹配 `主角_女_<灵根>`，若对应变体尚未上传或加载失败，自动平滑回退至 `主角_女`（绝不显示男性神级灵根立绘）；男性主角匹配 `主角_男_<灵根>`，缺省回退至 `主角_男`。

### 三、旧版规则兼容性说明
- 保留旧版 `rootVariants["主角_男"]` 全部 4 组映射（`时空 / 因果 / 混沌 / 轮回`），原有男主神级灵根图集零改动继续生效。
- 保留全部旧版 65 组 `aliases`（如 `主角`、`男主`、`女主`、`user`、`user_f` 等），仅增量补充男女神级灵根别名。
- 尚未上传实际 `.webp` 文件的女性神级灵根变体**不写入 `characters`**（仅在 `rootVariants["主角_女"]` 中预注册规范键），确保旧版客户端查询 `characters[vKey]` 时零 404 报错并平稳回退至 `主角_女`。

## 云端加载地址（双线路自动回退）
- **主线路（jsDelivr CDN）**：`https://cdn.jsdelivr.net/gh/BlackTea-c/LIMIZI-BATTLELIHUI@main/assets/q_sprites/`
- **备用线路（GitHub Raw）**：`https://raw.githubusercontent.com/BlackTea-c/LIMIZI-BATTLELIHUI/main/assets/q_sprites/`
