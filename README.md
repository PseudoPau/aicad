# AICAD · 工业仓储货架方案

**项目封存：2026 年 1 月 / Project archived in January 2026.**

让货架方案人员从标准款调整为非标方案，并看清件数、SKU、造价与交接依据。

## Delegation · 人机分工

AICAD 是面向工业仓储货架方案人员的 AI 辅助设计实验，探讨专业任务在人、AI 与程序之间的分配。我分析设计、报价与 CAD 交接流程，将重复建模转化为参数化设计，并将视觉 AI 用于初始信息判断，由程序计算、人确认不确定项。

真实业务中的计时实验表明，方案变更耗时降低 **80%**；引入视觉 AI 后，首次方案设计耗时降低 **13%**，全流程耗时降低 **54%**。数据由作者确认，原始计时记录尚未归档到本仓库；实验成果与下述封存原型的实际功能边界分别记录。

**当前状态：封存的方案工具原型。** 项目于 2026 年 1 月停止开发并封存。2026 年 11–12 月的仓库记录包含历史实现迁移、运行基线整理、复现检查及文档复盘，不代表项目重新启动。本仓库保留可复现实现与已梳理的产品方向，不把未完成规划计作交付。

[Atlas 作品集](https://pseudopau.github.io/Atlas/)

## 最终目标与已有实现

产品方向以[需求清单](docs/requirements.md)和[决策记录](docs/decisions.md)为准：标准款 → 修改尺寸、排列与连接方式 → 区分标准件和非标件 → 件数 / SKU / 估算造价 → 参数、清单与带尺寸二维图交接。视觉只辅助估计场地和型号，结果由人确认。

现有代码仍是更早的“参数 → 校验 → Layout → 预览 / 可选 STEP”原型：

| 能力 | 当前实际情况 |
| --- | --- |
| 示例 / JSON、参数编辑与检查 | 已实现；照片只在浏览器作对照 |
| Layout 与构件 manifest | CLI 可离线生成；与浏览器复核使用同一几何契约 |
| 浏览器三维复核 | 无 CAD 时显示 Layout manifest；安装 CadQuery 时生成真实 mesh |
| 参数 JSON 与 STEP | JSON 可下载；STEP 需要可用 CAD 环境并与生成预览同版 |
| 标准款目录、标准 / 非标判定、SKU 和造价 | 未实现 |
| 报价清单、带尺寸二维图与统一交付版本 | 未实现 |
| 视觉估计与人工确认闭环 | 网页未接入；仅保留可选 CLI 提取实验 |

早期 D-009 规划取消 CadQuery / STEP，但替代链路尚未完成；当前运行基线和后来的安装验证仍依赖可选 CAD。保留这条可复现路径，不将它写成最终产品方向，也不在清理时删除仍被 CLI / 网页调用的适配器。

## 能力边界

当前构造包含立柱、横梁、层板、底板与端部斜撑；双排连接杆、紧固件与护栏尚未完整建模和计数。起步高度、层板厚度及斜撑间距含默认假设。

尺寸单位是 mm；每跨轴线宽度和单排轴线深度不是货架最大外轮廓。照片和示例不能替代实测。承载、连接、供应商规格及加工可行性未验证，现有输出只供方案复核。

## 本地运行

macOS / Linux：

```bash
bash ./setup_env.sh --profile Base
bash ./start_local.sh --port 8766
```

Windows PowerShell：

```powershell
.\setup_env.ps1 -Profile Base
.\start_local.ps1 -Port 8766
```

打开 [http://127.0.0.1:8766/](http://127.0.0.1:8766/)。Base 仅需 Python、jsonschema、python-dotenv，无需模型密钥或 CadQuery。需真实 mesh / STEP 时使用 CAD profile；平台差异与既有实测见[安装说明](docs/installation.md)。

## 离线复现与检查

安装 Base 后，使用项目虚拟环境中的 Python：

```bash
.venv/bin/python -m unittest discover -s tests -p 'test_*.py' -v
.venv/bin/python main.py --fixture --output-dir output
# 仅在已安装 CAD 时运行
.venv/bin/python main.py --fixture --export-step --output-dir output
```

Windows 将 `.venv/bin/python` 换为 `.\.venv\Scripts\python.exe`。前两条生成或验证 `validated_instance.json` 与 `preview_manifest.json`；STEP 是可再生成产物，不随源码提交。

可选视觉 CLI 需 `requirements-vision.txt` 与本机 `ZHIPU_API_KEY`；调用会把指定照片发送给配置的模型服务，尚无识别质量验收。详见[运行验收](docs/local-validation.md)。

## 文档与恢复条件

- [requirements.md](docs/requirements.md)：目标需求；其中“现状”是 2026-11-19 基线，不是自动更新的实施状态。
- [flow.md](docs/flow.md)：目标流程草案，不能当作当前网页功能说明。
- [decisions.md](docs/decisions.md)：保留原始取舍及替代关系。
- [installation.md](docs/installation.md)、[local-validation.md](docs/local-validation.md)：当前可运行版本的安装与验收。
- [历史页面流程](docs/history/implemented-workflow.md)：早期五状态工作台说明，已退出目标需求入口。

恢复开发时先确认标准款目录、真实规格与报价来源，完成标准 / 非标判定及件数，再接二维图和同版交付。只有替代路径可用并经验证后，才移除现有 CAD 调用与依赖；本次整理不代表重启开发。

`core/geometry_contract.py` 是几何契约，`core/pipeline.py` 编排 CLI，`ui_server.py` 与 `web/` 提供本地工作台。无关桌子建模试验与生成的 STEP 已退出主线；运行产出留在忽略的 `output/`，历史版本可从 Git 找回。
