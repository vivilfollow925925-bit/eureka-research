# Eureka research index

Individual preprints, proofs and reproducibility files are archived in separate repositories. Each link below points to a tagged public version.

每项成果独立建仓。这里仅列已完成本轮核查的公开版本。各论文的核验范围以正文和仓库说明为准。

## [The exact last-gradient exponent under relative error](https://github.com/vivilfollow925925-bit/relative-error-last-gradient)

相对梯度误差下，预定步长的末次真实梯度平方具有精确衰减指数。

The least exponent loss for prescribed schedules with a normalized length budget is $1-\sqrt{1-\delta^2}$. Lean 4 proof of the least loss exponent and separate mathematical proofs of the feedback extensions.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/blob/v1.0.0/paper/last-gradient.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-last-gradient/commit/5579cb89b0b70fb92f63a03f2ad6af19aaec12e7)

## [The sharp objective exponent for gradient descent with relative errors](https://github.com/vivilfollow925925-bit/relative-error-objective)

衡量目标函数值时，即便自适应选择任意非负步长，固定的相对误差仍会造成最坏收敛指数损失。

For fixed positive relative error below one, the exponent is $\sqrt{1-\delta^2}$, even for the best visited point. Lean 4 verifies the upper bound. The mathematical lower bounds include randomized feedback and unrestricted step lengths.

[Paper](https://github.com/vivilfollow925925-bit/relative-error-objective/blob/v1.0.0/paper/objective.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/relative-error-objective/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/relative-error-objective/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/relative-error-objective/commit/94859fdf0d4279e824508ebbaed1ca93e0cd604a)

## [When does interaction help robust mean estimation from short messages?](https://github.com/vivilfollow925925-bit/robust-mean-short-messages)

未知篡改预算时，两个批次的区间问卷已达到任意多轮的最优误差量级。论文还给出事先知道预算分档的精确收益。

The price of adapting to message replacement depends on the alphabet, interval count and the number of budget hints. Mathematical upper and lower bounds, exact finite checks and one-batch simulations.

[Paper](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/blob/v1.0.0/paper/messages.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/robust-mean-short-messages/commit/21f62919766486c35a0c65831bea3a7a9531827c)

## [What can targeted deletion hide? Adaptive mean inference with trusted data](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference)

随机标记位置和看完数据再选位置，可能需要完全不同的置信区间宽度。

Matched point and confidence profiles for unknown moments, scales and contamination with trusted observations. Mathematical proofs, reference estimators and exact finite-sample arithmetic.

[Paper](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/blob/v1.0.0/paper/inference.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/adaptive-contamination-inference/commit/952a73fe240e7e91a24d4a770a6a0bc62e09d454)

## [Sharp Wasserstein stability for Samuels' lower tail inequality](https://github.com/vivilfollow925925-bit/samuels-stability)

等均值、余量不小于共同均值时求出最佳全局常数，并算出正均值下每个最优分支的局部斜率。

A sharp global transport bound at equal means, its crossover and local slopes for arbitrary positive parameters. Mathematical analysis, exact convolution, symbolic differentiation and rational tests.

[Paper](https://github.com/vivilfollow925925-bit/samuels-stability/blob/v1.0.0/paper/stability.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/samuels-stability/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/samuels-stability/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/samuels-stability/commit/dd98308492c239c515e8225c7336303b28a91d2a)

## [Three stability moduli for Samuels' inequality](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli)

比较分布接近三类目标的程度，刻画维数、概率差和余量共同变化时的临界现象。

Joint bounds for continuous templates, vertices and exact optimizers, with an explicit transition at relative slack one half. Mathematical analysis, an independent derivation of the absolute constants, and rational and symbolic checks.

[Paper](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/blob/v1.0.0/paper/moduli.pdf) · [Release v1.0.0](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/releases/tag/v1.0.0) · [中文说明](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/blob/v1.0.0/README.zh.md) · [Commit](https://github.com/vivilfollow925925-bit/samuels-uniform-moduli/commit/1a3b8d5c75e24ca8a18784dc19f2988846403ef0)

## Research status

These are AI-assisted research drafts. The repositories describe the precise scope of machine proofs, mathematical checks, and numerical tests separately. Public release dates document when a version was shared. They do not establish peer review or priority.
