# 数途智能匹配系统 · MATHWAY

选择已修课程，基于岗位能力模型给出匹配度、能力缺口与学习路径建议。

## 目录

```
app.py                     主程序
assets/                    品牌图（侧边栏徽标、主视觉 Logo、页脚 Logo）
data/courses.csv           课程 × 能力维度矩阵
data/jobs.csv              岗位 × 能力维度矩阵 + 城市 / 薪资
```

## 本地运行

```bash
pip install streamlit pandas numpy plotly
streamlit run app.py
```

浏览器打开 http://localhost:8501

## 数据说明

`data/courses.csv` —— 课程 × 9 个能力维度的矩阵（原始文件）。

`data/jobs.csv` —— **临时重建版**。岗位名称、城市、薪资区间取自
`薪资区间表.xlsx`（真实数据，年薪换算为月薪）；
9 个能力维度的难度分数按岗位方向人工设定，**不是原作者的数值**。
拿到原始 `jobs.csv` 后直接覆盖该文件即可，代码无需改动。

## 功能

- 岗位匹配度对比（单岗位 / 多岗位对比）
- 能力雷达图与缺口诊断
- 学习路径推荐（按能补多少缺口排序）
- 学期选课规划（考虑先修关系与每学期上限）
- 简历关键词生成
- 诊断报告 / 选课规划 CSV 导出
