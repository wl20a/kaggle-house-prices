# Kaggle 房价预测

用 NumPy 最小二乘回归预测 Ames 住宅成交价。Notebook 包含数值特征基线、类别编码、验证集评估和全量重训。

## 运行

1. 从 [Kaggle 比赛数据页](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) 下载数据，把 `train.csv` 和 `test.csv` 放入仓库根目录的 `data/` 文件夹。
2. 在 Python 环境中运行 `python -m pip install -r requirements.txt`。
3. 在仓库根目录运行 `jupyter lab kaggle_house_price.ipynb`，从上到下执行单元格。最后一格生成 `data/submission.csv`。

## 结果

固定随机种子为 2，按 80/20 划分训练集与验证集。加入类别特征后，本地验证集对数房价 RMSE 为 0.13662，本次 Kaggle 公开分数为 0.16166。
