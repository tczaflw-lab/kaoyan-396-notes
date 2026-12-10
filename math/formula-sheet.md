# 数学公式速查

> 只收录 396 高频公式，考前翻这一页就够。每个公式后面跟一句使用场景。

## 极限与等价无穷小

- $\lim_{x \to 0} \dfrac{\sin x}{x} = 1$
- $\lim_{x \to \infty} \left(1 + \dfrac{1}{x}\right)^x = e$
- 当 $x \to 0$：$\sin x \sim x$，$\tan x \sim x$，$\ln(1+x) \sim x$，$e^x - 1 \sim x$
- $1 - \cos x \sim \dfrac{x^2}{2}$
- 使用前提：乘除可换，加减慎换，先通分再判断。

## 导数

- $(x^n)' = n x^{n-1}$
- $(\ln x)' = \dfrac{1}{x}$，$(e^x)' = e^x$
- 乘积：$(uv)' = u'v + uv'$
- 商：$\left(\dfrac{u}{v}\right)' = \dfrac{u'v - uv'}{v^2}$
- 复合：$y = f(g(x))$，则 $y' = f'(g(x)) \cdot g'(x)$
- 极值判定：$f'(x_0)=0$ 且 $f''(x_0)>0$ 为极小值，$f''(x_0)<0$ 为极大值。

## 积分

- $\displaystyle\int x^n \, dx = \dfrac{x^{n+1}}{n+1} + C \quad (n \ne -1)$
- $\displaystyle\int \dfrac{1}{x} \, dx = \ln|x| + C$
- $\displaystyle\int e^x \, dx = e^x + C$
- 分部积分：$\displaystyle\int u \, dv = uv - \int v \, du$
- 定积分求面积：$S = \displaystyle\int_a^b |f(x) - g(x)| \, dx$

## 线性代数

- 二阶行列式：$\begin{vmatrix} a & b \\ c & d \end{vmatrix} = ad - bc$
- 二阶逆矩阵：$\begin{pmatrix} a & b \\ c & d \end{pmatrix}^{-1} = \dfrac{1}{ad-bc}\begin{pmatrix} d & -b \\ -c & a \end{pmatrix}$
- 矩阵可逆 $\iff$ 行列式不为 0 $\iff$ 满秩。
- 特征值性质：$\lambda_1 + \lambda_2 = \operatorname{tr}(A)$，$\lambda_1 \lambda_2 = |A|$。

## 概率

- $P(A \cup B) = P(A) + P(B) - P(A \cap B)$
- 条件概率：$P(A \mid B) = \dfrac{P(A \cap B)}{P(B)}$
- 全概率：$P(B) = \sum_i P(A_i) P(B \mid A_i)$
- $E(aX + b) = aE(X) + b$，$D(aX + b) = a^2 D(X)$
- 二项分布：$E(X) = np$，$D(X) = np(1-p)$
