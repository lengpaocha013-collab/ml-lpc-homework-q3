# 第三题　股票动量的简单分析（机器学习个人综合作业）

> 课程：经济金融机器学习 · 个人综合作业 第三题（10 分）

## 文件入口

| 内容 | 路径 | 说明 |
| --- | --- | --- |
| 作答 Notebook | `第三题-股票动量的简单分析.ipynb` | 从本仓库根目录启动，按第 1—3 小题顺序作答 |
| 项目规则 | `CODEBUDDY.md` | 路径、数据处理要求、结果检查方法、迭代经验约定（参考课件 02） |
| 原始数据 | `data/4_stock_return_value.xlsx` | 课程统一提供，仅存本地，不上传 GitHub |
| 结果与图表 | `outputs/` | 另存处理结果、统计结果、累计收益曲线图 |
| 计划与经验 | `notes/plan.md`、`notes/lessons.md` | 任务清单、迭代经验 |
| 过程记录 | `logs/` | AI 交互与迭代记录 |

## 数据来源

课程统一提供的股票月度数据 `data/4_stock_return_value.xlsx`（含 `证券代码`、`交易月份`、`月个股流通市值`、`月个股总市值`、`回报率` 等字段）。

> 数据仅保留在本地 `data/`，不上传 GitHub（`.gitignore` 已忽略 `data/`）。本题假设无风险收益率为 0。

## 运行方法

1. 环境：Anaconda Python（3.13），依赖 `pandas` 或 `polars`、`numpy`、`openpyxl`、`matplotlib`、`jupyter`（本机已装；另已装 `polars`）。
   - 本机路径：`C:\Users\Lenovo\anaconda3\python.exe`
2. 从**本仓库根目录**启动 Jupyter Notebook，打开 `第三题-股票动量的简单分析.ipynb`：

   ```bash
   cd D:\github-lab\ml-lpc-homework-q3
   C:\Users\Lenovo\anaconda3\Scripts\jupyter.exe notebook
   ```

3. 按第 1—3 小题顺序运行全部单元格，保留实际运行输出并保存 Notebook。
4. 第 1 小题要求用 Git 记录搭建目录、编写规则、分析、检查与修改的全过程并推送到 GitHub（推送前需本人确认）。

## 目录结构

```text
ml-lpc-homework-q3/
├── README.md
├── CODEBUDDY.md                    # 项目规则文件（参考课件 02）
├── .gitignore                      # 忽略 data/ 等
├── 第三题-股票动量的简单分析.ipynb  # 作答入口
├── data/                           # 课程原始数据（本地保留，不入库）
├── outputs/                        # 另存结果与图表
├── notes/
│   ├── plan.md                     # 任务清单
│   └── lessons.md                  # 迭代经验
└── logs/                           # AI 交互与迭代记录
```

## 本人主要工作

> 【待本人填写】说明本人完成的判断、分析、核对与修改，以及 AI 的使用范围与本人把关点。
