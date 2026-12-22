### 17.1 有限交换群上的特征

设 $(G, +)$ 为有限交换群，$N = |G|$。记 $\mathbb{C}^G$ 为从 $G$ 到 $\mathbb{C}$ 的全体函数构成的线性空间。对每个 $t \in G$，令 $\delta_t(x) = [x = t]$，则

$$
f = \sum_{t \in G} f(t) \delta_t
$$

这给出了 $\mathbb{C}^G$ 的一组基。若将 $f$ 的自变量平移 $y$，则 $\delta_t(x + y) = \delta_{t - y}(x)$，即平移将这些基向量作了一个置换。

能否另取一组基，使得任意平移均只将每个基向量乘以一个常数？

#### 定义 17.1.1 (特征, 对偶群)

记 $\mathcal{S}^1 = \{z \in \mathbb{C} \mid |z| = 1\}$，其上的运算为复数乘法。称群同态 $\chi : G \to \mathcal{S}^1$ 为 $G$ 的一个 **特征 (character)**。换言之，有

$$
\chi(x + y) = \chi(x) \chi(y), \quad \forall x, y \in G
$$

在逐点乘法下，$G$ 的全体特征构成一个交换群，称为 $G$ 的 **对偶群 (dual group)**，记作 $\widehat{G}$。其中单位元为恒等于 $1$ 的函数，称为**平凡特征**。注意到

$$
\chi(-x) = \chi(x)^{-1} = \overline{\chi(x)}, \quad \chi(x)^N = \chi(Nx) = \chi(0) = 1
$$

故任一特征的取值均为 $N$ 次单位根。

特别地，固定 $y \in G$，则 $\chi(x + y) = \chi(y) \chi(x)$。故每个特征均满足上述要求。下面说明这些特征恰好构成一组基。

#### 命题 17.1.2 (有限交换群的特征)

> 由 **定理 6.2.10**，可固定一个同构 $G \cong \displaystyle\prod_{i = 1}^k \mathbb{Z}_{n_i}$，其中 $n_i \in \mathbb{N}_+$。以下将 $G$ 中的元素与其在此同构下的像等同。记 $\omega_m = e^{\frac{2 \pi \text{i}}{m}}$，则 $G$ 的全部特征恰为
> $$
> \chi_a(x) = \prod_{i = 1}^k \omega_{n_i}^{a_i x_i}, \quad a = (a_1, \cdots, a_k) \in G
> $$
> 且 $a \mapsto \chi_a$ 给出 $G$ 到 $\widehat{G}$ 的一个同构。

_Proof._ 由于 $\omega_{n_i}^{n_i} = 1$，上式与各坐标代表元的选取无关。由指数的运算法则，$\chi_a$ 为特征，且 $\chi_{a + b} = \chi_a \chi_b$。

反之，任给 $\chi \in \widehat{G}$，记 $c_i$ 为第 $i$ 个标准基向量。由 $n_i c_i = 0$ 可知 $\chi(c_i)^{n_i} = 1$，故存在唯一的 $a_i \in \mathbb{Z}_{n_i}$ 使得 $\chi(c_i) = \omega_{n_i}^{a_i}$。于是

$$
\chi(x) = \chi \left( \sum_{i = 1}^k x_i c_i \right) = \prod_{i = 1}^k \chi(c_i)^{x_i} = \prod_{i = 1}^k \omega_{n_i}^{a_i x_i} = \chi_a(x)
$$

故上述同态为双射，特别地，$|\widehat{G}| = \displaystyle\prod_{i = 1}^k n_i = N$。

> _Rmk._ 一旦固定上述表示，就有 $\chi_a(x) = \chi_x(a)$，因为对每个 $i$ 都有 $a_i x_i = x_i a_i$。这里用到了所选的同构 $G \cong \widehat{G}$。在一般的记号下，$\chi$ 是函数，$x$ 是群元素，二者的地位并不相同。

以下固定这一同构，用 $x, y$ 表示自变量，用 $a, b$ 为特征编号。例如

$$
\begin{aligned}
G = \mathbb{Z}_M &\quad \Rightarrow \quad \chi_a(x) = \omega_M^{ax} \\
G = \mathbb{Z}_2^n &\quad \Rightarrow \quad \chi_a(x) = (-1)^{\sum_{i = 1}^n a_i x_i}
\end{aligned}
$$

#### 定义 17.1.3 (函数空间上的内积)

用 $U(G)$ 表示 $G$ 上的均匀分布。任给 $h \in \mathbb{C}^G$，记

$$
\mathbb{E}_x[h(x)] = \frac{1}{N} \sum_{x \in G} h(x)
$$

以下 $\mathbb{E}_x, \mathbb{P}_x$ 表示均匀选取 $x$，$\mathbb{E}_{x, y}, \mathbb{P}_{x, y}$ 表示独立均匀选取 $x, y$。而 $\mathbb{E}[h(X)]$ 按随机变量 $X$ 的分布取期望。当 $X \sim U(G)$ 时，二者给出的期望相同。

在 $\mathbb{C}^G$ 上定义内积

$$
\langle f, g \rangle = \mathbb{E}_x[f(x) \overline{g(x)}] = \frac{1}{N} \sum_{x \in G} f(x) \overline{g(x)}
$$

此内积关于第一个变量**线性**，关于第二个变量**共轭线性**。由于 $|\chi_a(x)| = 1$，有 $\langle \chi_a, \chi_a \rangle = 1$。这也是在内积的定义中除以 $N$ 的好处。

#### 引理 17.1.4 (非平凡特征的均值)

> 任给 $a \in G$，有 $\mathbb{E}_x[\chi_a(x)] = [a = 0]$。

_Proof._ 若 $a = 0$ 则显然。否则取 $y \in G$ 使得 $\chi_a(y) \neq 1$。由于 $x \mapsto x + y$ 为双射，有

$$
\mathbb{E}_x[\chi_a(x)] = \mathbb{E}_x[\chi_a(x + y)] = \chi_a(y) \mathbb{E}_x[\chi_a(x)]
$$

故 $\mathbb{E}_x[\chi_a(x)] = 0$。

> _Rmk._ 也可由 **命题 17.1.2** 直接计算。取 $i$ 使得 $a_i \neq 0$，令 $r = \omega_{n_i}^{a_i}$。固定其余各坐标，对第 $i$ 个坐标取平均时出现因子
> $$
> \frac{1}{n_i} \sum_{t = 0}^{n_i - 1} r^t = \frac{1 - r^{n_i}}{n_i(1 - r)} = 0
> $$

#### 定理 17.1.5 (特征的正交性)

> $\{\chi_a\}_{a \in G}$ 为 $\mathbb{C}^G$ 的一组标准正交基。

_Proof._ 由于 $\chi_a \overline{\chi_b} = \chi_a \chi_{-b} = \chi_{a - b}$，由 **引理 17.1.4** 可知

$$
\langle \chi_a, \chi_b \rangle = \mathbb{E}_x[\chi_{a - b}(x)] = [a = b]
$$

又 $|\widehat{G}| = N = \dim \mathbb{C}^G$，故得证。

### 17.2 Fourier 展开与内积

#### 定义 17.2.1 (离散 Fourier 变换)

由 **定理 17.1.5**，对任意 $f \in \mathbb{C}^G$，存在唯一的 $\hat{f} \in \mathbb{C}^G$ 使得

$$
f(x) = \sum_{a \in G} \hat{f}(a) \chi_a(x), \quad \forall x \in G
$$

称 $\hat{f}$ 为 $f$ 的 **离散 Fourier 变换 (discrete Fourier transform)**，称 $\hat{f}(a)$ 为 $f$ 在 $a$ 处的 **Fourier 系数**。上式由 $\hat{f}$ 恢复 $f$，称为 **Fourier 逆变换**。

将展开式中的求和下标改记为 $b$，两侧与 $\chi_a$ 作内积即得

$$
\langle f, \chi_a \rangle = \sum_{b \in G} \hat{f}(b) \langle \chi_b, \chi_a \rangle = \hat{f}(a)
$$

故 $\hat{f}(a) = \mathbb{E}_x[f(x) \overline{\chi_a(x)}]$。特别地，$\hat{f}(0) = \mathbb{E}_x[f(x)]$。

由内积关于第一个变量线性可知，任给 $c, d \in \mathbb{C}$，有 $\widehat{cf + dg} = c \hat{f} + d \hat{g}$。

> _Rmk._ 取 $f = 1$ 及 $f = \delta_t$，分别得到
> $$
> \hat{1}(a) = [a = 0], \quad \widehat{\delta_t}(a) = \frac{1}{N} \overline{\chi_a(t)}
> $$
> 前者本身就是一个基向量，后者在每个基向量上的系数的模均为 $\dfrac{1}{N}$。

#### 命题 17.2.2 (Plancherel 等式, Parseval 等式)

> 任给 $f, g \in \mathbb{C}^G$，有
> $$
> \langle f, g \rangle = \sum_{a \in G} \hat{f}(a) \overline{\hat{g}(a)} = N \langle \hat{f}, \hat{g} \rangle
> $$
> 特别地，$\mathbb{E}_x[|f(x)|^2] = \displaystyle\sum_{a \in G} |\hat{f}(a)|^2$。

_Proof._ 将 $f, g$ 按上述标准正交基展开，有

$$
\begin{aligned}
\langle f, g \rangle &= \sum_{a, b \in G} \hat{f}(a) \overline{\hat{g}(b)} \langle \chi_a, \chi_b \rangle \\
&= \sum_{a \in G} \hat{f}(a) \overline{\hat{g}(a)}
\end{aligned}
$$

第一式称作 **Plancherel 等式**，也称 **广义 Parseval 等式**。令 $g = f$ 即得第二式，称作 **Parseval 等式**。

> _Rmk._ 左侧是两个函数的内积，右侧是它们在标准正交基下的坐标逐项相乘（第二项取共轭）再**求和**。若对坐标也用 **定义 17.1.3** 中的内积，就又除了一次 $N$，故有 $\langle f, g \rangle = N \langle \hat{f}, \hat{g} \rangle$。

#### 命题 17.2.3 (期望, 方差与协方差)

> 设 $f, g : G \to \mathbb{R}$，$X \sim U(G)$，则
> $$
> \begin{aligned}
> \mathbb{E}[f(X)] &= \hat{f}(0) \\
> \text{Var}(f(X)) &= \sum_{a \in G, a \neq 0} |\hat{f}(a)|^2 \\
> \text{Cov}(f(X), g(X)) &= \sum_{a \in G, a \neq 0} \hat{f}(a) \overline{\hat{g}(a)}
> \end{aligned}
> $$

_Proof._ 由于 $\chi_0 = 1$，有 $\hat{f}(0) = \langle f, 1 \rangle = \mathbb{E}[f(X)]$。又 $f, g$ 均为实值函数，故由 **命题 17.2.2** 可知

$$
\begin{aligned}
\text{Cov}(f(X), g(X)) &= \mathbb{E}[f(X) g(X)] - \mathbb{E}[f(X)] \mathbb{E}[g(X)] \\
&= \langle f, g \rangle - \hat{f}(0) \overline{\hat{g}(0)} \\
&= \sum_{a \in G, a \neq 0} \hat{f}(a) \overline{\hat{g}(a)}
\end{aligned}
$$

令 $g = f$ 即得方差的表达式。

> _Rmk._ 将 $f(X)$ 中心化，恰好是从 $f$ 的展开式中删去常数项。事实上，有
> $$
> f(x) - \mathbb{E}[f(X)] = \sum_{a \in G, a \neq 0} \hat{f}(a) \chi_a(x)
> $$
> 因而方差就是 $f$ 到常值函数构成的子空间的距离的平方。这里 $X$ 的均匀性保证了 $\mathbb{E}[f(X)]$ 等于常数项。

### 17.3 卷积与逐点乘积

展开 $f, g$ 后，计算它们的逐点乘积只需知道 $\chi_a \chi_b = \chi_{a + b}$。反过来，若先将同一下标处的两个系数相乘，再由所得系数还原出一个函数，得到的是什么？

#### 定义 17.3.1 (卷积)

任给 $f, g \in \mathbb{C}^G$，记

$$
\begin{aligned}
(f \circ g)(x) &= \mathbb{E}_y[f(y) g(x - y)] = \frac{1}{N} \sum_{y \in G} f(y) g(x - y) \\
(f * g)(x) &= \sum_{y \in G} f(y) g(x - y)
\end{aligned}
$$

二者分别为取平均与求和形式的 **卷积 (convolution)**，有 $f * g = N(f \circ g)$。二者均为双线性映射，且将 $y$ 换为 $x - y$ 即知均满足交换律。

例如，$(f * \delta_t)(x) = f(x - t)$，而 $(f \circ \delta_t)(x) = \dfrac{1}{N} f(x - t)$。

#### 引理 17.3.2 (特征的卷积)

> 任给 $a, b \in G$，有 $\chi_a \circ \chi_b = [a = b] \chi_b$。

_Proof._ 由 $\chi_b(x - y) = \chi_b(x) \overline{\chi_b(y)}$ 及 **定理 17.1.5** 可得

$$
\begin{aligned}
(\chi_a \circ \chi_b)(x) &= \frac{1}{N} \sum_{y \in G} \chi_a(y) \chi_b(x - y) \\
&= \chi_b(x) \frac{1}{N} \sum_{y \in G} \chi_a(y) \overline{\chi_b(y)} \\
&= \chi_b(x) \langle \chi_a, \chi_b \rangle \\
&= [a = b] \chi_b(x)
\end{aligned}
$$

#### 定理 17.3.3 (卷积定理)

> 任给 $f, g \in \mathbb{C}^G$，有
> $$
> \widehat{f \circ g} = \hat{f} \cdot \hat{g}, \quad \widehat{f \cdot g} = \hat{f} * \hat{g}
> $$
> 其中 $\cdot$ 表示逐点乘法。

_Proof._ 由 **引理 17.3.2**，对特征作卷积时，仅下标相同的项保留下来，故

$$
\begin{aligned}
f \circ g &= \sum_{a, b \in G} \hat{f}(a) \hat{g}(b) (\chi_a \circ \chi_b) \\
&= \sum_{a \in G} \hat{f}(a) \hat{g}(a) \chi_a
\end{aligned}
$$

对特征作逐点乘法时，下标之和相同的项应合并。令 $c = a + b$，则

$$
\begin{aligned}
f \cdot g &= \sum_{a, b \in G} \hat{f}(a) \hat{g}(b) \chi_{a + b} \\
&= \sum_{c \in G} \left( \sum_{a \in G} \hat{f}(a) \hat{g}(c - a) \right) \chi_c
\end{aligned}
$$

分别比较系数即得。特别地，第二式中的内层和来自合并同类项，故取求和形式的卷积。

> _Rmk._ 再看 **命题 17.2.3**。取 $c = 0$，则
> $$
> \mathbb{E}_x[f(x) g(x)] = \widehat{f \cdot g}(0) = \sum_{a \in G} \hat{f}(a) \hat{g}(-a)
> $$
> 若 $g$ 为实值函数，则由定义有 $\hat{g}(-a) = \overline{\hat{g}(a)}$。再减去 $a = 0$ 一项，恰好得到协方差的表达式。

#### 命题 17.3.4 (连续两次作 Fourier 变换)

> 沿用 **命题 17.1.2** 中的同构，将 $\hat{f}$ 也视作 $G$ 上的函数，则
> $$
> \widehat{\hat{f}}(x) = \frac{1}{N} f(-x)
> $$

_Proof._ 由于 $\overline{\chi_x(a)} = \chi_a(-x)$，由 Fourier 逆变换可知

$$
\widehat{\hat{f}}(x) = \frac{1}{N} \sum_{a \in G} \hat{f}(a) \overline{\chi_x(a)} = \frac{1}{N} \sum_{a \in G} \hat{f}(a) \chi_a(-x) = \frac{1}{N} f(-x)
$$

> _Rmk._ 例如在 $\mathbb{Z}_2^n$ 上，$-x = x$，但仍有 $\widehat{\hat{f}} = 2^{-n} f$。取 $f = 1$，第一次变换得到 $\delta_0$，第二次得到常值函数 $2^{-n}$。

### 17.4 概率分布的 Fourier 变换

设 $X$ 取值于 $G$，记 $P_X(x) = \mathbb{P}(X = x)$，简记 $P = P_X$。任给 $h \in \mathbb{C}^G$，有

$$
\mathbb{E}[h(X)] = \sum_{x \in G} P(x) h(x) = \mathbb{E}_x[N P(x) h(x)]
$$

例如 $P$ 为均匀分布时，$P(x) = \dfrac{1}{N}$，故上式右侧恰为 $\mathbb{E}_x[h(x)]$。一般地，若仍希望对自变量均匀取平均，就要先将 $h(x)$ 乘以 $N P(x)$。

#### 定义 17.4.1 (求和形式的 Fourier 变换)

在上式中取 $h = \overline{\chi_a}$，得到

$$
\mathbb{E}[\overline{\chi_a(X)}] = \sum_{x \in G} P(x) \overline{\chi_a(x)} = \widehat{N P}(a)
$$

为此，任给 $f \in \mathbb{C}^G$，记

$$
\mathcal{F} f(a) = \sum_{x \in G} f(x) \overline{\chi_a(x)} = N \hat{f}(a)
$$

于是对 $X \sim P$ 有

$$
\mathcal{F} P(a) = \widehat{N P}(a) = \mathbb{E}[\overline{\chi_a(X)}]
$$

以下对概率分布及其差通常采用这一记号。设 $U = U(G)$，则

$$
\mathcal{F} P(0) = 1, \quad \mathcal{F} U(a) = [a = 0], \quad \mathcal{F} \delta_t(a) = \overline{\chi_a(t)}
$$

> _Rmk._ 若将 $P$ 直接视作 $G$ 上的函数，则 $\hat{P}(0) = \mathbb{E}_x[P(x)] = \dfrac{1}{N}$。另一方面，$\mathcal{F} P(0) = \displaystyle\sum_{x \in G} P(x) = 1$。两者分别为各点概率的平均值与总和。

#### 命题 17.4.2 (求和形式的逆变换与 Parseval 等式)

> 任给 $f \in \mathbb{C}^G$，有
> $$
> f(x) = \frac{1}{N} \sum_{a \in G} \mathcal{F} f(a) \chi_a(x), \quad \sum_{x \in G} |f(x)|^2 = \frac{1}{N} \sum_{a \in G} |\mathcal{F} f(a)|^2
> $$

_Proof._ 将 **定义 17.2.1** 及 **命题 17.2.2** 中的 $\hat{f}(a)$ 换为 $\dfrac{1}{N} \mathcal{F} f(a)$ 即得。

> _Rmk._ 两种写法中均只在正变换与逆变换之一除以 $N$。若两次各除以 $\sqrt{N}$，记 $\tilde{f} = \sqrt{N} \hat{f}$，则
> $$
> \tilde{f}(a) = \frac{1}{\sqrt{N}} \sum_{x \in G} f(x) \overline{\chi_a(x)}, \quad f(x) = \frac{1}{\sqrt{N}} \sum_{a \in G} \tilde{f}(a) \chi_a(x)
> $$
> 此时 $\displaystyle\sum_{a \in G} |\tilde{f}(a)|^2 = \displaystyle\sum_{x \in G} |f(x)|^2$，所得变换为酉变换。

#### 命题 17.4.3 (独立和的分布)

> 设 $X, Y$ 为取值于 $G$ 的独立随机变量，则
> $$
> P_{X + Y} = P_X * P_Y, \quad \mathcal{F} P_{X + Y} = \mathcal{F} P_X \cdot \mathcal{F} P_Y
> $$

_Proof._ 对任意 $z \in G$，由独立性可知

$$
\begin{aligned}
P_{X + Y}(z) &= \sum_{x \in G} \mathbb{P}(X = x, Y = z - x) \\
&= \sum_{x \in G} P_X(x) P_Y(z - x) = (P_X * P_Y)(z)
\end{aligned}
$$

另一方面，特征将加法变为乘法，故

$$
\begin{aligned}
\mathcal{F} P_{X + Y}(a) &= \mathbb{E}[\overline{\chi_a(X)} \cdot \overline{\chi_a(Y)}] \\
&= \mathbb{E}[\overline{\chi_a(X)}] \cdot \mathbb{E}[\overline{\chi_a(Y)}] \\
&= \mathcal{F} P_X(a) \mathcal{F} P_Y(a)
\end{aligned}
$$

> _Rmk._ 独立性仅在将联合分布或期望拆开时用到。事实上，任给 $f, g \in \mathbb{C}^G$，由 **定理 17.3.3** 均有
> $$
> \mathcal{F}(f * g) = N^2 \widehat{f \circ g} = (N \hat{f}) \cdot (N \hat{g}) = \mathcal{F} f \cdot \mathcal{F} g
> $$

#### 命题 17.4.4 (随机平移)

> 设 $Z$ 在 $G$ 上的分布为 $P$，$f \in \mathbb{C}^G$。令 $g(x) = \mathbb{E}[f(x - Z)]$，则
> $$
> g = f * P, \quad \hat{g}(a) = \hat{f}(a) \mathcal{F} P(a)
> $$

_Proof._ 由于 $g(x) = \displaystyle\sum_{z \in G} P(z) f(x - z)$，第一式成立。又 $f * P = f \circ (N P)$，故由 **定理 17.3.3** 可知

$$
\hat{g}(a) = \hat{f}(a) \widehat{N P}(a) = \hat{f}(a) \mathcal{F} P(a)
$$

也可以先看一个特征在随机平移下如何变化。对任意 $a \in G$，有

$$
\mathbb{E}[\chi_a(x - Z)] = \chi_a(x) \mathbb{E}[\overline{\chi_a(Z)}] = \mathcal{F} P(a) \chi_a(x)
$$

由期望的线性性，将 $f$ 按特征展开即得同一结论。特别地，$Z$ 恒为 $t$ 时，每个系数均乘以一个模为 $1$ 的数。若 $Z$ 均匀分布，则仅常数项保留下来。

> _Rmk._ 取 $G = \mathbb{Z}_2$。若 $Z \sim \text{Ber}(\delta)$，则 $g(x) = (1 - \delta) f(x) + \delta f(x \oplus 1)$。由于 $\mathcal{F} P(1) = 1 - 2 \delta$，有
> $$
> \hat{g}(0) = \hat{f}(0), \quad \hat{g}(1) = (1 - 2 \delta) \hat{f}(1)
> $$
> 即 $f(0), f(1)$ 的平均值不变，而二者之差乘以 $1 - 2 \delta$。

#### 引理 17.4.5 (概率之差与全变差距离的上界)

> 设 $P, Q$ 为 $G$ 上的概率分布，记 $D = P - Q$，则对任意 $x \in G$，有
> $$
> |P(x) - Q(x)| \leq \frac{1}{N} \sum_{a \in G, a \neq 0} |\mathcal{F} D(a)|
> $$
> 同时有
> $$
> \Delta_{\text{TV}}(P, Q) \leq \frac{1}{2} \sqrt{\sum_{a \in G, a \neq 0} |\mathcal{F} D(a)|^2}
> $$

_Proof._ 注意 $\mathcal{F} D(0) = 1 - 1 = 0$。由 **命题 17.4.2**，有

$$
D(x) = \frac{1}{N} \sum_{a \in G, a \neq 0} \mathcal{F} D(a) \chi_a(x)
$$

于是第一式由三角不等式即得。再由 **定义 11.2.1**、Cauchy 不等式及 **命题 17.4.2** 可知

$$
4 \Delta_{\text{TV}}(P, Q)^2 = \left( \sum_{x \in G} |D(x)| \right)^2 \leq N \sum_{x \in G} |D(x)|^2 = \sum_{a \in G, a \neq 0} |\mathcal{F} D(a)|^2
$$

> _Rmk._ 取 $Q = U(G)$，则上面两式中均可将 $\mathcal{F} D(a)$ 换成 $\mathcal{F} P(a)$。例如要说明每个 $x \in G$ 均有正概率出现，由第一式，只须证 $\displaystyle\sum_{a \in G, a \neq 0} |\mathcal{F} P(a)| < 1$。若要估计由一次观测区分两个分布的难易程度，则可直接使用第二式。

### 17.5 分布在平移下的变化

#### 例子 17.5.1 (linear seeded smudger)

设 $X_1, \cdots, X_n$ 相互独立且均服从 $\text{Ber} \left( \dfrac{1}{2} \right)$。现欲选取一组公开的正整数 $c_1, \cdots, c_n$，使得观察者看到

$$
Y_s = s + \sum_{i = 1}^n c_i X_i
$$

后，很难判断秘密 bit $s$ 取 $0$ 还是 $1$。具体地，希望 $\Delta_{\text{TV}}(P_{Y_0}, P_{Y_1})$ 尽可能小。

> _Rmk._ 令 $Z = Y_0$，则 $Y_1 = Z + 1$。故我们希望构造一个整数值随机变量，使得它的分布在平移一个单位后几乎不变。选取系数时还不知道哪些随机 bit 会泄露。

先取 $c_i = 2^{i - 1}$。由二进制表示的唯一性可知 $Y_0, Y_1$ 分别在 $\{0, \cdots, 2^n - 1\}$ 及 $\{1, \cdots, 2^n\}$ 上均匀分布。两个分布仅在两端点处不同，故

$$
\Delta_{\text{TV}}(P_{Y_0}, P_{Y_1}) = \frac{1}{2} (2^{-n} + 2^{-n}) = 2^{-n}
$$

若观察者还知道其中一部分 $X_i$ 的值，情形便有所不同。例如若 $X_1$ 泄露，观察者就能直接由 $Y_s - X_1$ 的奇偶性确定 $s$，此时两个条件分布的支撑集不交。

设泄露的位置预先固定，且与各随机 bit 的取值无关。记未泄露的下标集为 $S$，大小 $m = |S|$。减去已知的各项后，观察者看到的是

$$
s + Z, \quad Z = \sum_{i \in S} c_i X_i
$$

现在改为**独立均匀随机**地从 $[B] = \{1, \cdots, B\}$ 中选取 $C_1, \cdots, C_n$，且使其与各 $X_i$ 独立。这里要求 $S$ 预先固定，或与所有 $C_i, X_i$ 独立。记 $C = (C_1, \cdots, C_n)$。条件于 $S$ 及全部系数后，记

$$
d(C, S) = \Delta_{\text{TV}}(P_{Z + 1 \mid C, S}, P_{Z \mid C, S}), \quad Z = \sum_{i \in S} C_i X_i
$$

由于各系数独立同分布，对任一固定的 $S$，$d(C, S)$ 关于 $C$ 的分布仅依赖于 $m$，故可将未泄露的变量重新编号为 $1, \cdots, m$。

不妨设 $S = [m]$。固定全部系数 $C = c$，则 $Z = \displaystyle\sum_{i = 1}^m c_i X_i$。以下暂略去对 $C, S$ 的条件。注意到

$$
P_Z(t) = \frac{1}{2^m} \# \left\{ A \subset [m] \middle| \sum_{i \in A} c_i = t \right\}
$$

故 $Z$ 的分布实际上描述了 $c_1, \cdots, c_m$ 的各个子集和出现的频率。我们希望

$$
\Delta_{\text{TV}}(P_{Z + 1}, P_Z) = \frac{1}{2} \sum_{t \in \mathbb{Z}} |P_Z(t - 1) - P_Z(t)|
$$

尽可能小，直观上即希望这些子集和的分布足够平滑，使得将整个分布向右平移一个单位后几乎看不出变化。

直接考察各个子集和出现的次数似乎并不容易。不过，注意到 $Z$ 为若干独立随机变量之和，其分布可由卷积给出，而卷积在 Fourier 变换下恰好对应逐点乘法。故可先估计各 Fourier 系数，再由 **引理 17.4.5** 估计全变差距离。

取整数 $M > mB + 1$。由于 $Z, Z + 1$ 均取值于 $\{0, \cdots, mB + 1\}$，在此集合上模 $M$ 为单射，故可将二者视作 $\mathbb{Z}_M$ 上的随机变量而不改变其分布间的全变差距离。

记 $D_c = P_{Z + 1} - P_Z$。由 **引理 17.4.5** 可知

$$
d(c, S) \leq \frac{1}{2} \sqrt{\sum_{a \in \mathbb{Z}_M, a \neq 0} |\mathcal{F} D_c(a)|^2}
$$

故只需说明右侧的平方和足够小。

注意 $P_{Z + 1} = \delta_1 * P_Z, P_Z = \delta_0 * P_Z$，且各 $c_i X_i$ 相互独立，故

$$
\begin{aligned}
D_c &= (\delta_1 - \delta_0) * P_Z \\
&= (\delta_1 - \delta_0) * P_{c_1 X_1} * \cdots * P_{c_m X_m}
\end{aligned}
$$

又由于 $P_{c_i X_i} = \dfrac{1}{2}(\delta_0 + \delta_{c_i})$，记 $\omega_M = e^{\frac{2 \pi \text{i}}{M}}$，则由 **定义 17.4.1** 及 **命题 17.4.3** 可知

$$
\begin{aligned}
\mathcal{F} D_c(a) &= (\mathcal{F} \delta_1(a) - \mathcal{F} \delta_0(a)) \cdot \prod_{i = 1}^m \mathcal{F} P_{c_i X_i}(a) \\
&= (\omega_M^{-a} - 1) \prod_{i = 1}^m \frac{1 + \omega_M^{-a c_i}}{2}
\end{aligned}
$$

令 $r = \min(a, M - a)$，其中取代表元 $0 \leq a < M$。当 $r$ 很小时，平移一个单位引入的因子已经很小，因为

$$
|\omega_M^{-a} - 1| = 2 \sin \frac{\pi r}{M} \leq \frac{2 \pi r}{M}
$$

当 $r$ 较大时，则希望乘积中的因子足够小。每个因子均为单位圆上两点的中点，模至多为 $1$。但若 $M$ 为偶数，$a = \dfrac{M}{2}$，且所有 $c_i$ 均为偶数，则乘积恰为 $1$。此时观察者也确实可以由奇偶性确定 $s$。

所以还须利用系数选取的随机性。下面固定 $a$，对系数取平均。

#### 命题 17.5.2 (例子 17.5.1 的定量估计)

> 沿用 **例子 17.5.1** 的设定。任给 $m, B \in \mathbb{N}_+$ 及固定的 $m$ 元集 $S$，取 $M = mB + 2$，则
> $$
> \mathbb{E}_C[d(C, S)^2] \leq \frac{(2m + 5) \pi^2}{B^2} + M \left( \frac{3}{4} \right)^m
> $$
> 特别地，取 $B = \left\lceil \left( \dfrac{6}{5} \right)^m \right\rceil$，有 $\mathbb{E}_C[d(C, S)] = 2^{-\Omega(m)}$。

_Proof._ 固定 $a \in \mathbb{Z}_M$，记 $z = \omega_M^{-a}$。由各系数的独立性可知

$$
\begin{aligned}
\mathbb{E}_C[|\mathcal{F} D_C(a)|^2] &= |z - 1|^2 \left( \mathbb{E}_{c \sim U([B])} \left|\frac{1 + z^c}{2}\right|^2 \right)^m \\
&= |z - 1|^2 \left( \frac{1}{2} + \frac{1}{2} \text{Re} \left( \frac{1}{B} \sum_{c = 1}^B z^c \right) \right)^m
\end{aligned}
$$

当 $r < \dfrac{M}{B}$ 时，各因子的模均不超过 $1$，而 $|z - 1| < \dfrac{2 \pi}{B}$，故上式至多为 $\dfrac{4 \pi^2}{B^2}$。这样的 $a$ 只可能位于区间的两端，且

$$
\# \left\{ a \in \{0, \cdots, M - 1\} \mid r < \frac{M}{B} \right\} < \frac{2M}{B} + 1 \leq 2m + 5
$$

当 $r \geq \dfrac{M}{B}$ 时，$z \neq 1$。由于 $0 \leq \dfrac{\pi r}{M} \leq \dfrac{\pi}{2}$，由等比数列求和及 $\sin \dfrac{\pi r}{M} \geq \dfrac{2r}{M}$ 得

$$
\left|\frac{1}{B} \sum_{c = 1}^B z^c\right| = \frac{|1 - z^B|}{B |1 - z|} \leq \frac{1}{B \sin \frac{\pi r}{M}} \leq \frac{M}{2Br} \leq \frac{1}{2}
$$

于是此时 $\mathbb{E}_C[|\mathcal{F} D_C(a)|^2] \leq 4 \left( \dfrac{3}{4} \right)^m$。将两部分相加，由 **引理 17.4.5** 得

$$
\begin{aligned}
\mathbb{E}_C[d(C, S)^2] &\leq \frac{1}{4} \sum_{a \in \mathbb{Z}_M, a \neq 0} \mathbb{E}_C[|\mathcal{F} D_C(a)|^2] \\
&\leq \frac{1}{4} \left( (2m + 5) \cdot \frac{4 \pi^2}{B^2} + 4M \left( \frac{3}{4} \right)^m \right) \\
&= \frac{(2m + 5) \pi^2}{B^2} + M \left( \frac{3}{4} \right)^m
\end{aligned}
$$

特别地，取 $B = \left\lceil \left( \dfrac{6}{5} \right)^m \right\rceil$，右侧两项分别为 $O \left( m \left( \dfrac{25}{36} \right)^m \right)$ 与 $O \left( m \left( \dfrac{9}{10} \right)^m \right)$，故此时

$$
\mathbb{E}_C[d(C, S)] \leq \sqrt{\mathbb{E}_C[d(C, S)^2]} = 2^{-\Omega(m)}
$$

> _Rmk._ 事实上，任取常数 $c \in \left( 1, \dfrac{4}{3} \right)$，令 $B = \lceil c^m \rceil$，均可使上述两项随 $m$ 的增长而指数衰减。

> _Rmk._ 对任一预先固定的 $S$，观察者可见系数 $C$。由于两种情形下 $C$ 本身同分布，联合分布的全变差距离恰为
> $$
> \Delta_{\text{TV}}(P_{(C, Z + 1)}, P_{(C, Z)}) = \sum_{c \in [B]^n} \mathbb{P}(C = c) d(c, S) = \mathbb{E}_C[d(C, S)]
> $$
> 此处先固定 $S$ 再对 $C$ 取平均。若观察者看到系数后才决定泄露哪些位，就还须估计 $\mathbb{E}_C \left[ \displaystyle\max_{S \subset [n], |S| = m} d(C, S) \right]$。

### 17.6 布尔立方体与多重线性多项式

以下设 $n \in \mathbb{N}_+$，取 $G = \mathbb{Z}_2^n$，群运算记作 $\oplus$。由 **命题 17.1.2**，任给 $a, u \in \mathbb{Z}_2^n$，有

$$
\chi_a(u) = (-1)^{\sum_{i = 1}^n a_i u_i}
$$

即 $\chi_a(u)$ 仅取决于 $a_i = 1$ 的各位置上 $u_i$ 之和的奇偶性。

#### 例子 17.6.1 (特征的取值表)

在 $\mathbb{Z}_2^2$ 上，将 $a, u$ 均按 $00, 01, 10, 11$ 排列。以 $a$ 为行标，$u$ 为列标，有

$$
(\chi_a(u))_{a, u} = \begin{bmatrix}
1 & 1 & 1 & 1 \\
1 & -1 & 1 & -1 \\
1 & 1 & -1 & -1 \\
1 & -1 & -1 & 1
\end{bmatrix}
$$

这里每行对应一个特征。

在 $\mathbb{Z}_2^4$ 上，将一个输入写为 $(u, v)$，其中 $u, v \in \mathbb{Z}_2^2$。固定 $a = 0110$，以 $u, v$ 为行、列标，则

$$
(\chi_{0110}(u, v))_{u, v} = (\chi_{01}(u) \chi_{10}(v))_{u, v} = \begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} \begin{bmatrix} 1 & 1 & -1 & -1 \end{bmatrix}
$$

这里的 $16$ 个元素是同一个特征在 $16$ 个输入上的取值。

#### 定义 17.6.2 (布尔立方体的两种表示)

记 $\Omega_n = \{-1, 1\}^n$，其上的群运算为逐坐标相乘，记作 $xy$。定义

$$
\begin{aligned}
\varphi : \mathbb{Z}_2^n &\to \Omega_n \\
(u_1, \cdots, u_n) &\mapsto ((-1)^{u_1}, \cdots, (-1)^{u_n})
\end{aligned}
$$

由于 $\varphi$ 为双射且 $\varphi(u \oplus v) = \varphi(u) \varphi(v)$，故 $\varphi$ 为群同构。

任给 $a, u \in \mathbb{Z}_2^n$，记 $S = \{i \in [n] \mid a_i = 1\}$，$x = \varphi(u)$，则

$$
\chi_a(u) = (-1)^{\sum_{i = 1}^n a_i u_i} = \prod_{i \in S} (-1)^{u_i} = \prod_{i \in S} x_i
$$

因而可用 $S \subset [n]$ 为特征编号，记 $\chi_S(x) = x^S = \displaystyle\prod_{i \in S} x_i$，约定 $x^{\varnothing} = 1$。由于 $x_i^2 = 1$，可见 $x^{S \Delta T} = x^S x^T$。

例如，$a = 0110$ 对应 $S = \{2, 3\}$，于是 $\chi_a(u) = (-1)^{u_2 + u_3} = x_2 x_3 = x^S$。

> _Rmk._ 自变量与特征的下标分别换了记号。自变量 $u$ 变为 $x = \varphi(u)$，加法 $\oplus$ 对应逐坐标相乘。而为特征编号的 $a$ 变为 $S$，加法 $\oplus$ 对应集合的对称差 $\Delta$。因而 $\Omega_n$ 的单位元为 $(1, \cdots, 1)$，平凡特征的下标为 $\varnothing$。

#### 命题 17.6.3 (多重线性多项式表示)

> 任给 $f : \Omega_n \to \mathbb{R}$，存在唯一一个在 $\Omega_n$ 上与 $f$ 相等的实系数多重线性多项式，即
> $$
> f(x) = \sum_{S \subset [n]} \hat{f}(S) x^S, \quad \hat{f}(S) = \mathbb{E}_x[f(x) x^S]
> $$

_Proof._ 多重线性即每个变量的次数均不超过 $1$，故其可能出现的单项式恰为各 $x^S$。由 **定义 17.6.2** 及 **定理 17.1.5** 可知，这些单项式在 $\Omega_n$ 上构成一组标准正交基。又 $f$ 与各 $x^S$ 均为实值函数，故各系数均为实数。

> _Rmk._ 此处的唯一性需要限制多重线性，例如 $x_1^3$ 与 $x_1$ 在 $\Omega_n$ 上处处相等。对于任意多项式，反复以 $1$ 代替 $x_i^2$ 即可得到相应的多重线性多项式。

#### 推论 17.6.4 (布尔立方体上的内积与卷积)

> 设 $f, g : \Omega_n \to \mathbb{R}$，$X \sim U(\Omega_n)$，则
> $$
> \begin{aligned}
> \mathbb{E}[f(X)] &= \hat{f}(\varnothing) \\
> \mathbb{E}[f(X) g(X)] &= \sum_{S \subset [n]} \hat{f}(S) \hat{g}(S) \\
> \text{Cov}(f(X), g(X)) &= \sum_{\varnothing \neq S \subset [n]} \hat{f}(S) \hat{g}(S) \\
> \text{Var}(f(X)) &= \sum_{\varnothing \neq S \subset [n]} \hat{f}(S)^2
> \end{aligned}
> $$
> 且对任意 $S \subset [n]$ 有
> $$
> \widehat{f \cdot g}(S) = \sum_{T \subset [n]} \hat{f}(T) \hat{g}(S \Delta T), \quad \widehat{f \circ g}(S) = \hat{f}(S) \hat{g}(S)
> $$

_Proof._ 由 **命题 17.6.3** 可知各系数均为实数，故前四式由 **命题 17.2.2** 及 **命题 17.2.3** 即得。又 $S \Delta T$ 为下标群中的差，故后两式由 **定理 17.3.3** 即得。

> _Rmk._ 也可直接求 $f \cdot g$ 的常数项。由于 $x^S x^T = x^{S \Delta T}$，只有 $S = T$ 时才得到常数项，即
> $$
> \mathbb{E}[f(X) g(X)] = \widehat{f \cdot g}(\varnothing) = (\hat{f} * \hat{g})(\varnothing) = \sum_{S \subset [n]} \hat{f}(S) \hat{g}(S)
> $$
> 再减去 $S = \varnothing$ 一项，恰好得到协方差的表达式。

注意 $y \in \Omega_n$ 满足 $y^{-1} = y$，故在自变量一侧，**定义 17.3.1** 中的卷积写作

$$
(f \circ g)(x) = \mathbb{E}_y[f(y) g(xy)]
$$

例如，固定 $x$，均匀选取 $y$，考察 $f$ 在 $y$ 与 $xy$ 处的取值之积。由上式及 Fourier 逆变换可知

$$
\mathbb{E}_y[f(y) f(xy)] = (f \circ f)(x) = \sum_{S \subset [n]} \hat{f}(S)^2 x^S
$$

#### 定义 17.6.5 (布尔函数, 平衡性)

称 $b : \mathbb{Z}_2^n \to \{0, 1\}$ 为 **布尔函数 (Boolean function)**。若 $\mathbb{P}_u(b(u) = 1) = \dfrac{1}{2}$，则称 $b$ **平衡 (balanced)**。

先只改写输入。令 $x = \varphi(u)$，$h(x) = b(u)$。若 $a$ 为 $S$ 的示性向量，则 $\varphi$ 为双射且 $x^S = \chi_a(u)$，故

$$
\hat{h}(S) = \mathbb{E}_x[h(x) x^S] = \mathbb{E}_u[b(u) \chi_a(u)] = \hat{b}(a)
$$

再将输出也改用 $\pm 1$ 表示，令 $f(x) = (-1)^{b(u)} = 1 - 2h(x)$，则

$$
\hat{f}(S) = [S = \varnothing] - 2 \hat{b}(a)
$$

特别地，$\hat{f}(\varnothing) = 1 - 2 \mathbb{P}_u(b(u) = 1)$，故 $b$ 平衡当且仅当 $\hat{f}(\varnothing) = 0$。以下亦称 $f : \Omega_n \to \{-1, 1\}$ 为布尔函数。

#### 例子 17.6.6 (三个 bit 的多数函数)

设 $b : \mathbb{Z}_2^3 \to \{0, 1\}$，$b(u) = [u_1 + u_2 + u_3 \geq 2]$，其中求和在整数上进行。记 $A = \{110, 101, 011, 111\}$，则

$$
\hat{b}(a) = \frac{1}{8} \sum_{u \in A} \chi_a(u)
$$

由于置换三个输入位不改变 $b$ 的值，$\hat{b}(a)$ 仅依赖于 $a$ 中 $1$ 的个数，故只须计算

$$
\begin{aligned}
\hat{b}(000) &= \frac{1 + 1 + 1 + 1}{8} = \frac{1}{2} \\
\hat{b}(100) &= \frac{-1 - 1 + 1 - 1}{8} = -\frac{1}{4} \\
\hat{b}(110) &= \frac{1 - 1 - 1 + 1}{8} = 0 \\
\hat{b}(111) &= \frac{1 + 1 + 1 - 1}{8} = \frac{1}{4}
\end{aligned}
$$

现在同时将输入、输出改用 $\pm 1$ 表示。令 $x = \varphi(u)$，定义 $f(x) = (-1)^{b(u)} = 1 - 2b(u)$，则 $f(x)$ 即 $x_1, x_2, x_3$ 中出现次数较多的那个数。

由 **定义 17.6.5** 可知，$\hat{f}(\varnothing) = 0$，一次项系数为 $\dfrac{1}{2}$，二次项系数为 $0$，而三次项系数为 $-\dfrac{1}{2}$。故三个 bit 的 **多数函数 (majority function)** 有如下表示

$$
\text{Maj}_3(x) = \frac{1}{2}(x_1 + x_2 + x_3 - x_1 x_2 x_3)
$$

上式为对称多项式。若 $x_1 = x_2$，则 $x_1 x_2 x_3 = x_3$，故右侧恰为 $x_1$。由于三个输入中必有两个相同，由对称性即得。

### 17.7 布尔立方体上的概率分布

在 $\Omega_n$ 上，**命题 17.6.3** 给出的是一个函数在各个单项式上的系数。现在给定一个取值于 $\Omega_n$ 的随机向量 $Y$。若知道每一个单项式 $Y^S$ 的期望，能否确定 $Y$ 的联合分布？

#### 引理 17.7.1 (各坐标乘积的期望)

> 设 $Y$ 在 $\Omega_n$ 上的分布为 $\mu$，则
> $$
> \mathcal{F} \mu(S) = \mathbb{E}[Y^S], \quad \mu(y) = \frac{1}{2^n} \sum_{S \subset [n]} \mathbb{E}[Y^S] y^S
> $$
> 特别地，$Y$ 均匀分布当且仅当任意非空 $S \subset [n]$ 均满足 $\mathbb{E}[Y^S] = 0$。

_Proof._ 由 **定义 17.6.2**，$\overline{\chi_S(y)} = y^S$。故两式分别由 **定义 17.4.1** 及 **命题 17.4.2** 即得。最后一个结论由 $\mathcal{F} \mu(\varnothing) = 1$ 及均匀分布的 Fourier 变换即得。

> _Rmk._ 直积群上也可以逐分量计算。设 $H = \mathbb{Z}_2^n$，$V = (V_1, \cdots, V_q)$ 在 $H^q$ 上的分布为 $\mu$。由 **命题 17.1.2**，任给 $a = (a_1, \cdots, a_q) \in H^q$，有
> $$
> \chi_a(v) = \prod_{j = 1}^q \chi_{a_j}(v_j), \quad \mathcal{F} \mu(a) = \mathbb{E} \left( \prod_{j = 1}^q \chi_{a_j}(V_j) \right)
> $$
> 此处各 $V_j$ 可以相关。

#### 例子 17.7.2 (各分量均匀而联合分布不均匀)

设 $Y_1, Y_2$ 相互独立且均匀分布于 $\{-1, 1\}$，令 $Y_3 = Y_1 Y_2$，$Y = (Y_1, Y_2, Y_3)$。此时每一位的期望、任意两位乘积的期望均为 $0$，但 $Y_1 Y_2 Y_3$ 恒为 $1$。由 **引理 17.7.1** 可知

$$
\mathbb{P}(Y = y) = \frac{1}{8} (1 + y_1 y_2 y_3)
$$

故恰有四个串可能出现，每个出现的概率均为 $\dfrac{1}{4}$。可见仅考察单个坐标的分布，甚至每两个坐标的联合分布，都可能遗漏所有坐标之间的约束。

#### 例子 17.7.3 (XOR of permutations)

令 $H = \mathbb{Z}_2^n$，$N = |H| = 2^n$。设 $1 \leq q \leq N$。在 $H$ 上独立均匀选取两个置换 $P_1, P_2$，定义随机函数

$$
F(x) = P_1(x) \oplus P_2(x)
$$

设 $R$ 从 $H$ 到 $H$ 的所有函数中均匀选取。现固定 $q$ 个两两不同的输入 $x_1, \cdots, x_q$，考察由这 $q$ 个输出区分 $F$ 与 $R$ 的难易程度。

若希望由随机置换构造随机函数，直接取一个置换会有什么问题？

首先比较 $P_1$ 与 $R$。前者的输出两两不同，后者的输出相互独立且均匀分布于 $H$，则后者的输出两两不同的概率为

$$
\frac{N^{\underline{q}}}{N^q} = \prod_{j = 0}^{q - 1} \left( 1 - \frac{j}{N} \right) \leq \exp \left( - \frac{q(q - 1)}{2N} \right)
$$

给定 $R$ 在这 $q$ 个输入上的输出两两不同，其条件分布恰与 $P_1$ 的输出分布相同。故两种输出分布的全变差距离恰为 $1 - \dfrac{N^{\underline{q}}}{N^q}$。

总之，利用生日悖论，当 $q$ 达到 $\sqrt{N}$ 的量级时，仅检查有无碰撞便有常数级的区分优势。下面考虑两个独立均匀选取的置换异或所得的随机函数 $F$。

对 $F$ 而言，两个不同输入的输出可能相同。但若能看到全部输出，则必有

$$
\bigoplus_{x \in H} F(x) = \left( \bigoplus_{y \in H} y \right) \oplus \left( \bigoplus_{y \in H} y \right) = 0
$$

而 $\displaystyle\bigoplus_{x \in H} R(x)$ 在 $H$ 上均匀分布，取 $0$ 的概率仅为 $\dfrac{1}{N}$。

现在只观察部分输出。令

$$
V_j = (P_j(x_1), \cdots, P_j(x_q)) \in H^q, \quad j \in \{1, 2\}
$$

记 $\mu$ 为在 $H$ 中有序无放回抽取 $q$ 个元素所得的分布，则 $V_1, V_2$ 独立同分布于 $\mu$。对 $v = (v_1, \cdots, v_q) \in H^q$，有

$$
\mu(v) = \frac{[v_1, \cdots, v_q \text{ 两两不同}]}{N^{\underline{q}}}
$$

注意两个向量 $V_1, V_2$ 相互独立，而同一个向量内的各分量是无放回抽取的。由于 $F$ 的输出向量为 $V_1 \oplus V_2$，其分布为 $\mu * \mu$。另一方面，$R$ 的输出向量在 $H^q$ 上均匀分布，记此分布为 $U$。由 **命题 17.4.3** 及 **定义 17.4.1** 可知

$$
\mathcal{F}(\mu * \mu)(a) = (\mathcal{F} \mu(a))^2, \quad \mathcal{F} U(a) = [a = 0], \quad a \in H^q
$$

故由 **引理 17.4.5** 即得

$$
\Delta_{\text{TV}}(\mu * \mu, U) \leq \frac{1}{2} \sqrt{\sum_{a \in H^q, a \neq 0} |\mathcal{F} \mu(a)|^4}
$$

#### 例子 17.7.4 (两个不同输入上的输出分布)

沿用 **例子 17.7.3** 的设定，取 $q = 2$。由 **引理 17.7.1** 后的注，任给 $a = (u, v) \in H^2$，有 $\chi_a(\alpha, \beta) = \chi_u(\alpha) \chi_v(\beta)$。先对 $\beta$ 求和，由 **引理 17.1.4** 可知

$$
\begin{aligned}
\mathcal{F} \mu(u, v) &= \sum_{\alpha, \beta \in H} \mu(\alpha, \beta) \overline{\chi_{(u, v)}(\alpha, \beta)} \\
&= \sum_{\alpha, \beta \in H} \frac{[\alpha \neq \beta]}{N(N - 1)} \cdot \overline{\chi_u(\alpha)} \cdot \overline{\chi_v(\beta)} \\
&= \frac{1}{N(N - 1)} \sum_{\alpha \in H} \overline{\chi_u(\alpha)} \sum_{\beta \in H, \beta \neq \alpha} \overline{\chi_v(\beta)} \\
&= \frac{1}{N(N - 1)} \sum_{\alpha \in H} \overline{\chi_u(\alpha)} (N [v = 0] - \overline{\chi_v(\alpha)}) \\
&= \frac{N [u = 0][v = 0] - [u + v = 0]}{N - 1} \\
&= \frac{N [u = v = 0] - [u = v]}{N - 1} \\
&= \begin{cases}
1, &\quad u = v = 0 \\
-\frac{1}{N - 1}, &\quad u = v \neq 0 \\
0, &\quad u \neq v
\end{cases}
\end{aligned}
$$

除平凡特征外，恰有 $N - 1$ 个非零系数，均对应 $u = v \neq 0$。故有

$$
\Delta_{\text{TV}}(\mu * \mu, U) \leq \frac{1}{2} \sqrt{(N - 1) \cdot \left( - \frac{1}{N - 1} \right)^4} = \frac{1}{2(N - 1)^{\frac{3}{2}}}
$$

> _Rmk._ 对一般 $q$ 的情形而言，Dinur 在 _Tight Indistinguishability Bounds for the XOR of Independent Random Permutations by Fourier Analysis_ 的 Theorem 1 中对全变差距离给出了如下上界。\
> 当 $N \geq 10^3$ 且 $q < \dfrac{N}{2}$ 时，有
> $$
> \Delta_{\text{TV}}(\mu * \mu, U) \leq \frac{q}{2(N - 1)^{\frac{3}{2}}}
> $$
> 这意味着即使观察接近一半的输入（如 $q = \dfrac{N}{2} - 1$），这个上界仍随 $N$ 趋于无穷而趋于 $0$。

#### 定义 17.7.5 (二次剩余与 Legendre 符号)

设 $p$ 为奇质数。任给 $x \in \mathbb{F}_p^{\times}$，若存在 $y \in \mathbb{F}_p^{\times}$ 使得 $x = y^2$，则称 $x$ 为模 $p$ 的 **二次剩余 (quadratic residue)**，否则称为 **二次非剩余**。定义 **Legendre 符号** 为

$$
\lambda(x) = \left( \frac{x}{p} \right) =
\begin{cases}
1, & x \text{ 为二次剩余} \\
-1, & x \text{ 为二次非剩余} \\
0, & x = 0
\end{cases}
$$

平方映射 $\mathbb{F}_p^{\times} \to \mathbb{F}_p^{\times}$ 为群同态，其核为 $\{1, -1\}$，故由 **定理 6.2.8** 可知二次剩余恰有 $\dfrac{p - 1}{2}$ 个。

任给 $x \neq 0$，由 **定理 8.3.3** 可知 $(x^{\frac{p - 1}{2}})^2 = 1$。若 $x = y^2$，则 $x^{\frac{p - 1}{2}} = y^{p - 1} = 1$。而多项式 $T^{\frac{p - 1}{2}} - 1$ 在 $\mathbb{F}_p$ 中至多有 $\dfrac{p - 1}{2}$ 个根，故它的根恰为所有二次剩余。于是

$$
\left( \frac{x}{p} \right) \equiv x^{\frac{p - 1}{2}} \pmod p
$$

这就是 **Euler 判别法**。特别地，$x \mapsto \left( \dfrac{x}{p} \right)$ 限制在 $\mathbb{F}_p^{\times}$ 上是取值于 $\{1, -1\}$ 的非平凡特征。

> _Rmk._ 此处的群运算为乘法。定义在 $\mathbb{F}_p$ 上的加法特征是 $x \mapsto \omega_p^{ax}$。Legendre 符号在 $0$ 处取值为 $0$，连模长为 $1$ 都不满足，因而并非加法群的特征。

依次写下 $\lambda(0), \lambda(1), \cdots$，得到一个周期为 $p$ 的序列。例如 $p = 7$ 时，非零平方为 $1, 2, 4$，故一个周期为

$$
0, 1, 1, -1, 1, -1, -1
$$

其中长为 $2$ 且不含 $0$ 的子串依次为

$$
(1, 1), \quad (1, -1), \quad (-1, 1), \quad (1, -1), \quad (-1, -1)
$$

四种可能的子串均至少出现了一次。一般地，给定一个长为 $n$ 的 $\pm 1$ 串，当 $p$ 足够大时，它能否作为上述序列的一个子串？

若在所得串不含 $0$ 的起点中均匀选取一个，便得到一个随机的符号串。由 **引理 17.7.1**，只须考察任取若干位所得乘积的期望。由 Legendre 符号的积性，这将用到下面的估计。

#### 引理 17.7.6 (Weil Bound 的一个推论)

> 设 $p$ 为奇质数，$f \in \mathbb{F}_p[T]$，$\deg f = d > 0$，且 $f$ 在任意扩域中均无重根，则
> $$
> \left|\sum_{x \in \mathbb{F}_p} \lambda(f(x))\right| < d \sqrt{p}
> $$

此处不证。由于每个 $t \in \mathbb{F}_p$ 的平方根个数恰为 $1 + \lambda(t)$，故上式也给出了曲线 $y^2 = f(x)$ 在 $\mathbb{F}_p$ 上的点数与 $p$ 之差的绝对值的上界。

#### 命题 17.7.7 (Legendre 符号序列中的子串)

> 设 $n \in \mathbb{N}_+$，$p > n$ 为奇质数，记 $\lambda(x) = \left( \dfrac{x}{p} \right)$。任给 $y = (y_1, \cdots, y_n) \in \Omega_n$，令
> $$
> N_p(y) = \# \left\{ x \in \mathbb{F}_p \mid \lambda(x + i) = y_i, \forall i \in [n] \right\}
> $$
> 则
> $$
> \left|N_p(y) - \frac{p}{2^n}\right| < \frac{n}{2} (\sqrt{p} + 1)
> $$
> 特别地，当 $p > n^2 \cdot 4^n$ 时，每个长为 $n$ 的 $\pm 1$ 串均为上述序列的子串。

_Proof._ 若 $x = -i$，其中 $i \in [n]$，则所得串的第 $i$ 位为 $0$。故令

$$
A = \mathbb{F}_p \backslash \{-1, \cdots, -n\}, \quad X \sim U(A)
$$

定义取值于 $\Omega_n$ 的随机变量

$$
Y = (\lambda(X + 1), \cdots, \lambda(X + n))
$$

记 $Y$ 的分布为 $\mu$。由于 $|A| = p - n$，有 $N_p(y) = (p - n) \mu(y)$。特别地，每个串均出现至少一次当且仅当 $\mu$ 在 $\Omega_n$ 上处处为正。

任给 $S \subset [n]$，由 **引理 17.7.1** 及 Legendre 符号的积性可知

$$
\begin{aligned}
\mathcal{F} \mu(S) &= \sum_{y \in \Omega_n} \mu(y) \overline{\chi_S(y)} \\
&= \sum_{y \in \Omega_n} \mathbb{P}(Y = y) \chi_S(y) \\
&= \mathbb{E}[\chi_S(Y)] \\
&= \mathbb{E}[Y^S] \\
&= \frac{1}{p - n} \sum_{x \in A} \prod_{i \in S} \lambda(x + i) \\
&= \frac{1}{p - n} \sum_{x \in A} \lambda \left( \prod_{i \in S} (x + i) \right)
\end{aligned}
$$

当 $S = \varnothing$ 时，$\mathcal{F} \mu(\varnothing) = 1$。以下设 $S \neq \varnothing$。令 $f_S(T) = \displaystyle\prod_{i \in S} (T + i)$。由于 $p > n$，$f_S$ 的 $|S|$ 个根 $-i$（$i \in S$）两两不同，故 $f_S$ 无重根。由 **引理 17.7.6** 可知

$$
\left|\sum_{x \in \mathbb{F}_p} \lambda(f_S(x))\right| < |S| \sqrt{p}
$$

注意 $\mathcal{F} \mu(S)$ 中的求和仅遍历 $A$。在删去的 $n$ 项中，若 $i \in S$，则 $f_S(-i) = 0$，故该项原本即为 $0$。其余 $n - |S|$ 项均为 $\pm 1$。于是

$$
\begin{aligned}
(p - n) |\mathcal{F} \mu(S)| &= \left|\sum_{x \in \mathbb{F}_p} \lambda(f_S(x)) - \sum_{i \in [n] \backslash S} \lambda(f_S(-i))\right| \\
&< |S| \sqrt{p} + n - |S|
\end{aligned}
$$

如同 **引理 17.4.5** 的证明，先将平凡特征对应的项分离出来。由 **命题 17.4.2** 中的 Fourier 逆变换，任给 $y \in \Omega_n$，有

$$
\begin{aligned}
\mu(y) &= \frac{1}{2^n} \sum_{S \subset [n]} \mathcal{F} \mu(S) \chi_S(y) \\
&= \frac{1}{2^n} \left( 1 + \sum_{\varnothing \neq S \subset [n]} \mathcal{F} \mu(S) \chi_S(y) \right)
\end{aligned}
$$

两侧同乘 $p - n$，再减去 $\dfrac{p}{2^n}$，即得

$$
\begin{aligned}
\left|N_p(y) - \frac{p}{2^n}\right| &\leq \frac{1}{2^n} \left( n + \sum_{\varnothing \neq S \subset [n]} (p - n) |\mathcal{F} \mu(S)| \right) \\
&< \frac{1}{2^n} \sum_{S \subset [n]} (|S| \sqrt{p} + n - |S|) \\
&= \frac{n}{2} (\sqrt{p} + 1)
\end{aligned}
$$

其中第二步把括号中的 $n$ 写作 $S = \varnothing$ 对应的一项。最后一步是由于每个 $i \in [n]$ 恰在一半的子集中出现，故 $\displaystyle\sum_{S \subset [n]} |S| = n 2^{n - 1}$。

当 $p > n^2 \cdot 4^n$ 时，$\sqrt{p} > n 2^n$，故

$$
N_p(y) > \frac{p}{2^n} - n \sqrt{p} = \frac{\sqrt{p}}{2^n} (\sqrt{p} - n 2^n) > 0
$$

明所欲证。

### 17.8 线性检测与局部纠错

以下考察布尔函数 $f : \Omega_n \to \{-1, 1\}$，自变量 $x$ 在 $\Omega_n$ 上均匀选取。先看 $\hat{f}(S)$ 的大小反映了 $f$ 的什么性质。

#### 命题 17.8.1 (布尔函数之间的距离)

> 设 $f, g : \Omega_n \to \{-1, 1\}$，记 $\text{dist}(f, g) = \mathbb{P}_x(f(x) \neq g(x))$，则
> $$
> \text{dist}(f, g) = \frac{1 - \langle f, g \rangle}{2} = \frac{1}{4} \mathbb{E}_x[(f(x) - g(x))^2]
> $$

_Proof._ 若 $f(x) = g(x)$，则 $f(x) g(x) = 1$，否则 $f(x) g(x) = -1$。故逐点有

$$
[f(x) \neq g(x)] = \frac{1 - f(x) g(x)}{2} = \frac{(f(x) - g(x))^2}{4}
$$

两侧取期望即可。

> _Rmk._ 取 $g = \chi_S$，得到 $\mathbb{P}_x(f(x) = x^S) = \dfrac{1 + \hat{f}(S)}{2}$。特别地，$\hat{f}(S)$ 越大，$f$ 与 $\chi_S$ 相同的输入就越多。

#### 定义 17.8.2 (线性布尔函数)

设 $b : \mathbb{Z}_2^n \to \mathbb{Z}_2$，称其 **线性 (linear)**，若

$$
\forall u, v \in \mathbb{Z}_2^n, b(u \oplus v) = b(u) \oplus b(v)
$$

等价地，存在 $S \subset [n]$ 使得

$$
b(u) = \bigoplus_{i \in S} u_i
$$

事实上，若 $b$ 线性，则将 $u$ 按标准基展开，取 $S = \{i \in [n] \mid b(e_i) = 1\}$ 即可。反之显然。

仍令 $x = \varphi(u)$，$f(x) = (-1)^{b(u)}$。则上述两种刻画分别变为

$$
\forall x, y \in \Omega_n, f(xy) = f(x) f(y)
$$

等价地，存在 $S \subset [n]$ 使得

$$
f = \chi_S
$$

> _Rmk._ 此处的线性指 $\mathbb{F}_2$ 上的线性。例如 $u_1 \oplus u_2 \oplus u_3$ 为线性函数，换成符号表示后对应的实多项式 $x_1 x_2 x_3$ 却是三次的。

#### 定义 17.8.3 (线性检测, 与线性函数的距离)

设只能通过给出输入、询问函数值的方式访问 $f : \Omega_n \to \{-1, 1\}$。若 $n \geq 2$ 且要求准确判定 $f$ 是否线性，则在最坏情形下须询问全部 $2^n$ 个值。事实上，对恒为 $1$ 的函数，若有一点未询问，便无法排除仅在该点将输出改为 $-1$ 的情形。由 **引理 17.1.4** 可知非平凡特征恰在一半的输入上取 $-1$，故只改一点所得的函数不再线性。

在 **性质检测 (property testing)** 中，我们放宽要求。若 $f$ 线性，则应以高概率接受。若 $f$ 与每个线性函数均相差很远，则应以高概率拒绝。其余情形允许输出任一答案。

独立均匀选取 $x, y \in \Omega_n$，询问 $f(x), f(y), f(xy)$，当且仅当 $f(xy) = f(x) f(y)$ 时接受，称为 **BLR 线性检测 (Blum–Luby–Rubinfeld linearity test)**。记

$$
\begin{aligned}
\eta(f) &= \mathbb{P}_{x, y}(f(xy) \neq f(x) f(y)) \\
d(f) &= \min_{S \subset [n]} \mathbb{P}_x(f(x) \neq x^S)
\end{aligned}
$$

前者是一次检测的拒绝概率，后者是要使 $f$ 成为线性函数，至少须修改的函数值所占的比例。

由 **命题 17.8.1**，对所有特征取距离的最小值，得到

$$
d(f) = \frac{1}{2} \left( 1 - \max_{S \subset [n]} \hat{f}(S) \right)
$$

因此要由检测的通过概率估计 $d(f)$，只须说明某个 Fourier 系数足够大。

#### 定理 17.8.4 (BLR 线性检测的正确性)

> 任给 $f : \Omega_n \to \{-1, 1\}$，有
> $$
> d(f) \leq \eta(f) \leq 3d(f)
> $$

_Proof._ 先证右侧。取线性函数 $g$ 使得 $\text{dist}(f, g) = d(f)$。若 $f$ 在 $x, y, xy$ 处均与 $g$ 相同，则检测必通过。由于 $x, y, xy$ 各自均匀分布于 $\Omega_n$，由 Union Bound 即得 $\eta(f) \leq 3d(f)$。

再证左侧。注意 $f(x) f(y) f(xy)$ 在检测通过时为 $1$，否则为 $-1$。固定 $x$ 后，关于 $y$ 的平均恰好是 **推论 17.6.4** 中的卷积。于是

$$
\begin{aligned}
1 - 2 \eta(f) &= \mathbb{E}_{x, y}[f(x) f(y) f(xy)] \\
&= \mathbb{E}_x[f(x) (f \circ f)(x)] \\
&= \sum_{S \subset [n]} \hat{f}(S) \widehat{f \circ f}(S) \\
&= \sum_{S \subset [n]} \hat{f}(S)^3
\end{aligned}
$$

又 $f$ 只取 $\pm 1$，故由 **命题 17.2.2** 可知 $\displaystyle\sum_{S \subset [n]} \hat{f}(S)^2 = 1$。因而上式恰为各 $\hat{f}(S)$ 以 $\hat{f}(S)^2$ 为权的加权平均。于是

$$
1 - 2 \eta(f) \leq \max_{S \subset [n]} \hat{f}(S) = 1 - 2d(f)
$$

整理即得。

> _Rmk._ 此处取最大值时不能凭绝对值很大就断定 $f$ 接近某个线性函数。例如 $f = -\chi_S$ 时，$\hat{f}(S) = -1$，但每次检测均拒绝。

#### 推论 17.8.5 (重复检测)

> 任给 $\epsilon, \delta \in (0, 1)$，独立进行 $t$ 轮 BLR 线性检测，当且仅当每轮均通过时接受。若 $f$ 线性，则必接受。若 $d(f) \geq \epsilon$，则当 $t \geq \dfrac{1}{\epsilon} \ln \dfrac{1}{\delta}$ 时，接受的概率至多为 $\delta$。

_Proof._ 前者显然。对于后者，由 **定理 17.8.4** 可知 $\eta(f) \geq \epsilon$，故

$$
\mathbb{P}(\text{接受}) = (1 - \eta(f))^t \leq (1 - \epsilon)^t \leq e^{-\epsilon t} \leq \delta
$$

给定 $\epsilon, \delta$ 后，查询次数可以与 $n$ 无关。若已知 $f$ 与某个线性函数 $g$ 很接近，能否对任一指定的 $x$ 还原出 $g(x)$？直接返回 $f(x)$ 有一个问题，所指定的 $x$ 恰好可能是 $f$ 出错的位置。

#### 命题 17.8.6 (局部纠错)

> 设 $f, g : \Omega_n \to \{-1, 1\}$，其中 $g$ 为线性函数，且 $\mathbb{P}_x(f(x) \neq g(x)) \leq \epsilon$。则对任一固定的 $x \in \Omega_n$，均匀选取 $y \in \Omega_n$，有
> $$
> \mathbb{P}_y(f(xy) f(y) = g(x)) \geq 1 - 2 \epsilon
> $$

_Proof._ 由于 $y$ 与 $xy$ 均服从均匀分布，故由 Union Bound 可知，至少以 $1 - 2 \epsilon$ 的概率有

$$
f(xy) f(y) = g(xy) g(y) = g(x) g(y)^2 = g(x)
$$

> _Rmk._ 若 $\epsilon < \dfrac{1}{4}$，则单次成功的概率严格大于 $\dfrac{1}{2}$。故可独立重复并取多数以降低错误概率。写回 $\{0, 1\}$ 表示，每次只须独立均匀选取 $v$，询问 $b(u \oplus v)$ 与 $b(v)$，返回二者的异或。

### 17.9 影响与离散偏导数

若只允许改变输入的某一位，函数值有多大的可能发生变化？

#### 定义 17.9.1 (影响, 总影响, 最大影响, 敏感度)

设 $f : \Omega_n \to \{-1, 1\}$，记 $x^{\oplus i}$ 为将 $x$ 的第 $i$ 个分量变号所得的向量，即 $x^{\oplus i} = \varphi(u \oplus e_i)$，其中 $x = \varphi(u)$，$e_i$ 为第 $i$ 个标准基向量。定义第 $i$ 位对 $f$ 的 **影响 (influence)** 为

$$
\text{Influence}_i(f) = \mathbb{P}_x(f(x) \neq f(x^{\oplus i}))
$$

若 $b$ 与 $f$ 的关系如 **定义 17.6.5**，则改写输出不改变两个函数值是否相等，故

$$
\text{Influence}_i(f) = \mathbb{P}_u(b(u) \neq b(u \oplus e_i)) = \text{Influence}_i(b)
$$

例如，常值函数的每一位影响均为 $0$，而所有位的异或函数的每一位影响均为 $1$。

定义 $f$ 的 **总影响 (total influence)** 与 **最大影响 (maximum influence)** 分别为

$$
\text{I}(f) = \sum_{i = 1}^n \text{Influence}_i(f), \quad \text{MaxInf}(f) = \max_{i \in [n]} \text{Influence}_i(f)
$$

若先固定输入 $x$，令 $A_f(x) = \{i \in [n] \mid f(x) \neq f(x^{\oplus i})\}$，称 $s_f(x) = |A_f(x)|$ 为 $f$ 在 $x$ 处的 **敏感度 (sensitivity)**。由期望的线性性可知

$$
\mathbb{E}_x[s_f(x)] = \sum_{i = 1}^n \mathbb{P}_x(i \in A_f(x)) = \text{I}(f)
$$

#### 定义 17.9.2 (离散偏导数)

固定其余各位，直接比较第 $i$ 位取 $1$ 与 $-1$ 时的函数值。任给 $b \in \{-1, 1\}$，记 $x^{i \leftarrow b}$ 为将 $x$ 的第 $i$ 位换成 $b$ 后所得的向量。对 $f : \Omega_n \to \mathbb{R}$，定义

$$
D_i f(x) = \frac{f(x^{i \leftarrow 1}) - f(x^{i \leftarrow -1})}{2}
$$

写 $f(x) = A(x) + x_i B(x)$，其中 $A, B$ 均与 $x_i$ 无关，则 $D_i f(x) = B(x)$。故

$$
D_i f(x) = \sum_{S \subset [n], i \in S} \hat{f}(S) x^{S \backslash \{i\}}
$$

这恰为该多重线性多项式关于 $x_i$ 的形式偏导数。特别地，若原多项式的总次数不超过 $k$，则 $D_i f$ 的每一项的次数均不超过 $k - 1$。

> _Rmk._ 翻转差 $f(x) - f(x^{\oplus i}) = 2 x_i D_i f(x)$ 中仍有一个 $x_i$，故次数未必下降。例如 $f(x) = x_i$ 时，翻转差为 $2 x_i$，而 $D_i f$ 恒为 $1$。二者的非零点集却完全相同。

#### 命题 17.9.3 (影响的 Fourier 表达式)

> 设 $f : \Omega_n \to \{-1, 1\}$，则
> $$
> \text{Influence}_i(f) = \mathbb{E}_x[(D_i f(x))^2] = \sum_{S \subset [n], i \in S} \hat{f}(S)^2
> $$
> 特别地，有
> $$
> \text{I}(f) = \sum_{S \subset [n]} |S| \hat{f}(S)^2
> $$

_Proof._ 由 **定义 17.9.2**，$D_i f(x)$ 仅取 $-1, 0, 1$，而且

$$
[f(x) \neq f(x^{\oplus i})] = [D_i f(x) \neq 0] = (D_i f(x))^2
$$

两侧取平均，再对 $D_i f$ 用 Parseval 等式即得第一式。对 $i$ 求和，每个 $\hat{f}(S)^2$ 恰出现 $|S|$ 次，故第二式成立。

#### 定义 17.9.4 (单调函数)

在 $\Omega_n$ 上逐分量定义偏序 $\leq$。称 $f$ **单调 (monotone)**，若任给 $x, y \in \Omega_n$，$x \leq y$ 蕴涵 $f(x) \leq f(y)$。

> _Rmk._ 从 $\{0, 1\}$ 改用 $\{-1, 1\}$ 表示时，各输入位的次序均颠倒，而输出的次序也颠倒，故单调性仍然保持。

#### 定理 17.9.5 (单调布尔函数的总影响)

> 设 $f : \Omega_n \to \{-1, 1\}$ 单调，$X$ 在 $\Omega_n$ 上均匀分布，则
> $$
> \text{I}(f) = \mathbb{E} \left( f(X) \sum_{i = 1}^n X_i \right) \leq \mathbb{E} \left|\sum_{i = 1}^n X_i\right|
> $$
> 多数函数达到此上界。若票数相等，可任意规定相应输入处的输出。

_Proof._ 固定第 $i$ 位以外的输入，记第 $i$ 位分别为 $1, -1$ 时的输出为 $f_+, f_-$。由单调性，$f_+ \geq f_-$，故 $D_i f$ 只能取 $0, 1$。此时

$$
[f_+ \neq f_-] = \frac{f_+ - f_-}{2} = \frac{1}{2}(f_+ \cdot 1 + f_- \cdot (-1))
$$

这里 $(D_i f)^2 = D_i f$，而右侧恰为固定其余各位后 $f(X) X_i$ 的条件期望。再对其余各位取平均，得到

$$
\text{Influence}_i(f) = \mathbb{E}[f(X) X_i] = \hat{f}(\{i\})
$$

于是对 $i$ 求和，有

$$
\text{I}(f) = \mathbb{E} \left( f(X) \sum_{i = 1}^n X_i \right) \leq \mathbb{E} \left|\sum_{i = 1}^n X_i\right|
$$

要使上式取等，只须在各输入处分别考虑。若 $\displaystyle\sum_{i = 1}^n x_i$ 非零，则 $f(x)$ 必须与之同号。若其为零，则无论 $f(x)$ 取何值，该项均为零。

按此方式得到的函数确实单调。事实上，若 $x \leq y$ 且 $x \neq y$，则 $\displaystyle\sum_{i = 1}^n x_i < \displaystyle\sum_{i = 1}^n y_i$，故不可能出现 $f(x) = 1$ 而 $f(y) = -1$ 的情形。此即所求。

> _Rmk._ 单调性用在了第一步。若允许 $(f_+, f_-) = (-1, 1)$，则翻转该位仍然改变输出，但 $\dfrac{f_+ - f_-}{2} = -1$。一般情形下应取绝对值。

约定平票时输出 $1$。某一票起决定作用当且仅当其余 $n - 1$ 票中恰有 $\left\lfloor \dfrac{n - 1}{2} \right\rfloor$ 票为 $1$。故

$$
\text{I}(\text{Maj}_n) = \frac{n}{2^{n - 1}} \binom{n - 1}{\lfloor \frac{n - 1}{2} \rfloor}
$$

### 17.10 次数、相关坐标与 Fourier 权重

设 $f : \Omega_n \to \{-1, 1\}$。由 **命题 17.9.3**，若某一位的影响为零，则所有含有这一位的项均从 Fourier 展开式中消失。下面考察展开式中究竟出现了哪些变量。

#### 定义 17.10.1 (相关坐标, dictator, junta)

若存在 $x \in \Omega_n$ 使得 $f(x) \neq f(x^{\oplus i})$，则称 $i$ 为 $f$ 的一个 **相关坐标 (relevant coordinate)**。由于每个输入出现的概率均为正，$i$ 相关当且仅当 $\text{Influence}_i(f) > 0$。

若存在 $i \in [n]$ 使得对任意 $x \in \Omega_n$ 均有 $f(x) = x_i$，则称 $f$ 为 **独裁函数 (dictator)**。

设 $k \in \mathbb{N}$。若存在 $J \subset [n]$，$|J| \leq k$，使得

$$
\forall x, y \in \Omega_n, (\forall i \in J, x_i = y_i) \Rightarrow f(x) = f(y)
$$

则称 $f$ 为 **$k$-junta**，即仅知道 $J$ 中各坐标的取值便能确定 $f$ 的值。

> _Rmk._ $0$-junta 恰为常值函数。若一个布尔函数仅依赖第 $i$ 位且非常值，则它只能为 $x_i$ 或 $-x_i$，故 $1$-junta 包括常值函数、独裁函数与其相反数。

#### 命题 17.10.2 (相关坐标的 Fourier 刻画)

> 第 $i$ 位与 $f$ 相关当且仅当存在 $S \subset [n]$ 使得 $i \in S$ 且 $\hat{f}(S) \neq 0$。从而 $f$ 为 $k$-junta 当且仅当存在 $J \subset [n]$，$|J| \leq k$，使得 $\hat{f}(S) \neq 0$ 蕴涵 $S \subset J$。

_Proof._ 第一部分由 **命题 17.9.3** 即得。若 $f$ 只依赖 $J$ 中各位，则 $J$ 外无相关坐标，故每个非零项仅含 $J$ 中的变量。反之，若展开式仅含 $J$ 中的变量，则知道这些变量的值就能确定 $f$ 的值。

> _Rmk._ 也可直接由定义说明第一部分。若 $i$ 不相关，则对任意包含 $i$ 的 $S$，将所有输入按 $x$ 与 $x^{\oplus i}$ 配对。每对中 $f$ 的值相同，$x^S$ 的值恰相反，故 $\hat{f}(S) = 0$。反之，若所有含 $i$ 的项的系数均为零，则 $f$ 的展开式中不出现 $x_i$。

> _Rmk._ 一般地，设 $J \subset [n]$。固定 $J$ 中各位的取值为 $x_i$，其余各位独立均匀选取，记所得输入为 $Y$。若 $S \not\subset J$，则任取 $i \in S \backslash J$，仍可按第 $i$ 位配对，故 $\mathbb{E}[Y^S] = 0$。于是
> $$
> \mathbb{E}[f(Y)] = \sum_{S \subset J} \hat{f}(S) x^S
> $$
> 若将其余各位一律固定为 $1$，则 $Y^S = x^{S \cap J}$，原来含有这些位的项也可能对结果有贡献。

#### 定义 17.10.3 (次数)

称 **命题 17.6.3** 中唯一的多重线性多项式的总次数为 $f : \Omega_n \to \mathbb{R}$ 的 **次数 (degree)**。对 $f \not\equiv 0$，有

$$
\deg f = \max_{S \subset [n], \hat{f}(S) \neq 0} |S|
$$

约定零函数的次数为 $-\infty$。由 **命题 17.10.2**，若 $f$ 为 $k$-junta，则 $\deg f \leq k$。

#### 例子 17.10.4 (次数为二但依赖三个坐标的布尔函数)

考虑这样一个函数，由第一位决定读哪一位，若 $x_1 = 1$ 就输出 $x_2$，否则输出 $x_3$。其多项式表示为

$$
\begin{aligned}
f(x) &= \frac{1 + x_1}{2} x_2 + \frac{1 - x_1}{2} x_3 \\
&= \frac{x_2 + x_3 + x_1 x_2 - x_1 x_3}{2}
\end{aligned}
$$

故 $\deg f = 2$。而 $x_1, x_2, x_3$ 均在某个非零项中出现，故 $f$ 不是 $2$-junta。

> _Rmk._ 令 $\mathcal{A} = \{S \subset [n] \mid \hat{f}(S) \neq 0\}$。次数考察 $\mathcal{A}$ 中最大集合的大小，相关坐标数考察 $\displaystyle\bigcup_{S \in \mathcal{A}} S$ 的大小。即使每项至多含两个变量，各项也可以涉及不同的变量。

#### 定义 17.10.5 (各层的 Fourier 权重)

设 $f : \Omega_n \to \mathbb{R}$。对 $0 \leq j \leq n$，称下式为 $f$ 在第 $j$ 层的 **Fourier 权重 (Fourier weight)**

$$
W^j[f] = \sum_{S \subset [n], |S| = j} \hat{f}(S)^2
$$

由 **命题 17.2.2**，$\displaystyle\sum_{j = 0}^n W^j[f] = \mathbb{E}_x[f(x)^2]$。当 $f$ 取值于 $\{-1, 1\}$ 时，总权重恰为 $1$。例如在 **例子 17.10.4** 中，$W^1[f] = W^2[f] = \dfrac{1}{2}$，其余各层权重均为 $0$。

#### 推论 17.10.6 (总影响与次数)

> 任给布尔函数 $f : \Omega_n \to \{-1, 1\}$，有
> $$
> \text{I}(f) = \sum_{j = 0}^n j W^j[f] \leq \deg f
> $$

_Proof._ 将 **命题 17.9.3** 中总影响的表达式按 $|S|$ 分组即得等式。由于各层权重之和为 $1$，右侧是各非零项次数的加权平均，至多为其中最大的次数。

> _Rmk._ 考虑随机变量 $K$，其分布由 $\mathbb{P}(K = j) = W^j[f]$ 给出。则 $\mathbb{P}(K = 0) = \hat{f}(\varnothing)^2$，$\mathbb{P}(K > 0) = \text{Var}(f(X))$，而 $\mathbb{E}[K] = \text{I}(f)$，其中 $X \sim U(\Omega_n)$。

### 17.11 低次布尔函数的相关坐标数

由 **例子 17.10.4**，次数不超过 $k$ 的布尔函数未必为 $k$-junta。固定 $k$ 后，能否给出一个仅与 $k$ 有关的相关坐标数上界？

由 **推论 17.10.6**，所有坐标的影响之和至多为 $k$。故只须说明每个相关坐标的影响不至于太小。由 **命题 17.9.3**，这又归结为估计 $D_i f$ 在多大比例的输入上非零。

#### 引理 17.11.1 (非零多项式的支撑集)

> 设 $h : \Omega_n \to \mathbb{R}$ 不恒为 $0$，$k \in \mathbb{N}$，且 $\deg h \leq k$，则
> $$
> \mathbb{P}_x(h(x) \neq 0) \geq 2^{-k}
> $$

_Proof._ 令 $d = \deg h$，取 $S \subset [n]$ 使得 $|S| = d$ 且 $\hat{h}(S) \neq 0$。若 $d = 0$，则 $h$ 为非零常值函数，结论显然。以下设 $d > 0$。若能证明任意固定 $S$ 外的各坐标后，余下的 $2^d$ 个输入中至少有一个使得 $h$ 非零，则结论即得。

为此，任意固定 $S$ 外的坐标，将 $h$ 视为仅关于 $S$ 中各变量的多重线性多项式。考虑固定前的某一项 $\hat{h}(T) x^T$，固定后若要对 $x^S$ 的系数有贡献，必须有 $S \subset T$。但由 $S$ 的选取，所有严格包含 $S$ 的 $T$ 均满足 $\hat{h}(T) = 0$。

故固定后 $x^S$ 的系数仍为 $\hat{h}(S) \neq 0$。由 **命题 17.6.3** 中表示的唯一性，所得函数不恒为零。因此

$$
\mathbb{P}_x(h(x) \neq 0) \geq \frac{2^{n - d}}{2^n} = 2^{-d} \geq 2^{-k}
$$

#### 例子 17.11.2 (取等的情形)

当 $1 \leq k \leq n$ 时，令

$$
h(x) = \prod_{i = 1}^k \frac{1 - x_i}{2}
$$

则 $\deg h = k$，且 $h(x) \neq 0$ 当且仅当 $x_1 = \cdots = x_k = -1$，故上述下界 $2^{-k}$ 确能达到。

> _Rmk._ 这里允许 $h$ 取实值。若要求 $h$ 取值于 $\{-1, 1\}$，则它本身处处非零。接下来要用此引理考察的是布尔函数的离散偏导数，它恰好允许取值为 $0$。

#### 推论 17.11.3 (非零影响的下界)

> 设 $f : \Omega_n \to \{-1, 1\}$，$\deg f \leq k$，$k \in \mathbb{N}_+$，则对任意 $i \in [n]$ 有
> $$
> \text{Influence}_i(f) = 0 \lor \text{Influence}_i(f) \geq 2^{1 - k}
> $$

_Proof._ 若 $D_i f$ 恒为 $0$，则 $i$ 不相关。否则，由 **定义 17.9.2** 可知 $\deg D_i f \leq k - 1$。再由 **引理 17.11.1** 可知

$$
\text{Influence}_i(f) = \mathbb{P}_x(D_i f(x) \neq 0) \geq 2^{-(k - 1)}
$$

#### 定理 17.11.4 (Nisan–Szegedy 定理)

> 若 $f : \Omega_n \to \{-1, 1\}$ 且 $\deg f \leq k$，其中 $k \in \mathbb{N}_+$，则 $f$ 为 $k \cdot 2^{k - 1}$-junta。

_Proof._ 记 $J = \{i \in [n] \mid \text{Influence}_i(f) > 0\}$。一方面，每个相关坐标的影响至少为 $2^{1 - k}$，另一方面，总影响至多为 $k$。故由 **推论 17.11.3** 及 **推论 17.10.6** 可知

$$
|J| \cdot 2^{1 - k} \leq \sum_{i \in J} \text{Influence}_i(f) = \text{I}(f) \leq k
$$

即 $|J| \leq k \cdot 2^{k - 1}$。由 **命题 17.10.2** 即得结论。

> _Rmk._ 若允许 $f$ 取实值，则 $f(x) = \displaystyle\sum_{i = 1}^n x_i$ 的次数仅为 $1$，却依赖于所有坐标。上述证明中用到了布尔函数的两个性质，即各层权重之和为 $1$，而离散偏导数的平方恰为该位能否改变输出的示性函数。

### 17.12 噪声稳定性与低次逼近

前面要求 $f$ 的次数不超过 $k$，即所有次数大于 $k$ 的项的系数均为零。若只希望用一个次数不超过 $k$ 的多项式逼近 $f$，则可以将这一要求放宽到什么程度？

#### 定义 17.12.1 (Fourier 权重集中于低次项)

设 $f : \Omega_n \to \mathbb{R}$，$k \in \mathbb{N}$，$\epsilon \geq 0$。记

$$
f^{\leq k}(x) = \sum_{S \subset [n], |S| \leq k} \hat{f}(S) x^S, \quad W^{> k}[f] = \sum_{j = k + 1}^n W^j[f]
$$

若 $W^{> k}[f] \leq \epsilon$，则称 $f$ 的 Fourier 权重 **$\epsilon$-集中于次数不超过 $k$ 的项**。当 $\epsilon = 0$ 时，这恰好意味着 $\deg f \leq k$。

#### 命题 17.12.2 (最佳均方逼近)

> 任给 $f : \Omega_n \to \mathbb{R}$，有
> $$
> \min_{\deg g \leq k} \mathbb{E}_x[(f(x) - g(x))^2] = W^{> k}[f]
> $$
> 其中 $g$ 取遍 $\Omega_n$ 上次数不超过 $k$ 的实值函数，且仅当 $g = f^{\leq k}$ 时取等。

_Proof._ 对任意这样的 $g$，$f - f^{\leq k}$ 仅含次数大于 $k$ 的项，而 $f^{\leq k} - g$ 仅含次数不超过 $k$ 的项，故二者正交。于是

$$
\begin{aligned}
\mathbb{E}_x[(f(x) - g(x))^2] &= \mathbb{E}_x[(f(x) - f^{\leq k}(x))^2] + \mathbb{E}_x[(f^{\leq k}(x) - g(x))^2] \\
&= W^{> k}[f] + \mathbb{E}_x[(f^{\leq k}(x) - g(x))^2]
\end{aligned}
$$

最后一步用了 Parseval 等式。第二项非负，且恰在 $g = f^{\leq k}$ 时为零。

> _Rmk._ 即使 $f$ 取值于 $\{-1, 1\}$，截断后也未必如此。例如 **例子 17.10.4** 中，$f^{\leq 1}(x) = \dfrac{x_2 + x_3}{2}$ 在 $x_2 \neq x_3$ 时取值为 $0$。若要求逼近 $f$ 的低次函数也取值于 $\{-1, 1\}$，直接截断就未必可行。

若 $k$ 固定，截断后至多余下 $\displaystyle\sum_{j = 0}^{\min(k, n)} \binom{n}{j}$ 个系数，其个数关于 $n$ 为多项式量级。这是学习理论中关心低次逼近的一个原因。

由此可见，要估计均方误差，只须估计 $W^{> k}[f]$。若无法直接求出各层权重，能否通过观察函数值来估计这个量？

考虑一个单项式 $x^S$。若每位独立地以概率 $\delta$ 翻转，则该项变号当且仅当 $S$ 中有奇数位翻转。下面考察这一现象与 $|S|$ 的关系。

#### 定义 17.12.3 (相关的随机输入)

设 $x \in \Omega_n$，$\rho \in [0, 1]$。对每个 $i \in [n]$ 独立地作如下操作。以概率 $\rho$ 令 $Y_i = x_i$，否则在 $\{-1, 1\}$ 上重新均匀选取 $Y_i$。将所得 $Y$ 的分布记作 $N_{\rho}(x)$。

重新选取时仍有一半的概率得到原值。故记 $\delta = \dfrac{1 - \rho}{2}$，有

$$
\mathbb{P}(Y_i \neq x_i) = \delta, \quad \mathbb{P}(Y_i = x_i) = \rho + \frac{1 - \rho}{2} = 1 - \delta
$$

即等价地，各位独立地以概率 $\delta$ 翻转。反之，给定翻转概率 $0 \leq \delta \leq \dfrac{1}{2}$，相应的参数为 $\rho = 1 - 2 \delta$。

若先在 $\Omega_n$ 上均匀选取 $X$，再按 $N_{\rho}(X)$ 选取 $Y$，则称 $(X, Y)$ 为 **$\rho$-相关** 的一对随机输入。注意到

$$
\mathbb{E}[X_i Y_i] = (1 - \delta) - \delta = \rho
$$

#### 命题 17.12.4 (联合分布的对称性)

> 若 $(X, Y)$ 为 $\rho$-相关的，则 $(X, Y)$ 与 $(Y, X)$ 同分布。特别地，$Y$ 在 $\Omega_n$ 上均匀分布。

_Proof._ 任给 $x, y \in \Omega_n$，记其 Hamming 距离为 $h = \# \left\{ i \in [n] \mid x_i \neq y_i \right\}$。由各位独立翻转可得

$$
\mathbb{P}(X = x, Y = y) = \frac{1}{2^n} (1 - \delta)^{n - h} \delta^h
$$

右侧关于 $x, y$ 对称，故得证。这里及下文约定 $0^0 = 1$。

> _Rmk._ 当 $\rho = 1$ 时，$Y = X$。当 $\rho = 0$ 时，$Y$ 与 $X$ 相互独立，此时每位均重新选取，实际翻转的概率为 $\dfrac{1}{2}$。例如 $\rho = \dfrac{3}{5}$ 时，重新选取的概率为 $\dfrac{2}{5}$，翻转的概率只有 $\dfrac{1}{5}$。

#### 定义 17.12.5 (噪声算子)

设 $f : \Omega_n \to \mathbb{R}$，定义 **噪声算子 (noise operator)** $T_{\rho}$ 为

$$
(T_{\rho} f)(x) = \mathbb{E}_{Y \sim N_{\rho}(x)}[f(Y)]
$$

即固定原输入 $x$，将其加上噪声后再计算 $f$，最后对所有可能的结果取平均。即使 $f$ 取值于 $\{-1, 1\}$，$T_{\rho} f$ 也可以取严格介于两者之间的值。

#### 例子 17.12.6 (二维情形)

记 $p = \dfrac{1 + \rho}{2}$，$q = \dfrac{1 - \rho}{2}$，则每一坐标保持原值、改变原值的概率分别为 $p, q$。以 $+$ 与 $-$ 分别简记 $1$ 与 $-1$，有

$$
(T_{\rho} f)(++) = p^2 f(++) + pq f(+-) + pq f(-+) + q^2 f(--)
$$

按 $++, +-, -+, --$ 的次序排列输入，并将各函数写成列向量，则

$$
T_{\rho} f = \begin{bmatrix}
p^2 & pq & pq & q^2 \\
pq & p^2 & q^2 & pq \\
pq & q^2 & p^2 & pq \\
q^2 & pq & pq & p^2
\end{bmatrix} f
$$

每一行之和为 $1$，因而常值函数不变。每一列之和也为 $1$，因而所有函数值的平均数不变。前者即 $T_{\rho} 1 = 1$，后者即 $\widehat{T_{\rho} f}(\varnothing) = \hat{f}(\varnothing)$。

例如 $\rho = \dfrac{1}{2}$ 时，$p = \dfrac{3}{4}$，$q = \dfrac{1}{4}$。在 $++$ 处计算平均时，四点分别分得 $\dfrac{9}{16}, \dfrac{3}{16}, \dfrac{3}{16}, \dfrac{1}{16}$ 的权重。若对四点一律赋值 $1$，则平均值仍为 $1$。若赋值为 $x_1$，则有

$$
(T_{\rho} \chi_{\{1\}})(++) = \frac{9 + 3 - 3 - 1}{16} = \frac{1}{2}
$$

这里 $x_1$ 的正负只与第一位是否翻转有关。对于一般的 $S$，可以逐坐标计算。

#### 命题 17.12.7 (噪声算子对特征的作用)

> 对任意 $\rho \in [0, 1]$，$S \subset [n]$ 及 $f : \Omega_n \to \mathbb{R}$，有
> $$
> T_{\rho} \chi_S = \rho^{|S|} \chi_S, \quad \widehat{T_{\rho} f}(S) = \rho^{|S|} \hat{f}(S)
> $$

_Proof._ 令 $\delta = \dfrac{1 - \rho}{2}$，$Z = (Z_1, \cdots, Z_n)$，其中各 $Z_i$ 相互独立且 $\mathbb{P}(Z_i = -1) = \delta$，$\mathbb{P}(Z_i = 1) = 1 - \delta$。则 $xZ$ 服从 $N_{\rho}(x)$，故

$$
(T_{\rho} f)(x) = \mathbb{E}[f(xZ)] = \mathbb{E}[f(xZ^{-1})]
$$

于是 $T_{\rho}$ 恰为 **命题 17.4.4** 中的随机平移。由 **引理 17.7.1** 及各位的独立性可知

$$
\mathcal{F} P_Z(S) = \mathbb{E}[Z^S] = \prod_{i \in S} \mathbb{E}[Z_i] = (1 - 2 \delta)^{|S|} = \rho^{|S|}
$$

代入 **命题 17.4.4** 即得两式。

> _Rmk._ 用 $\{0, 1\}$ 表示输入时，令 $V_1, \cdots, V_n$ 相互独立且均服从 $\text{Ber}(\delta)$。令 $V = (V_1, \cdots, V_n)$，则 $\varphi(V)$ 与 $Z$ 同分布。对 $b : \mathbb{Z}_2^n \to \mathbb{R}$，有
> $$
> (T_{\rho} b)(u) = \mathbb{E}[b(u \oplus V)], \quad \widehat{T_{\rho} b}(a) = \rho^{|a|} \hat{b}(a)
> $$
> 这里 $|a|$ 为 $a$ 的 Hamming 重量。事实上，若 $a$ 为 $S$ 的示性向量，则 $\chi_a(V) = \varphi(V)^S$ 与 $Z^S$ 同分布，故计算中出现的是同一个期望。

在 **例子 17.12.6** 中，将坐标基换为 $1, x_1, x_2, x_1 x_2$ 后，$T_{\rho}$ 的矩阵即为 $\text{diag}(1, \rho, \rho, \rho^2)$。

#### 定义 17.12.8 (噪声稳定性, 噪声敏感度)

设 $(X, Y)$ 为 $\rho$-相关的，$\delta = \dfrac{1 - \rho}{2}$，$f : \Omega_n \to \{-1, 1\}$。称下列两个量分别为 $f$ 的 **噪声稳定性 (noise stability)** 与 **噪声敏感度 (noise sensitivity)**

$$
\text{Stab}_{\rho}[f] = \mathbb{E}[f(X) f(Y)], \quad \text{NS}_{\delta}[f] = \mathbb{P}(f(X) \neq f(Y))
$$

由 $f(X) f(Y)$ 只取 $\pm 1$ 可知 $\text{Stab}_{\rho}[f] = 1 - 2 \text{NS}_{\delta}[f]$。注意这两个量的下标分别取相关系数与翻转概率。

#### 定理 17.12.9 (噪声稳定性的 Fourier 表达式)

> 对任意 $f : \Omega_n \to \{-1, 1\}$ 及 $\rho \in [0, 1]$，有
> $$
> \text{Stab}_{\rho}[f] = \sum_{S \subset [n]} \rho^{|S|} \hat{f}(S)^2 = \sum_{j = 0}^n \rho^j W^j[f]
> $$

_Proof._ 先给定 $X$，再对 $Y$ 取期望。由 **命题 17.2.2** 及 **命题 17.12.7** 可知

$$
\begin{aligned}
\text{Stab}_{\rho}[f] &= \mathbb{E}_X[f(X) \mathbb{E}[f(Y) \mid X]] \\
&= \langle f, T_{\rho} f \rangle \\
&= \sum_{S \subset [n]} \hat{f}(S) \widehat{T_{\rho} f}(S) \\
&= \sum_{S \subset [n]} \rho^{|S|} \hat{f}(S)^2
\end{aligned}
$$

再按 $|S|$ 分组即可。

取 **推论 17.10.6** 后定义的随机变量 $K$。上式说明 $\text{Stab}_{\rho}[f] = \mathbb{E}[\rho^K]$ 恰为 $K$ 的概率生成函数在 $\rho$ 处的值。特别地，有

$$
\text{Stab}_1[f] = 1, \quad \text{Stab}_0[f] = \mathbb{P}(K = 0) = (\mathbb{E}[f(X)])^2
$$

例如由 **例子 17.6.6** 可知 $\text{Maj}_3$ 的三个一次项及一个三次项的系数的绝对值均为 $\dfrac{1}{2}$，故

$$
\text{Stab}_{\rho}[\text{Maj}_3] = \frac{3}{4} \rho + \frac{1}{4} \rho^3
$$

#### 推论 17.12.10 (噪声敏感度与总影响)

> 对任意布尔函数 $f : \Omega_n \to \{-1, 1\}$，有
> $$
> \lim_{\delta \to 0^+} \frac{\text{NS}_{\delta}[f]}{\delta} = \text{I}(f)
> $$

_Proof._ 由 $\rho = 1 - 2 \delta$ 及 **定义 17.12.8**，左侧恰为上述概率生成函数在 $1$ 处的左导数。由 **定理 17.12.9** 及 **推论 17.10.6** 可知

$$
\lim_{\rho \to 1^-} \frac{1 - \text{Stab}_{\rho}[f]}{1 - \rho} = \sum_{j = 1}^n j W^j[f] = \mathbb{E}[K] = \text{I}(f)
$$

例如，由 **例子 17.6.6**，$\text{I}(\text{Maj}_3) = \dfrac{3}{4} + 3 \cdot \dfrac{1}{4} = \dfrac{3}{2}$。另一方面，每一票起决定作用恰好要求其余两票相异，故直接由定义也得到 $\text{I}(\text{Maj}_3) = 3 \cdot \dfrac{1}{2}$。

#### 命题 17.12.11 (噪声敏感度与低次逼近)

> 设 $f : \Omega_n \to \{-1, 1\}$，$0 < \delta \leq \dfrac{1}{2}$，$k = \left\lfloor \dfrac{1}{\delta} \right\rfloor$，则
> $$
> W^{> k}[f] \leq \frac{2}{1 - e^{-2}} \text{NS}_{\delta}[f] \leq 3 \text{NS}_{\delta}[f]
> $$

_Proof._ 由 **定理 17.12.9** 及 $\displaystyle\sum_{j = 0}^n W^j[f] = 1$ 可知

$$
2 \text{NS}_{\delta}[f] = 1 - \text{Stab}_{1 - 2 \delta}[f] = \sum_{j = 0}^n (1 - (1 - 2 \delta)^j) W^j[f]
$$

我们希望由上式控制高次项的权重之和，故只需使这些项前面的系数均有一个正的常数下界。注意到当 $j > k$ 时，$\delta j > 1$，于是

$$
0 \leq (1 - 2 \delta)^j \leq e^{-2 \delta j} \leq e^{-2}
$$

故舍去 $j \leq k$ 的各项后，有

$$
2 \text{NS}_{\delta}[f] \geq (1 - e^{-2}) \sum_{j = k + 1}^n W^j[f] = (1 - e^{-2}) W^{> k}[f]
$$

整理即得。

由 **命题 17.12.2**，若 $0 < \delta \leq \dfrac{1}{2}$ 且每个 bit 独立地以概率 $\delta$ 翻转后，输出改变的概率至多为 $\epsilon$，则存在次数不超过 $\left\lfloor \dfrac{1}{\delta} \right\rfloor$ 的实多项式 $g$ 使得

$$
\mathbb{E}_x[(f(x) - g(x))^2] \leq 3 \epsilon
$$

> _Rmk._ 例如每位独立地以 $\dfrac{1}{10}$ 的概率翻转，若输出改变的概率至多为 $\dfrac{1}{100}$，则截去所有次数大于 $10$ 的项后，均方误差至多为 $\dfrac{3}{100}$。这一结论与输入的位数 $n$ 无关。

> _Rmk._ 这里固定的是每位的翻转概率。只说某个函数在极小的噪声下很稳定并不能保证一个固定的次数上界，因为当 $\delta$ 减小时，允许保留的次数也随之增大。
