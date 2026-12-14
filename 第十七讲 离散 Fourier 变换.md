### 17.1 有限交换群上的特征

#### 定义 17.1.1 (特征, 对偶群)

设 $(G, +)$ 为有限交换群，记 $N = |G|$。记 $\mathcal{S}^1 = \{z \in \mathbb{C} \mid |z| = 1\}$，其上的运算为复数乘法。称群同态 $\chi : G \to \mathcal{S}^1$ 为 $G$ 的一个 **特征 (character)**。换言之，

$$
\chi(x + y) = \chi(x)\chi(y), \quad \forall x, y \in G
$$

在逐点乘法下，$G$ 的全体特征构成一个交换群，称为 $G$ 的 **对偶群 (dual group)**，记作 $\widehat{G}$。其中单位元为恒等于 $1$ 的函数，称为**平凡特征**。注意到

$$
\chi(-x) = \chi(x)^{-1} = \overline{\chi(x)}, \quad \chi(x)^N = \chi(Nx) = \chi(0) = 1
$$

故任一特征的取值均为 $N$ 次单位根。

#### 命题 17.1.2 (有限交换群的特征)

> 由 **定理 6.2.10**，可固定一个同构 $G \cong \displaystyle\prod_{i = 1}^k \mathbb{Z}_{n_i}$，其中 $n_i \in \mathbb{N}_+$。以下将 $G$ 中的元素与其在此同构下的像等同。记 $\omega_m = e^{\frac{2 \pi \text{i}}{m}}$，则 $G$ 的全部特征恰为
> $$
> \chi_a(x) = \prod_{i = 1}^k \omega_{n_i}^{a_i x_i}, \quad a = (a_1, \cdots, a_k) \in G
> $$
> 且 $a \mapsto \chi_a$ 给出 $G$ 到 $\widehat{G}$ 的一个同构。

_Proof._ 由于 $\omega_{n_i}^{n_i} = 1$，上式与各坐标代表元的选取无关。由指数的运算法则，$\chi_a$ 为特征，且 $\chi_{a + b} = \chi_a \chi_b$。

反之，任给 $\chi \in \widehat{G}$，记 $c_i$ 为第 $i$ 个标准基向量。由 $n_i c_i = 0$ 可知 $\chi(c_i)^{n_i} = 1$，故存在唯一的 $a_i \in \mathbb{Z}_{n_i}$ 使得 $\chi(c_i) = \omega_{n_i}^{a_i}$。于是

$$
\chi(x) = \chi\left( \sum_{i = 1}^k x_i c_i \right)
= \prod_{i = 1}^k \chi(c_i)^{x_i}
= \prod_{i = 1}^k \omega_{n_i}^{a_i x_i} = \chi_a(x)
$$

故上述同态为双射，特别地，$|\widehat{G}| = \displaystyle\prod_{i = 1}^k n_i = N$。

> _Rmk._ 一旦固定上述表示，就有 $\chi_a(x) = \chi_x(a)$，因为对每个 $i$ 都有 $a_i x_i = x_i a_i$。这里用到了所选的同构 $G \cong \widehat{G}$。在一般的记号下，$\chi$ 是函数，$x$ 是群元素，二者的地位并不相同。

#### 定义 17.1.3 (函数空间上的内积)

记 $\mathbb{C}^G$ 为全体从 $G$ 到 $\mathbb{C}$ 的函数构成的线性空间。在其上定义内积

$$
\langle f, g \rangle = \frac{1}{N} \sum_{x \in G} f(x) \overline{g(x)} = \mathbb{E}_x [f(x) \overline{g(x)}]
$$

其中 $x$ 在 $G$ 上均匀选取。以下未指明分布的 $\mathbb{E}_x$ 均作此解。

此内积关于第一个变量**线性**，关于第二个变量**共轭线性**。

#### 引理 17.1.4 (非平凡特征的均值)

> 任给 $a \in G$，有 $\mathbb{E}_x[\chi_a(x)] = [a = 0]$。

_Proof._ 若 $a = 0$ 则显然。否则取 $1 \leq i \leq k$ 使得 $a_i \neq 0$，固定其余各坐标，记 $r = \omega_{n_i}^{a_i}$，则 $r \neq 1$ 且 $r^{n_i} = 1$，故对第 $i$ 个坐标取平均即得

$$
\frac{1}{n_i} \sum_{t = 0}^{n_i - 1} r^t = \frac{1 - r^{n_i}}{n_i(1 - r)} = 0
$$

再对其余坐标取平均即可。

> _Rmk._ 也可以直接由群的结构证明。若 $\chi = \chi_a$ 非平凡（也即 $a \neq 0$），取 $y \in G$ 使得 $\chi(y) \neq 1$。由于 $x \mapsto x + y$ 为双射，$\mathbb{E}_x[\chi(x)] = \mathbb{E}_x[\chi(x + y)] = \chi(y)\mathbb{E}_x[\chi(x)]$，故 $\mathbb{E}_x[\chi(x)] = 0$。

#### 定理 17.1.5 (特征的正交性)

> $\{\chi_a\}_{a \in G}$ 为 $\mathbb{C}^G$ 的一组标准正交基。

_Proof._ 由 **引理 17.1.4** 可知

$$
\begin{aligned}
\langle \chi_a, \chi_b \rangle
&= \mathbb{E}_x [\chi_a(x) \overline{\chi_b(x)}] \\
&= \mathbb{E}_x [\chi_x(a) \chi_x(b)^{-1}] \\
&= \mathbb{E}_x[\chi_x(a - b)] \\
&= \mathbb{E}_x[\chi_{a - b}(x)] \\
&= [a = b]
\end{aligned}
$$

又由于 $|\widehat{G}| = |G| = \dim \mathbb{C}^G$，$\{\chi_a\}_{a \in G}$ 确为 $\mathbb{C}^G$ 的一组标准正交基。明所欲证。

> _Rmk._ 亦可直接写成 $\chi_a \overline{\chi_b} = \chi_a \chi_{-b} = \chi_{a - b}$。共轭已经将 $b$ 换成了 $-b$，无须再将 $x$ 换成 $-x$。

### 17.2 离散 Fourier 变换

#### 定义 17.2.1 (离散 Fourier 变换)

由 **定理 17.1.5**，对任意 $f \in \mathbb{C}^G$，存在唯一的 $\hat{f} \in \mathbb{C}^G$ 使得

$$
f(x) = \sum_{a \in G} \hat{f}(a) \chi_a(x), \quad \forall x \in G
$$

称 $\hat{f}$ 为 $f$ 的 **离散 Fourier 变换 (discrete Fourier transform)**，称 $\hat{f}(a)$ 为 $f$ 在 $a$ 处的 **Fourier 系数**。上式由 $\hat{f}$ 恢复 $f$，称为 **Fourier 逆变换**。

对等式两侧与 $\chi_a$ 作内积即得

$$
\langle f, \chi_a \rangle = \sum_{b \in G} \hat{f}(b) \langle \chi_b, \chi_a \rangle = \hat{f}(a)
$$

故 $\hat{f}(a) = \mathbb{E}_x [f(x) \overline{\chi_a(x)}]$。特别地，$\hat{f}(0) = \mathbb{E}_x[f(x)]$。由内积关于第一个变量线性，任给 $c, d \in \mathbb{C}$，有 $\widehat{cf + dg} = c \hat{f} + d \hat{g}$。

#### 命题 17.2.2 (Plancherel 等式 / 广义 Parseval 等式, Parseval 等式)

> 任给 $f, g \in \mathbb{C}^G$，有
> $$
> \langle f, g \rangle = \sum_{a \in G} \hat{f}(a) \overline{\hat{g}(a)} = N \langle \hat{f}, \hat{g} \rangle
> $$
> 特别地，$\mathbb{E}_x[|f(x)|^2] = \displaystyle\sum_{a \in G} |\hat{f}(a)|^2$。

_Proof._ 将 $f, g$ 按上述标准正交基展开，有

$$
\begin{aligned}
\langle f, g \rangle
&= \sum_{a, b \in G} \hat{f}(a) \overline{\hat{g}(b)} \langle \chi_a, \chi_b \rangle \\
&= \sum_{a \in G} \hat{f}(a) \overline{\hat{g}(a)}
\end{aligned}
$$

再令 $g = f$ 即可。若两端均取通常的向量范数 $\|f\|_2^2 = \displaystyle\sum_{x \in G} |f(x)|^2$，则 $\|f\|_2^2 = N \|\hat{f}\|_2^2$。

> _Rmk._ 令 $\tilde{f} = \sqrt{N} \hat{f}$，就得到对称的写法
> $$
> \tilde{f}(a) = \frac{1}{\sqrt{N}} \sum_{x \in G} f(x) \overline{\chi_a(x)}, \quad f(x) = \frac{1}{\sqrt{N}} \sum_{a \in G} \tilde{f}(a) \chi_a(x)
> $$
> 此时 $\|\tilde{f}\|_2 = \|f\|_2$，即该变换为酉变换。注意 **定义 17.1.3** 的内积中已经除过一次 $N$。

### 17.3 卷积

#### 定义 17.3.1 (卷积)

设 $f, g \in \mathbb{C}^G$，定义二者的 **卷积 (convolution)** 为

$$
(f \circ g)(x) = \frac{1}{N} \sum_{y \in G} f(y) g(x - y)
$$

由定义可见 $(f, g) \mapsto f \circ g$ 为双线性映射。将求和变量 $y$ 换为 $x - y$ 即得 $f \circ g = g \circ f$。

#### 引理 17.3.2 (特征的卷积)

> 任给 $a, b \in G$，有 $\chi_a \circ \chi_b = [a = b] \chi_b$。

_Proof._ 由 $\chi_b(x - y) = \chi_b(x) \overline{\chi_b(y)}$ 及 **定理 17.1.5**，

$$
\begin{aligned}
(\chi_a \circ \chi_b)(x)
&= \frac{1}{N} \sum_{y \in G} \chi_a(y) \chi_b(x - y) \\
&= \chi_b(x) \frac{1}{N} \sum_{y \in G} \chi_a(y) \overline{\chi_b(y)} \\
&= \chi_b(x) \langle \chi_a, \chi_b \rangle \\
&= [a = b] \chi_b(x)
\end{aligned}
$$

#### 定理 17.3.3 (卷积定理)

> 任给 $f, g \in \mathbb{C}^G$，有 $\widehat{f \circ g} = \hat{f} \cdot \hat{g}$，其中 $\cdot$ 表示逐点乘法。

_Proof._ 由卷积的双线性及 **引理 17.3.2**，

$$
\begin{aligned}
f \circ g
&= \left( \sum_{a \in G} \hat{f}(a) \chi_a \right) \circ \left( \sum_{b \in G} \hat{g}(b) \chi_b \right) \\
&= \sum_{a, b \in G} \hat{f}(a) \hat{g}(b) (\chi_a \circ \chi_b) \\
&= \sum_{a \in G} \hat{f}(a) \hat{g}(a) \chi_a
\end{aligned}
$$

比较两侧的 Fourier 系数即得。

> _Rmk._ 上式最后一行是函数 $f \circ g$ 的展开，逐点积 $\hat{f} \cdot \hat{g}$ 给出的正是它在这组基下的 **坐标**。

### 17.4 布尔函数的 Fourier 分析

以下取 $G = \mathbb{Z}_2^n$，群运算记作 $\oplus$。由于 $\omega_2 = -1$，有

$$
\chi_a(x) = \prod_{i = 1}^n (-1)^{a_i x_i} = (-1)^{\sum_{i = 1}^n a_i x_i}
$$

因此所有特征均为实值函数。若 $a$ 的支撑集为 $S$，则 $\chi_a(x)$ 仅取决于 $\displaystyle\sum_{i \in S} x_i$ 的奇偶性。

#### 例子 17.4.1 (特征的取值表)

在 $\mathbb{Z}_2^2$ 上，将 $a, x$ 均按 $00, 01, 10, 11$ 排列。以 $a$ 为行标，$x$ 为列标，有

$$
(\chi_a(x))_{a, x} = \begin{bmatrix}
1 & 1 & 1 & 1 \\
1 & -1 & 1 & -1 \\
1 & 1 & -1 & -1 \\
1 & -1 & -1 & 1
\end{bmatrix}
$$

这里每行对应一个特征。

在 $\mathbb{Z}_2^4$ 上，写 $x = (u, v)$，其中 $u, v \in \mathbb{Z}_2^2$。固定 $a = 0110$，以 $u, v$ 为行、列标，则

$$
(\chi_{0110}(u, v))_{u, v}
= (\chi_{01}(u) \chi_{10}(v))_{u, v}
= \begin{bmatrix} 1 \\ -1 \\ 1 \\ -1 \end{bmatrix} \begin{bmatrix} 1 & 1 & -1 & -1 \end{bmatrix}
$$

这里的 $16$ 个元素是同一个特征在 $16$ 个输入上的取值。

#### 定义 17.4.2 (布尔函数, 平衡性)

称 $f : \{0, 1\}^n \to \{0, 1\}$ 为 **布尔函数 (Boolean function)**。若 $\mathbb{P}_x[f(x) = 1] = \dfrac{1}{2}$，则称 $f$ **平衡 (balanced)**。

也常将输出写作 $F(x) = (-1)^{f(x)} = 1 - 2f(x)$。由于常值函数 $1 = \chi_0$，有

$$
\hat{F}(a) = [a = 0] - 2 \hat{f}(a)
$$

故 $a \neq 0$ 时有 $\hat{F}(a) = -2 \hat{f}(a)$。特别地，$f$ 平衡当且仅当 $\hat{F}(0) = 0$。

#### 定义 17.4.3 (影响)

记 $e_i$ 为第 $i$ 个标准基向量，定义第 $i$ 位对 $f$ 的 **影响 (influence)** 为

$$
\text{Influence}_i(f) = \mathbb{P}_x[f(x) \neq f(x \oplus e_i)]
$$

常值函数的每一位影响均为 $0$，异或函数的每一位影响均为 $1$。

### 17.5 概率分布的 Fourier 变换

#### 定义 17.5.1 (求和形式的卷积与 Fourier 变换)

设 $X, Y$ 为取值于 $G$ 的两个独立的随机变量，记 $P_X(x) = \mathbb{P}[X = x]$。则

$$
\begin{aligned}
P_{X + Y}(z) &= \sum_{x \in G} \mathbb{P}[X = x, Y = z - x] \\
&= \sum_{x \in G} P_X(x) P_Y(z - x) \\
&= N (P_X \circ P_Y)(z)
\end{aligned}
$$

为使独立和的分布恰为各自分布的卷积，任给 $f, g \in \mathbb{C}^G$，另记

$$
(f * g)(z) = \sum_{x \in G} f(x) g(z - x), \quad \mathcal{F} f(a) = \sum_{x \in G} f(x) \overline{\chi_a(x)}
$$

即 $f * g = N(f \circ g)$，$\mathcal{F} f = N \hat{f}$。由 **定理 17.3.3** 有

$$
\mathcal{F}(f * g) = N^2 \widehat{f \circ g} = (N \hat{f}) \cdot (N \hat{g}) = \mathcal{F} f \cdot \mathcal{F} g
$$

相应的逆变换及 Parseval 等式分别为

$$
f(x) = \frac{1}{N} \sum_{a \in G} \mathcal{F} f(a) \chi_a(x), \quad \sum_{x \in G} |f(x)|^2 = \frac{1}{N} \sum_{a \in G} |\mathcal{F} f(a)|^2
$$

> _Rmk._ 此时 $\mathcal{F} P_X(a) = \mathbb{E}[\overline{\chi_a(X)}]$，期望按 $X$ 自身的分布取。特别地，$\mathcal{F} P_X(0) = 1$。\
> 记 $\delta_t(x) = [x = t]$，$U$ 为 $G$ 上的均匀分布，则 $\mathcal{F} \delta_t(a) = \overline{\chi_a(t)}$，$\mathcal{F} U(a) = [a = 0]$。

#### 引理 17.5.2 (全变差距离的上界)

> 设 $P, Q$ 为 $G$ 上的概率分布，则
> $$
> \Delta_{\text{TV}}(P, Q) \leq \frac{1}{2} \sqrt{\sum_{a \neq 0} |\mathcal{F} P(a) - \mathcal{F} Q(a)|^2}
> $$

_Proof._ 记 $D = P - Q$。由 **定义 11.2.1**、Cauchy 不等式及 **命题 17.2.2** 可知

$$
4 \Delta_{\text{TV}}(P, Q)^2 = \left( \sum_{x \in G} |D(x)| \right)^2 \leq N \sum_{x \in G} |D(x)|^2 = \sum_{a \in G} |\mathcal{F} D(a)|^2
$$

注意 $\mathcal{F} D(0) = 1 - 1 = 0$ 即得。

### 17.6 离散 Fourier 变换的应用

#### 例子 17.6.1 (linear seeded smudger)

> 设 $X_1, \cdots, X_n$ 相互独立且均服从 $\text{Ber} \left( \dfrac{1}{2} \right)$。现欲选取一组公开的正整数 $c_1, \cdots, c_n$，使得观察者看到
> $$
> Y_s = s + \sum_{i = 1}^n c_i X_i
> $$
> 后，很难判断秘密 bit $s$ 取 $0$ 还是 $1$。具体地，希望 $\Delta_{\text{TV}}(P_{Y_0}, P_{Y_1})$ 尽可能小。

> _Rmk._ 这个问题的实质是如何利用若干独立均匀随机 bit 构造一个整数值随机变量 $Z$，使得其分布在平移一个单位后几乎不变。如此一来，即使观察者知道 $Z$ 的分布并观测到 $s + Z$，也很难判断 $s$ 的取值。进一步，我们希望在部分随机 bit 泄露后，剩余的随机 bit 仍能起到上述作用。

先取 $c_i = 2^{i - 1}$。由二进制表示的唯一性可知 $Y_0, Y_1$ 分别在 $\{0, \cdots, 2^n - 1\}$ 及 $\{1, \cdots, 2^n\}$ 上均匀分布。两个分布仅在两端点处不同，故

$$
\Delta_{\text{TV}}(P_{Y_0}, P_{Y_1}) = \frac{1}{2} (2^{-n} + 2^{-n}) = 2^{-n}
$$

现在假设观察者还能知道其中一部分 $X_i$ 的值，且选取系数时尚不知道哪些位会泄露。例如若 $X_1$ 泄露，观察者就能直接由 $Y_s - X_1$ 的奇偶性确定 $s$，这是我们不希望看到的！

记未泄露的下标集为 $S$，大小 $m = |S|$。减去已知的各项后，观察者看到的是

$$
s + Z, \quad Z = \sum_{i \in S} c_i X_i
$$

改为**独立均匀随机**地从 $[B] = \{1, \cdots, B\}$ 中选取 $C_1, \cdots, C_n$，且使其与各 $X_i$ 独立。设 $S$ 固定或独立于上述随机变量，记 $C = (C_1, \cdots, C_n)$。条件于 $S$ 及全部系数后，记

$$
d(C, S) = \Delta_{\text{TV}}(P_{Z + 1 \mid C, S}, P_{Z \mid C, S}), \quad Z = \sum_{i \in S} C_i X_i
$$

由于各系数独立同分布，对任一固定的 $S$，$d(C, S)$ 关于 $C$ 的分布仅依赖于 $m$，故可将未泄露的变量重新编号为 $1, \cdots, m$。

下面我们尝试利用离散 Fourier 变换说明上述构造的有效性。

固定 $c = (c_1, \cdots, c_m) \in [B]^m$，以下暂略去对系数的条件。注意到

$$
P_Z(t) = \frac{1}{2^m} \# \left\{ A \subseteq [m] \ \middle| \ \sum_{i \in A} c_i = t \right\}
$$

故 $Z$ 的分布实际上描述了 $c_1, \cdots, c_m$ 的各个子集和出现的频率。我们希望

$$
\Delta_{\text{TV}}(P_{Z + 1}, P_Z) = \frac{1}{2} \sum_{t \in \mathbb{Z}} |P_Z(t - 1) - P_Z(t)|
$$

尽可能小，直观上即希望这些子集和的分布足够平滑，使得将整个分布向右平移一个单位后几乎看不出变化。

直接考察各个子集和出现的次数似乎并不容易。不过，注意到 $Z$ 为若干独立随机变量之和，其分布可由卷积给出，而卷积在 Fourier 变换下恰好对应逐点乘法。因此我们不妨转而考察其 Fourier 系数。

取整数 $M > mB + 1$。由于 $Z, Z + 1$ 均取值于 $\{0, \cdots, mB + 1\}$，在此集合上模 $M$ 为单射，故可将二者视作 $\mathbb{Z}_M$ 上的随机变量而不改变其分布间的全变差距离。

记 $D_c = P_{Z + 1} - P_Z$。由 **引理 17.5.2** 可知

$$
d(c, S) \leq \frac{1}{2} \sqrt{\sum_{a \neq 0} |\mathcal{F} D_c(a)|^2}
$$

故只需说明右侧的平方和足够小。

注意 $P_{Z + 1} = \delta_1 * P_Z, P_Z = \delta_0 * P_Z$，且各 $c_i X_i$ 相互独立，故

$$
\begin{aligned}
D_c &= (\delta_1 - \delta_0) * P_Z \\
&= (\delta_1 - \delta_0) * P_{c_1 X_1} * \cdots * P_{c_m X_m}
\end{aligned}
$$

又由于 $P_{c_i X_i} = \dfrac{1}{2}(\delta_0 + \delta_{c_i})$，记 $\omega_M = e^{\frac{2 \pi \text{i}}{M}}$，则由 **定义 17.5.1** 可知

$$
\begin{aligned}
\mathcal{F} D_c(a) &= (\mathcal{F} \delta_1(a) - \mathcal{F} \delta_0(a)) \cdot \prod_{i = 1}^m \mathcal{F} P_{c_i X_i}(a) \\
&= (\omega_M^{-a} - 1) \prod_{i = 1}^m \frac{1 + \omega_M^{-a c_i}}{2}
\end{aligned}
$$

记 $r = \min(a, M - a)$，其中取 $a$ 的代表元使得 $0 \leq a < M$。下面将进行定量分析，大致思路是：

- 对 $r$ 很小的“低频成分”而言，在平移一个单位后本就变化很小；
- 对 $r$ 很大的“高频成分”而言，可通过引入足够多的独立随机变量使其衰减。

#### 命题 17.6.2 (例子 17.6.1 的定量估计)

> 沿用 **例子 17.6.1** 的设定。任给 $m, B \in \mathbb{N}_+$ 及固定的 $m$ 元集 $S$，取 $M = mB + 2$，则
> $$
> \mathbb{E}_C[d(C, S)^2] \leq \frac{(2m + 5) \pi^2}{B^2} + M \left( \frac{3}{4} \right)^m
> $$
> 特别地，取 $B = \left\lceil \left( \dfrac{6}{5} \right)^m \right\rceil$，有 $\mathbb{E}_C[d(C, S)] = 2^{-\Omega(m)}$。

_Proof._ 记 $z = \omega_M^{-a}$。由各系数的独立性可知

$$
\begin{aligned}
\mathbb{E}_C[|\mathcal{F} D_C(a)|^2]
&= |z - 1|^2 \left( \mathbb{E}_{c \sim U([B])} \left| \frac{1 + z^c}{2} \right|^2 \right)^m \\
&= |z - 1|^2 \left( \frac{1}{2} + \frac{1}{2} \text{Re} \left( \frac{1}{B} \sum_{c = 1}^B z^c \right) \right)^m
\end{aligned}
$$

对 $r = \min(a, M - a)$ 分类讨论：

- (1) 若 $r < \dfrac{M}{B}$，则 $|z - 1| \leq \dfrac{2 \pi}{B}$，故上式至多为 $\dfrac{4 \pi^2}{B^2}$。这样的频率只可能位于区间的两端，其数量

$$
\# \left\{ a \in \{0, \cdots, M - 1\} \mid r < \frac{M}{B} \right\} < \frac{2M}{B} + 1 \leq 2m + 5
$$

- (2) 若 $r \geq \dfrac{M}{B}$，则 $z \neq 1$。由等比数列求和及割线放缩可知

$$
\left|\frac{1}{B}\sum_{c = 1}^B z^c\right|
= \frac{|1 - z^B|}{B |1 - z|}
\leq \frac{1}{B \sin \frac{\pi r}{M}}
\leq \frac{M}{2Br} \leq \frac{1}{2}
$$

- 故此时 $\mathbb{E}_C[|\mathcal{F} D_C(a)|^2] \leq 4 \left( \dfrac{3}{4} \right)^m$。

总之由 **引理 17.5.2** 即得

$$
\mathbb{E}_C[d(C, S)^2] \leq \frac{1}{4} \left( \frac{4 \pi^2}{B^2} \cdot (2m + 5) + 4 \left( \dfrac{3}{4} \right)^m \cdot M \right) = \frac{(2m + 5) \pi^2}{B^2} + M \left( \frac{3}{4} \right)^m
$$

特别地，取 $B = \left\lceil \left( \dfrac{6}{5} \right)^m \right\rceil$，右侧两项分别为 $O \left( m \left( \dfrac{25}{36} \right)^m \right)$ 与 $O \left( m \left( \dfrac{9}{10} \right)^m \right)$，故此时

$$
\mathbb{E}_C[d(C, S)] \leq \sqrt{\mathbb{E}_C[d(C, S)^2]} = 2^{-\Omega(m)}
$$

> _Rmk._ 事实上，任取常数 $c \in \left( 1, \dfrac{4}{3} \right)$，令 $B = \lceil c^m \rceil$，均可使上述两项随 $m$ 的增长而指数衰减。

#### 例子 17.6.3 (XOR of permutations)

> 令 $H = \mathbb{Z}_2^n$，$N = |H| = 2^n$。设 $1 \leq q \leq N$。在 $H$ 上独立均匀选取两个置换 $P_1, P_2$，定义随机函数
> $$
> F(x) = P_1(x) \oplus P_2(x)
> $$
> 设 $R$ 从 $H$ 到 $H$ 的所有函数中均匀选取。现固定 $q$ 个两两不同的输入 $x_1, \cdots, x_q$，考察由这 $q$ 个输出区分 $F$ 与 $R$ 的难易程度。

> _Rmk._ 这个问题的密码学背景是：能否利用我们已经有的（伪）随机置换，构造出一个足够好的伪随机函数？\
> 首先比较 $P_1$ 与 $R$。前者的输出两两不同，后者的输出相互独立且均匀分布于 $H$，则后者的输出两两不同的概率为
> $$
> \frac{N^{\underline{q}}}{N^q} = \prod_{j = 0}^{q - 1} \left( 1 - \frac{j}{N} \right) \leq \exp\left( -\frac{q(q - 1)}{2N} \right)
> $$
> 给定 $R$ 在这 $q$ 个输入上的输出两两不同，其条件分布恰与 $P_1$ 的输出分布相同。故两种输出分布的全变差距离恰为 $1 - \dfrac{N^{\underline{q}}}{N^q}$。\
> 总之，利用生日悖论，当 $q$ 达到 $\sqrt{N}$ 的量级时，仅检查有无碰撞便有常数级的区分优势。下面考虑两个独立均匀选取的置换异或所得的随机函数 $F$。

对 $F$ 而言，两个不同输入的输出可能相同。但若能看到全部输出，则必有

$$
\bigoplus_{x \in H} F(x) = \left( \bigoplus_{y \in H} y \right) \oplus \left( \bigoplus_{y \in H} y \right) = 0
$$

而 $\displaystyle\bigoplus_{x \in H} R(x)$ 在 $H$ 上均匀分布，取 $0$ 的概率仅为 $\dfrac{1}{N}$。

现在只观察部分输出。令

$$
V_j = (P_j(x_1), \cdots, P_j(x_q)) \in H^q, \quad j \in \{1, 2\}
$$

记 $\mu$ 为在 $H$ 中有序无放回抽取 $q$ 个元素所得的分布，则 $V_1, V_2$ 独立同分布于 $\mu$。对 $v = (v_1, \cdots, v_q) \in H^q$，

$$
\mu(v) = \frac{[v_1, \cdots, v_q \text{ 两两不同}]}{N^{\underline{q}}}
$$

由于 $F$ 的输出向量为 $V_1 \oplus V_2$，其分布为 $\mu * \mu$。另一方面，$R$ 的输出向量在 $H^q$ 上均匀分布，记此分布为 $U$。由 **定义 17.5.1** 可知

$$
\mathcal{F}(\mu * \mu)(a) = (\mathcal{F} \mu(a))^2, \quad \mathcal{F} U(a) = [a = 0], \quad a \in H^q
$$

故由 **引理 17.5.2** 即得

$$
\Delta_{\text{TV}}(\mu * \mu, U) \leq \frac{1}{2} \sqrt{\sum_{a \neq 0} |\mathcal{F} \mu(a)|^4}
$$

下面以 $q = 2$ 为例考察这个四次方和的上界。枚举 $a = (u, v) \in H^2$，则

$$
\begin{aligned}
\mathcal{F} \mu(u, v) &= \sum_{\alpha, \beta \in H} \mu(\alpha, \beta) \overline{\chi_{(u, v)}(\alpha, \beta)} \\
&= \sum_{\alpha, \beta \in H} \frac{[\alpha \neq \beta]}{N(N - 1)} \cdot \overline{\chi_u(\alpha)} \cdot \overline{\chi_v(\beta)} \\
&= \frac{1}{N(N - 1)} \sum_{\alpha \in H} \overline{\chi_u(\alpha)} \sum_{\beta \neq \alpha} \overline{\chi_v(\beta)} \\
&= \frac{1}{N(N - 1)} \sum_{\alpha \in H} \overline{\chi_u(\alpha)} (N [v = 0] - \overline{\chi_v(\alpha)}) \\
&= \frac{N [u = 0][v = 0] - [u + v = 0]}{N - 1} \\
&= \frac{N [u = v = 0] - [u = v]}{N - 1} \\
&= \begin{cases}
1, &\quad u = v = 0 \\
-\dfrac{1}{N - 1}, &\quad u = v \neq 0 \\
0, &\quad u \neq v
\end{cases}
\end{aligned}
$$

故有

$$
\Delta_{\text{TV}}(\mu * \mu, U) \leq \frac{1}{2} \sqrt{(N - 1) \cdot \left( -\dfrac{1}{N - 1} \right)^4} = \frac{1}{2(N - 1)^{\frac{3}{2}}}
$$

> _Rmk._ 对一般 $q$ 的情形而言，Dinur 在 _Tight Indistinguishability Bounds for the XOR of Independent Random Permutations by Fourier Analysis_ 的 Theorem 1 中对全变差距离给出了如下上界。\
> 当 $N \geq 10^3$ 且 $q < \dfrac{N}{2}$ 时，有
> $$
> \Delta_{\text{TV}}(\mu * \mu, U) \leq \frac{q}{2(N - 1)^{\frac{3}{2}}}
> $$
> 这意味着即使观察接近一半的输入（如 $q = \dfrac{N}{2} - 1$），这个上界仍随 $N$ 趋于无穷而趋于 $0$。

#### 例子 17.6.4 (二次剩余与 Legendre 符号)

设 $p$ 为奇质数。任给 $x \in \mathbb{F}_p^{\times}$，若存在 $y \in \mathbb{F}_p^{\times}$ 使得 $x = y^2$，则称 $x$ 为模 $p$ 的 **二次剩余 (quadratic residue)**，否则称为 **二次非剩余**。定义 **Legendre 符号** 为

$$
\left( \frac{x}{p} \right) =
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

依次按 $\bmod p = 0, 1, \cdots, p - 1$ 的顺序写下各自然数的 Legendre 符号，得到一个周期为 $p$ 的序列。例如 $p = 7$ 时，非零平方为 $1, 2, 4$，故一个周期为

$$
0, 1, 1, -1, 1, -1, -1
$$

> 给定一个长为 $n$ 的 $\pm 1$ 串，当 $p$ 足够大时，它能否作为上述序列的一个子串？
