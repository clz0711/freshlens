# 鲜度眼 FreshLens

> 基于轻量卷积神经网络的果蔬新鲜度智能分级系统 · 《人工智能基础与应用》课程大作业 · AI + 食品

一个**完全运行在浏览器里**的人工智能网页项目：上传一张果蔬照片，模型在本地完成推理，给出「新鲜 / 腐坏」判定、置信度、可解释的腐败特征与针对性保鲜建议。

- **纯静态**：无后端、无 API Key、无第三方 JS 库、断网可推理
- **可部署**：仓库自带的 GitHub Actions 工作流可直接发布到 GitHub Pages
- **可复现**：训练脚本、数据获取脚本、评估指标全部开源在仓库内
- **隐私友好**：照片不上传、不存储，推理 entirely in browser

---

## 一、在线体验

部署完成后访问：

```
https://<你的GitHub用户名>.github.io/<仓库名>/
```

> 部署步骤见 [docs/部署说明.md](docs/部署说明.md)。**仅上传代码不算完成部署**，作业要求链接可正常访问。

本地预览（不要直接双击 `index.html`，浏览器会拦截本地文件读取）：

```bash
cd freshlens
python3 -m http.server 8000
# 打开 http://localhost:8000
```

---

## 二、目录结构

```
freshlens/
├── index.html                      # 站点入口（单页多栏目）
├── .nojekyll                       # 告诉 GitHub Pages 不做 Jekyll 处理
├── assets/
│   ├── css/style.css               # 全部样式
│   ├── js/
│   │   ├── model.js                # 浏览器端推理引擎（手写 CNN 前向 + 32 维特征）
│   │   └── app.js                  # 页面逻辑、图表、交互、迭代时间线
│   └── img/samples/                # 内置示例图（来自测试集的真实图片）
├── model/
│   ├── cnn_weights.json            # CNN 权重（base64 float32）
│   ├── lite_weights.json           # Lite 模型（scaler + LR 系数）
│   ├── consistency_check.json      # 前后端一致性校验基准
│   └── metrics.json                # 全部实测指标，网页与报告的数字来源
├── training/
│   ├── download_data.py            # 数据获取 + 分层抽样 + 预处理
│   ├── features.py                 # 32 维可解释领域特征（与 JS 逐行对应）
│   ├── train.py                    # 训练 / 评估 / 退化 / 消融 / 导出
│   ├── evaluate_browser.py         # 前后端一致性校验辅助脚本
│   └── FreshLens_训练与评估.ipynb  # 可交互复现 Notebook
├── docs/
│   ├── 实验报告.docx                # 按课程大纲五章 + 补充材料撰写（含 7 张页面截图）
│   ├── 实验报告.md                  # 同一报告的 Markdown 源（便于在线查看）
│   ├── screenshots/                 # 报告与展示用页面截图
│   ├── 部署说明.md                  # GitHub Pages 部署步骤与校验清单
│   ├── AI协作与迭代记录.md          # 多轮迭代（可直接作为作业附件）
│   └── 演示与讨论.md                # 展示脚本、答辩问答预设
├── .github/workflows/deploy.yml    # GitHub Pages 自动部署
├── requirements.txt
└── README.md
```

---

## 三、快速开始（只运行网站）

```bash
git clone https://github.com/<你的用户名>/<仓库名>.git
cd <仓库名>
python3 -m http.server 8000
```

浏览器打开 `http://localhost:8000`。不需要 `npm install`，不需要构建，不需要 Python 环境（推理是 JS 完成的）。

---

## 四、完整复现训练（可选）

```bash
pip install -r requirements.txt

# 1) 获取数据：按 (标签, 水果) 分层，16 组 × 56 张 = 894 张，统一 128×128
cd training
python download_data.py --out ./data --per-group 56 --workers 10

# 2) 训练 + 评估 + 导出（CPU 即可，约 3 分钟）
python train.py --data ./data --site .. --epochs 100

# 3) 前后端一致性校验（应输出 PASS）
python evaluate_browser.py --site ..
```

`train.py` 会重新生成 `model/` 下三个 JSON 与 `assets/img/samples/` 中的示例图。  
网页与实验报告中的**所有数字都来自 `model/metrics.json`**，改完训练重新刷新页面即可看到新结果。

或修改抽样规模：

```bash
# 放大规模（数据集每组最多 200 张，16 组共 3200 张）
python download_data.py --out ./data --per-group 200 --workers 10
python train.py --data ./data --site .. --epochs 100
```

> 下载中断后不必从头再来：加 `--reuse` 可直接扫描 `data/images` 中已下载的图片重建 manifest，  
> 例如 `python download_data.py --out ./data --per-group 56 --reuse`。

### 本仓库报告中的实测结果

| 模型                       | 测试集准确率 | F1     | AUC    | 参数量    | 权重体积     |
| ------------------------ | ------ | ------ | ------ | ------ | -------- |
| FreshLens-CNN（96×96 输入）  | 88.02% | 88.67% | 93.97% | 23,714 | 123.8 KB |
| FreshLens-Lite（32 维领域特征） | 89.58% | 89.80% | 96.18% | 33     | 2.6 KB   |

测试集 192 张，训练 622 / 验证 80，按 `(标签, 水果)` 分层划分。完整指标（混淆矩阵、7 种受控退化、  
消融实验、按水果分组）见 `model/metrics.json` 与网页「实验结果」栏目。

---

## 五、模型说明

|     | FreshLens-CNN（主模型）                                      | FreshLens-Lite（对照模型）                                     |
| --- | ------------------------------------------------------- | -------------------------------------------------------- |
| 路线  | 端到端轻量 CNN                                               | 32 维人工领域特征 + 逻辑回归                                        |
| 结构  | Conv(3→8)-Pool-Conv(8→16)-Pool-Conv(16→32)-GAP-FC(32→2) | HSV 直方图 / 褐变 / 暗斑 / 霉斑 / 绿色 / 边缘密度 → StandardScaler → LR |
| 输入  | 96×96×3                                                 | 128×128×3（提特征）                                           |
| 参数量 | 23,714 个                                                | 33                                                       |
| 特点  | 精度更高，能学空间纹理                                             | 每项特征有食品科学含义，可解释、极低算力                                     |

**为什么不用 MobileNet / ResNet？** GitHub Pages 是纯静态托管，无法做模型分片、服务端推理或缓存优化；预训练大模型权重动辄十几 MB，移动端首屏加载慢且发热。本项目以「可离线、秒开、可解释」为优先目标，因此自设计两万余参数的小网络，并额外训练一个可解释对照模型来回答「为什么选这个模型」。

**领域特征的设计依据（食品专业视角）**：果蔬采后腐败伴随叶绿素降解、酶促褐变、霉斑生长、失水皱缩，分别对应色相分布、褐色像素比例、灰白低饱和区域与局部纹理的变化。详见 `training/features.py` 顶部注释。

---

## 六、数据集与许可

- 来源：Hugging Face 公开数据集 [`Project-AgML/fresh_rotten_fruit_classification`](https://huggingface.co/datasets/Project-AgML/fresh_rotten_fruit_classification)（raw 配置）
- 规模：3200 张 = 8 种果蔬（苹果、香蕉、葡萄、番石榴、冬枣、橙、石榴、草莓）× 新鲜/腐坏 × 200 张
- 本项目按 `(标签, 水果种类)` 分层抽样每组 100 张，共 1600 张；按同样分层方式划分 train / val / test = 70% / 10% / 20%
- 标签沿用数据集原始标注，**本项目未重新标注、未人工筛选样本**
- 仅用于本课程教学与非商业演示；仓库不分发原始数据集，请通过 `download_data.py` 自行获取

---

## 七、技术栈

| 环节    | 工具                                            |
| ----- | --------------------------------------------- |
| AI 协作 | 大语言模型对话助手（选题、方案、代码、文档、迭代复盘）                   |
| 训练    | PyTorch 2.x（CPU）、scikit-learn、NumPy、Pillow    |
| 数据    | Hugging Face datasets-server 分页接口             |
| 前端    | 原生 HTML / CSS / JavaScript、Canvas 2D、手写卷积前向算子 |
| 部署    | Git、GitHub Pages、GitHub Actions               |

---

## 八、常见问题

**Q：页面空白 / 指标读不出来？**  
A：说明是用 `file://` 直接打开的。用 `python3 -m http.server` 起本地服务，或部署到 GitHub Pages 后访问。

**Q：GitHub Pages 打开后模型加载失败？**  
A：确认 `.nojekyll` 已提交、仓库中 `model/*.json` 存在、Actions 部署成功。Pages 项目页路径为 `/<仓库名>/`，本仓库全部使用相对路径，无需改配置。

**Q：为什么我拍的照片判定和示例图差很多？**  
A：训练数据为受控拍摄，真实手机照片存在背景杂乱、白平衡偏移、果实占比小等域偏移。「实验结果」页的受控退化实验量化了这一落差。拍摄时让果实尽量占满画面、光线均匀会更稳。

**Q：这个结果能吃吗？**  
A：**不能作为食用依据。** 本项目是课程作业演示原型，请结合气味、质地、保质期综合判断，变质发霉产品请直接丢弃。

---

## 九、作业提交物对照

| 作业要求                   | 本仓库对应                                           |
| ---------------------- | ----------------------------------------------- |
| 实验报告（五章 + 补充材料）        | `docs/实验报告.docx`                                |
| 作品源代码                  | 本仓库全部文件                                         |
| 部署到 GitHub Pages、链接可访问 | `.github/workflows/deploy.yml` + `docs/部署说明.md` |
| 制作说明 / 运行说明            | 本 README 第四节 + `docs/部署说明.md`                   |
| AI 交互记录（标注关键迭代节点）      | `docs/AI协作与迭代记录.md` + 网页「制作全过程」栏目               |
| 演示视频（可选）               | `docs/演示与讨论.md` 提供录制脚本                          |

---

© 课程大作业演示项目 · 纯静态 · 无后端 · 照片不出设备
