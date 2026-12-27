---
title: 补充阅读
---

## 历史

阿德里安-马里·勒让德于1805年发表最小二乘法，附在一本关于彗星轨道的书的九页附录中[@legendre1805]。他指出，算术平均数和重心都是它的特例。卡尔·弗里德里希·高斯于1809年从概率角度解释了该方法，并称他从1795年起就使用了它，由此引发了一场关于优先权的争论[@gauss1809; @stigler1981]。斯蒂芬·斯蒂格勒的历史著作讲述了该方法的故事及其被接受的过程[@stigler1986]。

弗朗西斯·高尔顿在205位中亲的928名成年子女的身高中发现了回归效应：“后代的身高偏差平均为其双亲平均身高偏差的三分之二”[@galton1886]。他称之为向平庸回归，regression（回归）一词也就一直沿用下来。

@sec:ols-diagnostics的诊断方法源自1970年代。弗朗西斯·安斯康姆于1973年发表了四个数据集，以说明拟合结果应进行绘图@anscombe1973。R.丹尼斯·库克于1977年提出了他的距离概念，这是一种基于置信椭球体、衡量每个点对最小二乘估计贡献程度的度量@cook1977。戴维·霍金林与罗伊·韦尔什于1978年研究了帽子矩阵，并将该矩阵的名称归功于约翰·图基@hoaglin1978。

亚瑟·霍尔和罗伯特·肯纳德于1970年提出岭回归：给$X^{\mathsf T}X$的对角线加上小的正数[@hoerl1970]。他们通过绘制估计值对$\lambda$的图来选取这个量，并称之为岭迹。默文·斯通于1974年把交叉验证描述为一种既用来选择预测器又用来评估它的方法[@stone1974]。阿尔斯顿·豪斯霍尔德于1958年引入了用反射进行的三角化[@householder1958]。吉恩·戈卢布于1965年用它来求解最小二乘问题，而不使用正规方程[@golub1965b]。

## 本章之后

第11章把方差分析写成对示性列的回归，并用$F$检验比较两个嵌套模型。第12章证明$\hat{\boldsymbol{\beta}}$是最佳线性无偏估计，为相关误差发展广义最小二乘，并由Cochran定理导出线性假设的$F$检验。它的拟合用本章的程序包计算。列数多于行数的回归中，最小二乘会失效，需要岭回归这样的惩罚方法，这属于高维统计。

## 进一步阅读

Freedman、Pisani和Purves（2007）讲解散点图和回归直线，并对预测和因果给出了许多警告[@freedman2007]。Golub和Van Loan（2013）以及Trefethen和Bau（1997）论述QR分解、SVD和最小二乘问题的条件[@golubvanloan2013; @trefethenbau1997]。Efron和Hastie（2016）把岭回归和交叉验证放在现代计算的背景下讨论[@efron2016]。Wasserman（2004）用一章的篇幅涵盖了本章的内容[@wasserman2004]。

## 兰兰

@thm:ols-estimator-formula的证明利用了正交投影到子空间时最小化距离的性质。Mathlib将这一性质表述为`Submodule.norm_eq_iInf_iff_real_inner_eq_zero`，并将秩条件$\operatorname{rank}(X^{\mathsf T}X) = \operatorname{rank} X$表述为`Matrix.rank_transpose_mul_self`。对于@prop:ols-hat-properties，$H^2 = H$是谓词`IsIdempotentElem`，迹步骤为`Matrix.trace_mul_comm`。Mathlib将两个实随机变量的协方差定义为`ProbabilityTheory.covariance`；@thm:ols-moments的矩阵形式需要对元素进行封装。Lean模块`Math3/P2/Ch10LeastSquares.lean`将证明这些内容，以及@thm:ols-normal-inference、@thm:ols-loocv-shortcut和@thm:ols-ridge-mse，这些内容在Mathlib中没有对应项。
