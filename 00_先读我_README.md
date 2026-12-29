# 心灵终结3.3.6 MOD制作 · 知识库与能力包（2026-12-29）

本包把本轮为止学习、验证过的知识库、参考资料、地图/INI工具脚本、公共素材库、证据与最终实验产物放在一起。目标是：另一个AI解压后，不必依赖本机对话历史，也能恢复到当前的知识与操作能力。

## 推荐阅读顺序

1. `01_对话总结_20261229.md`：本轮（v4.1→v4.4）做了什么、验证数据和未完成项。
2. `02_知识库入口_knowledge.md`：能力入口索引；先读“固定经验总纲”，再按专题打开。
3. `03_学习插件与知识库/plugin/learnings/心灵终结3.3.6 MOD制作/topics/`：43个专题（INI字段、模型、地图、战役、超武、素材、资源经济等）。
4. `04_公共素材库/心灵终结3.3.6/README.md` 与 `标准地图/`：地图规范、实验报告、现有地图研究、输出结果、全图渲染。
5. `05_工具与脚本/工具索引.md`：脚本用途、运行环境和典型命令。

## 目录结构

| 路径 | 内容 |
|---|---|
| `00_先读我_README.md` | 本文件 |
| `01_对话总结_20261229.md` | 本轮对话与结果总结 |
| `02_知识库入口_knowledge.md` | 能力入口（`knowledge.md`副本，便于先读） |
| `03_学习插件与知识库/plugin/` | 完整能力学习插件源码 + 唯一能力`心灵终结3.3.6 MOD制作`（`learnings/`，63MB，2840文件，含参考资料与地编对象树、Ares文档、游戏文件目录等） |
| `04_公共素材库/心灵终结3.3.6/` | 公共素材库（144.5MB，2256文件）：2142张美术素材PNG、索引、素材图鉴HTML、格子与坐标、标准地图规范/实验/现有地图研究/输出结果/全图渲染等 |
| `05_工具与脚本/tools/` | 我们写的生成/分析/提取脚本、`prefabs/mesa_pipeline_23x14.json`、`assets/`；同时附带外部参考源码 `FA2sp-HDM`（HDM Edition 1.5.3 源码/文档/发布包）与 `FA2sp`（secsome/FA2sp，commit 85146db0…） |
| `06_证据与参考资料/evidence/` | 验证记录、`game-extracted`（rulesmo/artmo/temperatmo/urbanmo等INI、CSF、部分模型；**未含201.7MB audio-packs .bag音频**，仅保留其idx/names索引）、`refs/`（Ares 3.0官方文档、Ares中文手册、Ares-Docs） |
| `07_实验产物与数据/standard_experiments/` | 01/02/03文字稿、规划预览、最终map、实验报告.json |
| `07_实验产物与数据/custom_stage/` | 3张客户端可识别名字的map（已含Basic/PreviewPack） |
| `07_实验产物与数据/existing_maps_stats/` | 934张现有地图研究统计（map_metrics.csv、summary.json、asymmetry_metrics.json、resource_fields.json、shape_metrics.json、summary_tables.md等） |
| `MANIFEST.csv` | 包内全部文件的相对路径、大小、SHA-256 |
| `SHA256SUMS.txt` | 同样的校验清单，sha256sum格式 |

## 给另一个AI的恢复说明

- **知识库**：直接把 `03_学习插件与知识库/plugin/learnings/心灵终结3.3.6 MOD制作/` 复制到目标环境的能力学习插件目录，或在对话开始时先读 `02_知识库入口_knowledge.md`，再用 `topics/NN-*.md` 定位细节。不要整份加载63MB参考资料。
- **公共素材库**：本包中的 `04_公共素材库/心灵终结3.3.6/` 对应原工作区 `公共/素材库/心灵终结3.3.6/`。脚本中若出现 `D:\Program Files\deepseek_file\118-学习文件夹自动创建插件框架` 或 `..\公共`，需要按解压位置改路径。生成地图前先读 `标准地图/标准地图规范.md`（v4.4）和 `地图层次与观赏性提升方案.md`。
- **运行环境**：Python脚本分两类：
  - 需要 Pillow/numpy/openpyxl的预览/图片脚本：用带Pillow的Python（原环境是DSH内置运行时 `C:\Users\35350\.dsh\dsh-runtimes\dsh-primary-runtime\dependencies\python\python.exe`）。
  - 纯stdlib脚本（如 `ra2_map_pack.py`、`map_blueprint.py` 的部分命令）可用普通Python。
  - `.mjs` 脚本需Node.js（原环境DSH Node运行时）。
  - HDM相关脚本需要 `D:\Program Files\Mental Omega\Map Editor` 与已启用MCP的HDM编辑器（`hdm_mcp.py` 默认端口19198）；`apply_plan` 会通过MCP加载/保存地图并弹“高危操作确认/FA2sp提示”，需按 `工具索引.md` 处理弹窗。**不要在游戏根目录留下松散调试INI**；HDM临时exe收尾要删除。
- **最终结果**：优先打开 `04_公共素材库/.../标准地图/输出结果/03-断脊油田(2人-非对称-DESERT油田)/03-断脊油田-实际全图.png`、`标准地图/输出结果/实验数据.json`、`标准地图/地图层次与观赏性提升方案.md`。客户端自定义地图副本路径为 `Maps\Custom\MO_RiftRidgeOilfield_2P_DESERT.map/.png`（本包未含游戏目录本身，需复制到对应客户端）。
- **未打包内容**（都在原工作区，不影响知识本身）：
  - `evidence/game-extracted/audio-packs/*.bag`（约202MB音频，非知识；保留idx/names索引）；
  - `work/existing_maps/expandmo96、expandmo97`（原版/扩展地图raw提取，79MB；统计结果已打包）；
  - `work/MapEditor-*`、`work/standard_v1`、`work/mo_root_loose_backup_*`、`work/cameos_pcx`等备份/缓存；
  - 已安装的 `D:\Program Files\Mental Omega`（游戏本体/MMX）与系统级HDM、DSH运行时。
- **完整性校验**：解压后可用 `Get-FileHash` 或 `sha256sum -c SHA256SUMS.txt` 验证；原包 `MANIFEST.csv` 包含每个文件的哈希。

## 关键结论速览（详见01与知识库）

- 地图不是简单铺色：引擎级LAT/坡面/岸线自动拼接、连续大形地形、真实多格崖壁、主题建筑/道具密度、三级运输道，必须用HDM全图渲染验收，不能只看 `check` 全绿。
- **不要**用无崖壁tile的纯高度跳变做陡崖：`create_slope`只负责缓坡tile；0→4/8实心抬高点会露黑带。v4.4用官方DESERT多格崖壁tile预制件（49..88，154格）并在周边做8格降坡/平缓冲带解决。
- 边界树不计入装饰；03-v4.4建筑255座、地形461、边界树395、内部树57、资源508、崖壁154、最大高度8、tile65535=0。
- 本轮只验证了 `pipelineplateau.map` 提取的23×14、0/4/8 DESERT台地；雪地/城市/其他尺寸崖壁、建筑场景预制件、道路交叉tile还没做，不能声称已掌握。
