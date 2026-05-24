# 出行补贴策略 A/B 测试效果评估

本项目基于滴滴出行 A/B 测试聚合数据，围绕补贴策略是否值得扩大投放进行效果评估。数据按日期和实验分组记录，共 29 天、2 个实验组别，包含订单请求数、订单数、GMV、单均优惠券金额、取消请求数等字段。

## 项目目标

- 构建转化率、取消率、GMV、单均补贴、ROI、每请求 GMV 等核心指标
- 对比控制组和实验组的指标差异及 lift
- 使用配对 t 检验评估日维度连续指标差异
- 使用两比例 z 检验评估转化率、取消率差异
- 输出是否建议全量推广的业务判断

## 关键结论

- 实验组请求数和订单数略低于控制组，但差异不显著，不能证明策略能稳定提升订单规模。
- 实验组 GMV、ROI、每请求 GMV 低于控制组，其中 GMV 下降约 1.26%，ROI 下降约 2.01%，每请求 GMV 下降约 0.90%。
- 实验组转化率略高、取消率略低，但两比例 z 检验不显著，暂不能认定比例指标发生稳定改善。
- 综合补贴成本和收益表现，当前策略不建议直接全量推广，更适合按城市、时段、新老用户、供需情况继续分层实验。

## 文件结构

```text
portfolio/
  Didi_AB_Test_Portfolio.ipynb   # 可运行的项目展示 notebook
  test.xlsx                      # A/B 测试数据
  requirements.txt               # 运行依赖
```

说明：本仓库只保留用于展示的核心 notebook 和数据文件；个人学习草稿、复现记录和城市运营扩展分析未纳入 GitHub 展示版本。

## 运行方式

建议进入 `portfolio` 目录后运行 notebook：

```bash
cd portfolio
pip install -r requirements.txt
jupyter notebook Didi_AB_Test_Portfolio.ipynb
```

也可以直接在 Jupyter 或 VS Code 中打开 `portfolio/Didi_AB_Test_Portfolio.ipynb`，确保 `test.xlsx` 与 notebook 位于同一目录。

## 技术栈

- Python
- Pandas / NumPy
- Matplotlib
- SciPy
- 假设检验：配对 t 检验、两比例 z 检验
