# Eureka research index

Individual preprints, proofs and reproducibility files are archived in separate repositories. Each link below points to a tagged public version.

每项成果独立建仓。这里仅列已完成本轮核查的公开版本。各论文的核验范围以正文和仓库说明为准。

## [The exact last-gradient exponent under relative error](https://github.com/vivilfollow925925-bit/relative-error-last-gradient)

相对梯度误差下，预定步长的末次真实梯度平方具有精确衰减指数。

The least exponent loss for prescribed schedules with a normalized length budget is $1-\sqrt{1-\delta^2}$. Lean 4 proof of the least loss exponent and separate mathematical proofs of the feedback extensions.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/blob/v1.0.1/paper/last-gradient.pdf) · [Release v1.0.1](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/releases/tag/v1.0.1) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/blob/v1.0.1/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/commit/4ecb21ad9f79e09fbaaff089535c47fa20c47b3d)

## [The sharp objective exponent for gradient descent with relative errors](https://github.com/vivilfollow925925-bit/relative-error-objective)

固定正相对误差下，仅靠选择非负步长不能恢复目标函数值的收敛指数。有总步长预算时，固定可逆的梯度变换就能造成这一损失。

For fixed positive relative error below one, the exponent is $\sqrt{1-\delta^2}$, even for the best visited point. Lean 4 verifies the constant-step upper bound and both pathwise budget bounds, including an invertible Lipschitz construction. The unrestricted lower bound has a mathematical proof.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-objective/blob/v1.1.0/paper/objective.pdf) · [Release v1.1.0](https://github.com/vivilfollow925925-bit/relative-error-objective/releases/tag/v1.1.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-objective/blob/v1.1.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-objective/commit/b033a8d97db4f294e0dd792a481b08fe55397f88)

## [When does interaction help robust mean estimation from short messages?](https://github.com/vivilfollow925925-bit/robust-mean-short-messages)

未知篡改预算时，两个批次的区间问卷已达到任意多轮的最优误差量级。论文还给出事先知道预算分档的精确收益。

The price of adapting to message replacement depends on the alphabet, interval count and the number of budget hints. Mathematical upper and lower bounds, exact finite checks and one-batch simulations.

[Paper](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/blob/v1.0.1/paper/messages.pdf) · [Release v1.0.1](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/releases/tag/v1.0.1) · [中文说明](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/blob/v1.0.1/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/commit/c981468c8b4ef933d9f7b428328f0cb7a26f1f21)

## [What can targeted deletion hide? Adaptive mean inference with trusted data](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference)

随机标记位置和看完数据再选位置，可能需要完全不同的置信区间宽度。

Matched point and confidence profiles for unknown moments, scales and contamination with trusted observations. Mathematical proofs, reference estimators and exact finite-sample arithmetic.

[Paper](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/blob/v1.0.1/paper/inference.pdf) · [Release v1.0.1](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/releases/tag/v1.0.1) · [中文说明](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/blob/v1.0.1/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/commit/76f4ea17090157cc6af7d363719c0b686679aa88)

## [Sharp Wasserstein stability for Samuels' lower tail inequality](https://github.com/vivilfollow925925-bit/samuels-stability)

等均值、余量不小于共同均值时求出最佳全局常数，并算出正均值下每个最优分支的局部斜率。

A sharp global transport bound at equal means, its crossover and local slopes for arbitrary positive parameters. Mathematical analysis, exact convolution, symbolic differentiation and rational tests.

[Paper](https://github.com/vivilfollow925925-bit/samuels-stability/blob/v1.0.1/paper/stability.pdf) · [Release v1.0.1](https://github.com/vivilfollow925925-bit/samuels-stability/releases/tag/v1.0.1) · [中文说明](https://github.com/vivilfollow925925-bit/samuels-stability/blob/v1.0.1/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/samuels-stability/commit/0ef09f061a5e8157b71b3a3d4045fe61a74993b3)

## [Three stability moduli for Samuels' inequality](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli)

比较分布接近三类目标的程度，刻画维数、概率差和余量共同变化时的临界现象。

Joint bounds for continuous templates, vertices and exact optimizers, with an explicit transition at relative slack one half. Mathematical analysis, an independent derivation of the absolute constants, and rational and symbolic checks.

[Paper](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/blob/v1.0.1/paper/moduli.pdf) · [Release v1.0.1](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/releases/tag/v1.0.1) · [中文说明](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/blob/v1.0.1/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/commit/c28c468c5136a680e39722d86319bec226ddea0d)

## [When does feedback help gradient descent with relative errors?](https://github.com/vivilfollow925925-bit/relative-error-feedback)

固定起点条件，边走边调步长能改善末次真实梯度平方的收敛指数。第二版合并前两篇优化稿，并给出误差和初始条件同时变化时的界。

Under a squared-distance bound, the last squared-gradient exponents are $2\beta$ and $1+\beta$ for prescribed and feedback steps, where $\beta=\sqrt{1-\delta^2}$. For a total length limit the estimates for prescribed and private lists are uniform in the error level. Lean checks two upper estimates and selected conditional steps of the lower bounds. The full proofs are in the paper.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-feedback/blob/v2.0.0/paper/feedback.pdf) · [Release v2.0.0](https://github.com/vivilfollow925925-bit/relative-error-feedback/releases/tag/v2.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-feedback/blob/v2.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-feedback/commit/3240299b4853c5e43c7308acf0303eff990e0cc0)

## [The price of missing the initial gap in gradient descent with norm feedback](https://github.com/vivilfollow925925-bit/relative-error-norm-feedback)

只看报出的坡度大小时，初始高度差知道得有多准，会改变最坏代价。第二版还给出私下随机停止的精确期望界和小误差下的确定性常数。

The paper gives the exact minimax expectation for private stopping at every horizon. It also quantifies the deterministic cost of missing the initial gap at both ends of the relative error range. Fifteen Lean modules audit 92 declarations. The full lower constructions and limit arguments rely on the written proofs.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-norm-feedback/blob/v2.0.0/paper/norm-feedback.pdf) · [Release v2.0.0](https://github.com/vivilfollow925925-bit/relative-error-norm-feedback/releases/tag/v2.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-norm-feedback/blob/v2.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-norm-feedback/commit/9f16fc44c60a717d362718b37c8e3cf529e75c9d)

## [How much randomness does inexact gradient descent need?](https://github.com/vivilfollow925925-bit/relative-error-randomness)

提前私下抽一张步长表，多少张才够用？本文给出选择数量、平均随机位数与最坏保证之间的关系。单步不超过 1 时，还能计算一个给定概率分布能达到的最优量级。

For a fixed positive relative error and $m$ possible lists with a horizon and length budget of $n$, the normalized last squared gradient has minimax order $n^{-\beta}m^{-(1-\beta)}$ for $m\le n$, where $\beta=\sqrt{1-\delta^2}$. A common objective suffices for each law. Lean verifies the support upper bound and parts of the lower arguments. Four finite examples have exact primal and dual checks.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-randomness/blob/v1.0.0/paper/randomness.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/relative-error-randomness/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-randomness/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-randomness/commit/5b65efff62c9aa35e39abaf3a9ece9278737a89b)

## [When do two step lengths beat one in inexact gradient descent?](https://github.com/vivilfollow925925-bit/relative-error-alternating-steps)

只看报告模长、已知初始目标差距，两边都可以停。当相对误差上限超过约 13.968% 时，交替两种步长可以严格改善整个单步长类的最优渐近常数。

We determine the exact leading constant for deterministic rules using at most one positive length per history. For a length budget equal to the horizon, an explicit pair attains the general lower bound through 15.3% error. Lean checks include two rational pair bounds and a finite threshold argument.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-alternating-steps/blob/v1.0.0/paper/alternating.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/relative-error-alternating-steps/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-alternating-steps/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-alternating-steps/commit/dcca65fd9314d0ba4a5152484b1f4113359913d6)

## [How short can an honest confidence set be at a given observation law?](https://github.com/vivilfollow925925-bit/pointwise-robust-inference)

在污染数据下研究总体均值的置信区间。要求对整个模型保证覆盖率，再问在某个观测分布下，区间还能有多短。常值样本有精确的有限样本公式。

Pointwise width limits for honest mean inference under contamination, including exact diameter quantiles at constant inputs. The analytic results distinguish a preassigned center from one rule that works at all centers. Lean checks cover selected coverage and interval arguments.

[Paper](https://github.com/vivilfollow925925-bit/pointwise-robust-inference/blob/v1.0.0/paper/pointwise.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/pointwise-robust-inference/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/pointwise-robust-inference/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/pointwise-robust-inference/commit/bacc42b0ca04de329527488f739b0e6ad78e5a3c)

## [Occupancy from repeated surveys under heterogeneous detection](https://github.com/vivilfollow925925-bit/occupancy-repeated-surveys)

从重复调查估计有鸟地点的比例，给出探测率很低时的误差界、每个更长预测期的联合保证，以及允许少数地点低于探测门槛时的精确识别结果。

Minimax estimation of the positive mass of a binomial mixture under a conditional tail bound, with simultaneous extrapolation to every longer horizon. A separate threshold model yields sharp occupancy diameters. The illustration uses aggregate mallard counts. Lean checks cover selected finite-mixture and three-visit results.

[Paper](https://github.com/vivilfollow925925-bit/occupancy-repeated-surveys/blob/v1.0.0/paper/occupancy.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/occupancy-repeated-surveys/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/occupancy-repeated-surveys/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/occupancy-repeated-surveys/commit/36441033d610e416b8feed6ce583d4fbc9155e44)

## [How many dimensions does slow inexact gradient descent need?](https://github.com/vivilfollow925925-bit/relative-error-dimension)

固定维数时，单位步长的末次真实梯度平方恢复到反比量级。要维持与不限制维数时同阶的慢速，所需维数恰好是迭代次数的对数量级。

For fixed positive relative error below one, attaining a constant fraction of the dimension-free worst-case rate with unit steps requires order log n dimensions. A matching example works against every prescribed list within the length budget. Lean checks cover the finite Gram matrix estimate.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-dimension/blob/v1.0.0/paper/dimension.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/relative-error-dimension/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-dimension/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-dimension/commit/ea85e319075f3b45813a8cb03471ad220afb1f09)

## Research status

These are research preprints. The repositories describe the precise scope of machine proofs, mathematical checks, and numerical tests separately. Public release dates document when a version was shared. They do not establish peer review or priority.
