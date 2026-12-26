### 16.1 基本概念与状态分类

#### 定义 16.1.1 (Markov 链)

设 $(X_t)_{t \in \mathbb{N}}$ 为一列取值于同一个至多可数集 $\Omega$ 的随机变量，称 $\Omega$ 为状态空间。若对每个 $t \in \mathbb{N}_+$，

$$
(X_0, \cdots, X_{t - 1}) \to X_t \to X_{t + 1}
$$

满足 **定义 11.5.1** 中的联合分布分解（这里允许支撑集至多可数），则称 $(X_t)_{t \in \mathbb{N}}$ 为 **Markov 链 (Markov chain)**。等价地，对每个 $t \in \mathbb{N}$ 以及具有正概率的历史 $(x_0, \cdots, x_t)$，有

$$
\mathbb{P}(X_{t + 1} = y \mid X_0 = x_0, \cdots, X_t = x_t) = \mathbb{P}(X_{t + 1} = y \mid X_t = x_t), \quad \forall y \in \Omega
$$

即给定当前状态后，下一步的分布不再依赖于更早的状态。

#### 定义 16.1.2 (时齐, 转移矩阵)

称一个 Markov 链 **时齐 (time-homogeneous)**，若存在同一个随机核 $P$，使得任给 $t \in \mathbb{N}$，在条件概率有定义时有

$$
\mathbb{P}(X_{t + 1} = y \mid X_t = x) = P(y \mid x)
$$

以下默认考虑有限状态的时齐 Markov 链，记 $\Omega = \{v_1, \cdots, v_k\}$。将 $P$ 写成矩阵

$$
P = (P(v_j \mid v_i))_{1 \leq i, j \leq k} \in \mathbb{R}^{k \times k}
$$

称为 **转移矩阵 (transition matrix)**。它是随机矩阵 (stochastic matrix)，即各元素非负，每行元素之和为 $1$。

记初始分布为 $\mu = P_{X_0}$，相应的概率与期望分别记为 $\mathbb{P}_{\mu}, \mathbb{E}_{\mu}$。改变 $\mu$ 时仍使用同一转移核 $P$。记 $\delta_z(y) = [y = z]$；若 $\mu = \delta_z$，则简记为 $\mathbb{P}_z, \mathbb{E}_z$。

将概率分布视为行向量，则 $P_{X_{t + 1}} = P_{X_t} P$。约定 $P^0 = I$，逐步递推即得 $P_{X_t} = \mu P^t$。记 $P^t(y \mid x)$ 为 $P^t$ 的第 $x$ 行第 $y$ 列的元素，则

$$
P^t(y \mid x) = \mathbb{P}_x(X_t = y)
$$

同理，若 $\mathbb{P}_{\mu}(X_s = x) > 0$，则给定 $X_s = x$ 后，各步仍按 $P$ 转移，故对任意 $s, t \in \mathbb{N}$ 有

$$
P^t(y \mid x) = \mathbb{P}_{\mu}(X_{s + t} = y \mid X_s = x)
$$

由 Markov 性质，任意有限轨迹的联合分布为

$$
\mathbb{P}_{\mu}(X_0 = x_0, \cdots, X_n = x_n) = \mu(x_0) \prod_{i = 0}^{n - 1} P(x_{i + 1} \mid x_i)
$$

#### 定义 16.1.3 (可达关系, 不可约, 常返, 吸收)

在 $\Omega$ 上定义可达关系 $R$：

$$
xRy \Leftrightarrow \exists t \in \mathbb{N}, \text{s.t.} \ P^t(y \mid x) > 0
$$

即从 $x$ 出发，经过有限步（允许零步），有正概率到达 $y$。由 $P^0 = I$ 可知 $R$ 自反；由多步转移可知 $R$ 传递。故 $R$ 为预序关系。定义互达关系

$$
x \sim y \Leftrightarrow xRy \land yRx
$$

则 $\sim$ 为等价关系，且 $R$ 在 $\Omega / {\sim}$ 上诱导偏序

$$
[x] \preceq [y] \Leftrightarrow xRy
$$

其中 $[x]$ 为 $x$ 的等价类。

若 $R = \Omega^2$，则称该 Markov 链为 **不可约 (irreducible)** 的。

若

$$
\forall x, y \in \Omega, xRy \Rightarrow yRx
$$

则称该 Markov 链为 **常返 (recurrent)** 的。

若 $P(y \mid y) = 1$，则称 $y \in \Omega$ 为 **吸收点 (absorbing state)**。若从任意状态均可到达某个吸收点，即

$$
\forall x \in \Omega, \exists y \in \Omega, \text{s.t.} \ xRy \land P(y \mid y) = 1
$$

则称该 Markov 链为 **吸收链 (absorbing Markov chain)**。

#### 例子 16.1.4 (Pólya 罐模型)

罐中有 $C$ 种颜色的球，初始时每种颜色各有一个。每轮均匀抽一个球，看清颜色后将它放回，再加入一个同色球。记 $\mathbf{X}_t$ 为 $t$ 轮后各色球的个数，则 $\mathbf{X}_0 = (1, \cdots, 1)$。给定当前计数 $\mathbf{x}$，抽到颜色 $i$ 就只将第 $i$ 个分量加一，故转移核为

$$
P(\mathbf{x} + \mathbf{e}_i \mid \mathbf{x}) = \frac{x_i}{\sum_{j = 1}^C x_j}, \quad 1 \leq i \leq C
$$

其中 $\mathbf{e}_i$ 为第 $i$ 个标准基向量。求 $t$ 轮后计数向量的分布。设颜色 $i$ 共被抽到 $m_i$ 次，其中 $m_i \geq 0$ 且 $\displaystyle\sum_{i = 1}^C m_i = t$。

固定一个这样的抽取次序，则每一步的分母依次为 $C, C + 1, \cdots, C + t - 1$。每逢抽到颜色 $i$，该色球在抽取前的个数依次为 $1, 2, \cdots, m_i$。故这一次序的概率为

$$
\frac{\prod_{i = 1}^C m_i!}{C(C + 1) \cdots (C + t - 1)}
$$

共有 $\dfrac{t!}{\prod_{i = 1}^C m_i!}$ 个次序给出同一计数向量，相乘即得

$$
\mathbb{P}(\mathbf{X}_t = (1 + m_1, \cdots, 1 + m_C)) = \frac{t!}{C(C + 1) \cdots (C + t - 1)} = \binom{C + t - 1}{C - 1}^{-1}
$$

这个概率与各 $m_i$ 的取值无关。因此固定 $t$ 后，$\mathbf{X}_t$ 在所有分量为正整数、分量之和为 $C + t$ 的向量上均匀分布。特别地，若初始各有一个红球和蓝球，则 $t$ 轮后红球个数在 $\{1, \cdots, t + 1\}$ 上均匀分布。

### 16.2 命中时间与返回时间

#### 定义 16.2.1 (命中时间, 返回时间)

任给 $x \in \Omega$，沿每条样本路径定义

$$
\tau_x = \inf \{t \in \mathbb{N} \mid X_t = x\}, \quad \tau_x^+ = \inf \{t \in \mathbb{N}_+ \mid X_t = x\}
$$

此处约定 $\inf \varnothing = +\infty$。

称 $\tau_x$ 为 $x$ 的 **命中时间 (hitting time)**，$X_0 = x$ 时称 $\tau_x^+$ 为 **返回时间 (return time)**。

#### 引理 16.2.2 (命中时间与返回时间的期望)

> 设状态空间 $\Omega$ 有限且 Markov 链不可约。任给初始分布 $\mu$ 和状态 $x \in \Omega$，有 $\mathbb{E}_{\mu}[\tau_x], \mathbb{E}_{\mu}[\tau_x^+] < +\infty$。

_Proof._ 固定目标状态 $x$。任给初始状态 $z$，先取一条正概率的一步转移 $z \to w$，再由不可约性取一条从 $w$ 到 $x$ 的有限正概率路径（允许零步），即得 $t_z \in \mathbb{N}_+$ 且 $P^{t_z}(x \mid z) > 0$。

由 $\Omega$ 有限，令

$$
T = \max_{z \in \Omega} t_z, \quad \epsilon = \min_{z \in \Omega} P^{t_z}(x \mid z) > 0
$$

从任意状态 $z$ 出发，接下来的 $T$ 步内命中 $x$ 的概率至少为 $\epsilon$，因为第 $t_z$ 步在 $x$ 就已命中。对任意 $m \in \mathbb{N}$，事件 $\{\tau_x^+ > mT\}$ 由截至 $mT$ 时的历史确定。按 $X_{mT}$ 分解，并由 Markov 性质可知

$$
\begin{aligned}
\mathbb{P}_{\mu}(\tau_x^+ > (m + 1)T) &= \sum_{z \in \Omega} \mathbb{P}_{\mu}(\tau_x^+ > mT, X_{mT} = z) \mathbb{P}_z(\tau_x^+ > T) \\
&\leq (1 - \epsilon) \mathbb{P}_{\mu}(\tau_x^+ > mT)
\end{aligned}
$$

由 $\mathbb{P}_{\mu}(\tau_x^+ > 0) = 1$ 递推，得 $\mathbb{P}_{\mu}(\tau_x^+ > mT) \leq (1 - \epsilon)^m$，从而

$$
\mathbb{E}_{\mu}[\tau_x^+] = \sum_{t = 0}^{+\infty} \mathbb{P}_{\mu}(\tau_x^+ > t) \leq T \sum_{m = 0}^{+\infty} (1 - \epsilon)^m = \frac{T}{\epsilon} < +\infty
$$

又因 $\tau_x \leq \tau_x^+$，故 $\mathbb{E}_{\mu}[\tau_x] < +\infty$。

#### 例子 16.2.3 (两端吸收的一维随机游走)

考虑在 $0, 1, \cdots, n$ 上的随机游走。位于内部时等概率向左或向右走一步，到达任一端点后就停在那里，即

$$
\begin{cases}
P(x - 1 \mid x) = P(x + 1 \mid x) = \frac{1}{2}, &\quad 0 < x < n \\
P(0 \mid 0) = P(n \mid n) = 1
\end{cases}
$$

记 $\tau = \min\{t \in \mathbb{N} \mid X_t \in \{0, n\}\}$。从任一内部状态 $k$ 出发，前 $k$ 步全向左就能到达 $0$，故接下来 $n$ 步内被吸收的概率至少为 $2^{-n}$。由 Markov 性质逐段估计，有 $\mathbb{P}_k(\tau > mn) \leq (1 - 2^{-n})^m$，故 $\mathbb{E}_k[\tau] < +\infty$，游走几乎必然到达某个端点。

先求从 $k$ 出发在 $n$ 被吸收的概率 $h_k = \mathbb{P}_k(X_{\tau} = n)$。按第一步向左或向右分解，有

$$
h_0 = 0, \quad h_n = 1, \quad h_k = \frac{h_{k - 1} + h_{k + 1}}{2} \quad (0 < k < n)
$$

于是 $h_{k + 1} - h_k = h_k - h_{k - 1}$。这 $n$ 个相邻差相等，其和为 $h_n - h_0 = 1$，故

$$
\mathbb{P}_k(X_{\tau} = n) = \frac{k}{n}, \quad \mathbb{P}_k(X_{\tau} = 0) = 1 - \frac{k}{n}
$$

再求到达任一端点所需的期望步数 $u_k = \mathbb{E}_k[\tau]$。按第一步分解时，要把已经走过的这一步计入时间，故

$$
u_0 = u_n = 0, \quad u_k = 1 + \frac{u_{k - 1} + u_{k + 1}}{2} \quad (0 < k < n)
$$

令 $d_k = u_k - u_{k - 1}$，则 $d_{k + 1} = d_k - 2$。将 $d_j = d_1 - 2(j - 1)$ 从 $j = 1$ 加到 $k$，得 $u_k = k d_1 - k(k - 1)$。代入 $u_n = 0$ 得 $d_1 = n - 1$，于是

$$
\mathbb{E}_k[\tau] = k(n - k)
$$

#### 例子 16.2.4 (半直线上的一维随机游走)

现在取 $\Omega = \mathbb{N}$，从 $k > 0$ 出发，在正整数处仍等概率向左或向右走一步，$0$ 为吸收点。记 $\tau_0 = \inf\{t \in \mathbb{N} \mid X_t = 0\}$。求走了 $r$ 步仍未到达 $0$ 的概率。

考虑 $\mathbb{Z}$ 上从 $k$ 出发的自由对称随机游走 $(S_t)_{t \in \mathbb{N}}$。让 $X_t$ 沿同一条路径走，首次到达 $0$ 时停下，此后 $S_t$ 继续走。于是 $\tau_0$ 也是 $S_t$ 首次到达 $0$ 的时刻。

固定 $i > 0$。对一条前 $r$ 步到过 $0$、终点为 $i$ 的路径，将它 **首次到达 $0$ 以后的每一步反向**，就得到一条终点为 $-i$ 的路径。反过来，从 $k$ 到 $-i$ 必定经过 $0$，同样反射一次便恢复原路径。每条长为 $r$ 的路径概率均为 $2^{-r}$，故

$$
\mathbb{P}_k(\tau_0 \leq r, S_r = i) = \mathbb{P}_k(S_r = -i)
$$

将终点分为 $S_r \leq 0$ 和 $S_r > 0$ 两类。前一类必已到过 $0$，后一类中到过 $0$ 的路径由上式计数，故

$$
\begin{aligned}
\mathbb{P}_k(\tau_0 \leq r) &= \mathbb{P}_k(S_r \leq 0) + \mathbb{P}_k(S_r < 0) \\
&= \mathbb{P}_k(S_r \leq 0) + \mathbb{P}_k(S_r > 2k)
\end{aligned}
$$

第二个等号用到 $S_r$ 的分布关于起点 $k$ 对称。取补事件，得 $\mathbb{P}_k(\tau_0 > r) = \mathbb{P}_k(0 < S_r \leq 2k)$。设前 $r$ 步中有 $j$ 步向右，则 $S_r = k + 2j - r$ 的概率为 $2^{-r} \binom{r}{j}$，故

$$
\begin{aligned}
\mathbb{P}_k(\tau_0 > r) &\leq 2k \cdot 2^{-r} \binom{r}{\left\lfloor \frac{r}{2} \right\rfloor} &\quad (\text{二项分布中心概率最大}) \\
&\leq \frac{2k}{\sqrt{r}} &\quad (\text{由 Stirling 公式可知}; \text{当 } r \text{ 充分大})
\end{aligned}
$$

固定 $k > 0$，令 $r \to +\infty$，即得 $\mathbb{P}_k(\tau_0 < +\infty) = 1$。

> _Rmk._ 从 $k > 0$ 出发，命中 $0$ 的期望时间却是无穷的。任取 $n > k$，走到 $0$ 或 $n$ 就停，所需时间至多为 $\tau_0$。由 **例子 16.2.3** 有 $\mathbb{E}_k[\tau_0] \geq k(n - k)$，令 $n \to +\infty$ 即得。

#### 例子 16.2.5 (卡片收集问题)

设每次独立地从 $[n] = \{1, \cdots, n\}$ 中均匀抽取一种卡片，第 $t$ 次抽到的种类为 $X_t$。记 $S_t = \{X_1, \cdots, X_t\}$，约定 $S_0 = \varnothing$，则 $(S_t)_{t \in \mathbb{N}}$ 为 Markov 链：从状态 $S$ 出发，以 $\dfrac{|S|}{n}$ 的概率留在 $S$，对每个 $j \not\in S$，以 $\dfrac{1}{n}$ 的概率转移到 $S \cup \{j\}$。

记 $\tau_i = \min\{t \in \mathbb{N} \mid |S_t| \geq i\}$，则 $\tau_0 = 0$，$\tau_n$ 为集齐全部卡片的时间。已经收集了 $i$ 种时，每次抽到新种类的概率为 $\dfrac{n - i}{n}$。因此 $\tau_{i + 1} - \tau_i$ 服从取值于 $\mathbb{N}_+$ 的几何分布，期望为 $\dfrac{n}{n - i}$，故

$$
\mathbb{E}[\tau_n] = \sum_{i = 0}^{n - 1} \mathbb{E}[\tau_{i + 1} - \tau_i] = \sum_{i = 0}^{n - 1} \frac{n}{n - i} = n H_n, \quad H_n = \sum_{j = 1}^n \frac{1}{j}
$$

若前 $r$ 次还没有集齐，则至少有一种卡片从未出现。固定一种卡片，前 $r$ 次都没抽到它的概率为 $\left( 1 - \dfrac{1}{n} \right)^r$，故由 Union Bound 即得

$$
\mathbb{P}(\tau_n > r) \leq n \left( 1 - \frac{1}{n} \right)^r \leq n e^{-\frac{r}{n}}
$$

特别地，对任意 $c \geq 0$，取 $r = \lceil n \ln n + cn \rceil$，即得 $\mathbb{P}(\tau_n > r) \leq e^{-c}$。

### 16.3 稳态分布与可逆性

#### 定义 16.3.1 (稳态分布)

称 $\Omega$ 上的概率分布 $\pi$ 为 **稳态分布 (stationary distribution)**，若

$$
\pi P = \pi
$$

若 $X_0 \sim \pi$ 且 $\pi P = \pi$，则任意 $t \in \mathbb{N}$ 均有 $X_t \sim \pi$，因为 $\pi P^t = \pi$。

#### 定理 16.3.2 (稳态分布的存在性)

> 当状态空间 $\Omega$ 有限时，稳态分布存在。

_Proof._ 在 **定义 16.1.3** 的有限商偏序 $\Omega / {\sim}$ 中取任一极大元，记其对应的等价类为 $C$。由极大性可知，从 $C$ 出发不能到达 $C$ 之外，故限制在 $C$ 上的转移核仍为随机核，且对应的链不可约。在 $C$ 上构造稳态分布后，零延拓至 $\Omega$ 即可。

以下设链不可约。固定 $z \in \Omega$，记 $\tau = \tau_z^+$。由 **引理 16.2.2** 可知从 $z$ 出发时 $\tau$ 几乎必然有限，且 $\mathbb{E}_z[\tau] < +\infty$。记一次返回周期内访问 $y$ 的期望次数为

$$
\tilde{\pi}(y) = \mathbb{E}_z \left[ \sum_{i = 1}^{\tau} \mathbf{1}_{\{X_i = y\}} \right]
$$

由于事件 $\{i - 1 < \tau\}$ 由截至 $i - 1$ 时的历史确定，按 $X_{i - 1}$ 分解，再由 Markov 性质可知

$$
\begin{aligned}
\tilde{\pi}(y) &= \sum_{i = 1}^{+\infty} \mathbb{P}_z(X_i = y, i - 1 < \tau) \\
&= \sum_{x \in \Omega} P(y \mid x) \sum_{i = 1}^{+\infty} \mathbb{P}_z(X_{i - 1} = x, i - 1 < \tau) \\
&= \sum_{x \in \Omega} P(y \mid x) \mathbb{E}_z \left[ \sum_{j = 0}^{\tau - 1} \mathbf{1}_{\{X_j = x\}} \right]
\end{aligned}
$$

由于 $X_0 = X_{\tau} = z$ 几乎必然成立（因为 $\mathbb{E}_z[\tau^+_z] < +\infty$ 意味着几乎必然会返回 $z$），对同一返回样本而言 $[0, \tau)$ 内访问 $x$ 的次数等于 $(0, \tau]$ 内访问 $x$ 的次数。

故上式中的期望为 $\tilde{\pi}(x)$，即 $\tilde{\pi} = \tilde{\pi} P$。又因每一步恰访问一个状态，故

$$
\sum_{y \in \Omega} \tilde{\pi}(y) = \mathbb{E}_z \left[ \sum_{i = 1}^{\tau} \sum_{y \in \Omega} \mathbf{1}_{\{X_i = y\}} \right] = \mathbb{E}_z[\tau] \in [1, +\infty)
$$

所以令 $\pi(y) = \dfrac{\tilde{\pi}(y)}{\mathbb{E}_z[\tau]}$，即得稳态分布。

#### 定理 16.3.3 (稳态分布的唯一性)

> 有限不可约 Markov 链的稳态分布唯一，且在每个状态上严格为正。

_Proof._ 稳态分布 $\pi$ 已由 **定理 16.3.2** 给出。将行向量 $\pi$ 转置，稳态方程即 $(P - I)^T \pi^T = \mathbf{0}$。虑及归一化，只需证明 $\dim \ker((P - I)^T) = 1$。由行秩等于列秩，等价地证明 $\ker(P - I)$ 只含常值函数。

称函数 $f: \Omega \to \mathbb{R}$ 为 **调和函数 (harmonic function)**，若将 $f$ 视为列向量，有 $Pf = f$，即

$$
f(x) = \sum_{y \in \Omega} P(y \mid x) f(y)
$$

取 $f$ 的一个最大值点 $x$，记 $M = f(x)$。任给 $y \in \Omega$，由不可约性可取 $t \in \mathbb{N}$ 使 $P^t(y \mid x) > 0$。由 $f = P^t f$ 有

$$
M = f(x) = \sum_{w \in \Omega} P^t(w \mid x) f(w)
$$

右侧是各 $f(w) \leq M$ 的加权平均，而 $f(y)$ 的权重严格为正，故 $f(y) = M$。因此调和函数必为常值函数；反之，常值函数显然调和。故 $\dim \ker(P - I) = 1$，即得唯一性。

取 $x$ 使 $\pi(x) > 0$。任给 $y$，由不可约性取 $t \in \mathbb{N}$ 使 $P^t(y \mid x) > 0$，则

$$
\pi(y) = (\pi P^t)(y) \geq \pi(x) P^t(y \mid x) > 0
$$

> _Rmk._ **定理 16.3.2** 的构造还给出 $\pi(z) = \dfrac{1}{\mathbb{E}_z[\tau_z^+]}$，因为首次返回周期 $(0, \tau_z^+]$ 内恰好访问 $z$ 一次。

#### 定义 16.3.4 (时间反演 Markov 链)

设 $\pi$ 为 $P$ 的严格为正的稳态分布，且正向链从 $\pi$ 出发。从 $X_{t + 1} = x$ 往回看，由 Bayes 公式有

$$
\widehat{P}(y \mid x) \triangleq \mathbb{P}_{\pi}(X_t = y \mid X_{t + 1} = x) = \frac{\pi(y) P(x \mid y)}{\pi(x)}
$$

由于各时刻的边缘分布均为 $\pi$，右侧与 $t$ 无关。$\widehat{P}$ 各元素非负，且

$$
\begin{aligned}
\sum_{y \in \Omega} \widehat{P}(y \mid x) &= \frac{(\pi P)(x)}{\pi(x)} = 1 \\
(\pi \widehat{P})(y) &= \sum_{x \in \Omega} \pi(x) \widehat{P}(y \mid x) = \pi(y) \sum_{x \in \Omega} P(x \mid y) = \pi(y)
\end{aligned}
$$

故 $\widehat{P}$ 是随机核，且 $\pi$ 也是它的稳态分布。称由 $(\pi, \widehat{P})$ 生成的链为关于 $\pi$ 的 **时间反演 Markov 链**。

#### 命题 16.3.5 (时间反演的轨迹分布)

> 设 $\pi$ 为 $P$ 的严格为正的稳态分布，$\widehat{P}$ 为关于 $\pi$ 的反向核。任给 $n \in \mathbb{N}$，设 $(X_0, \cdots, X_n)$ 由 $(\pi, P)$ 生成，$(\widehat{X}_0, \cdots, \widehat{X}_n)$ 由 $(\pi, \widehat{P})$ 生成，则
> $$
> (X_0, \cdots, X_n) \equiv_{\text{d}} (\widehat{X}_n, \cdots, \widehat{X}_0)
> $$

_Proof._ 由 **定义 16.1.2** 中的轨迹联合分布公式，两侧在 $(x_0, \cdots, x_n)$ 上的概率分别对应下式的右、左两端。代入反向核后，中间的 $\pi(x_i)$ 逐项消去：

$$
\pi(x_n) \prod_{i = 0}^{n - 1} \widehat{P}(x_i \mid x_{i + 1}) = \pi(x_0) \prod_{i = 0}^{n - 1} P(x_{i + 1} \mid x_i)
$$

明所欲证。

#### 定义 16.3.6 (细致平衡)

对于概率分布 $\pi$ 与转移核 $P$，若

$$
\forall x, y \in \Omega, \pi(x) P(y \mid x) = \pi(y) P(x \mid y)
$$

则称二者满足 **细致平衡 (detailed balance)** 条件。细致平衡蕴含稳态，因为

$$
(\pi P)(y) = \sum_{x \in \Omega} \pi(x) P(y \mid x) = \sum_{x \in \Omega} \pi(y) P(x \mid y) = \pi(y)
$$

当 $\pi$ 严格为正时，由 **定义 16.3.4**，细致平衡当且仅当 $P = \widehat{P}$。此时称该链关于 $\pi$ **可逆 (reversible)**。

> _Intuition._ 从轨迹看，可逆性意味着从 $\pi$ 出发时，一段轨迹与把它倒过来具有相同的分布，仅看轨迹无法区分时间的方向。

> _Intuition._ 也可以把 $F(x, y) = \pi(x) P(y \mid x)$ 理解为每一步从 $x$ 付给 $y$ 的钱。稳态只要求每个状态的总收入等于总支出；细致平衡则要求任意两个状态间的“双向流量”相等，这是比稳态性更强的条件。

#### 例子 16.3.7 (生灭链)

在状态空间 $\{0, 1, \cdots, n\}$ 上，若每步只可能向左、向右走一步或留在原处，则称其为 **生灭链 (birth-and-death chain)**。记

$$
P(k + 1 \mid k) = p_k \quad (k < n), \quad P(k - 1 \mid k) = q_k \quad (k > 0), \quad P(k \mid k) = r_k = 1 - p_k - q_k
$$

约定 $q_0 = p_n = 0$。设 $p_i, q_{i + 1} > 0$ 对每个 $0 \leq i < n$ 均成立，则该链不可约。

将状态分成 $\{0, \cdots, i\}$ 和 $\{i + 1, \cdots, n\}$。稳态下左侧的总概率不变，而跨过这条分界的转移只有 $i \leftrightarrow i + 1$，故

$$
\pi(i) p_i = \pi(i + 1) q_{i + 1}
$$

反过来，只要每对相邻状态满足上式，整条链就满足细致平衡。令 $a_0 = 1$，由 $\dfrac{\pi(i + 1)}{\pi(i)} = \dfrac{p_i}{q_{i + 1}}$ 逐项相乘并归一化，得到唯一稳态分布

$$
a_k = \prod_{i = 0}^{k - 1} \frac{p_i}{q_{i + 1}}, \quad \pi(k) = \frac{a_k}{\sum_{i = 0}^n a_i}
$$

### 16.4 收敛性与惰性化

PageRank 可以用 Markov 链来建模。若用 power iteration 反复更新分布 $\mu P^t$，自然要问这些分布是否收敛到稳态分布。

#### 例子 16.4.1 (交替跳转)

设 $\Omega = \{0, 1\}$，令 $P(y \mid x) = [x \neq y]$。该链不可约，唯一稳态分布为 $\pi = \left( \dfrac{1}{2}, \dfrac{1}{2} \right)$。但从 $\delta_0$ 出发，有

$$
\delta_0 P^{2t} = \delta_0, \quad \delta_0 P^{2t + 1} = \delta_1
$$

故分布不收敛。问题在于链每隔两步才可能回到原状态。

#### 定义 16.4.2 (周期, 无周期)

对状态 $x \in \Omega$，记 $S_x = \{n \in \mathbb{N}_+ \mid P^n(x \mid x) > 0\}$，定义其周期为 $T(x) \triangleq \gcd S_x$，约定 $\gcd \varnothing = 0$。对于有限不可约链，$S_x$ 非空（见 **引理 16.2.2** 的证明）。

注意 $P^{m + n}(x \mid x) \geq P^m(x \mid x) P^n(x \mid x)$，故 $S_x$ 对加法封闭。

称 $x$ **无周期 (aperiodic)**，若 $T(x) = 1$。若每个状态都无周期，则称整个 Markov 链无周期。

#### 引理 16.4.3 (周期的性质)

> > (1) 若 $x \sim y$，则 $T(x) = T(y)$。\
> > (2) 若 $T(x) = d > 0$，则存在 $N_x \in \mathbb{N}_+$，使得任给 $n \geq N_x$，有 $n \in S_x \Leftrightarrow d \mid n$。

_Proof._ (1) $x = y$ 时显然。否则，由互达性，取从 $x$ 到 $y$、从 $y$ 到 $x$ 的正概率路径，长度分别为 $a, b \in \mathbb{N}_+$。于是 $a + b$ 同时属于 $S_x, S_y$。任给 $n \in S_y$，拼接路径可知 $a + n + b \in S_x$。故 $T(x)$ 整除 $(a + n + b) - (a + b) = n$，从而 $T(x) \mid T(y)$。交换 $x, y$ 即得 $T(y) \mid T(x)$。

(2) 用到如下数论事实：若非空集 $S \subset \mathbb{N}_+$ 对加法封闭，且 $\gcd S = d$，则 $S$ 包含所有充分大的 $d$ 的倍数。由于 $T(x) > 0$，$S_x$ 非空，又对加法封闭，故将此结论用于 $S_x$ 即得所需的充分性；必要性由 $d = \gcd S_x$ 即得。

> _Rmk._ 对不可约链，只需验证一个状态无周期。特别地，若某个状态有正概率自环，则整个链无周期。

#### 定理 16.4.4 (Markov 链的收敛性)

> 对于有限、不可约且无周期的 Markov 链，任给初始分布 $\mu$，当 $t \to +\infty$ 时，$\mu P^t$ 逐坐标收敛到唯一稳态分布 $\pi$。

_Proof._ 先证存在 $N \in \mathbb{N}_+$，使得 $P^N$ 的所有元素严格为正。由无周期性及 **引理 16.4.3**，对每个 $x$ 可取 $N_x$，使得任给 $t \geq N_x$ 均有 $P^t(x \mid x) > 0$。再由不可约性，对每对 $x, y$ 取 $\ell_{x, y} \in \mathbb{N}$ 使 $P^{\ell_{x, y}}(y \mid x) > 0$。当 $t \geq N_x + \ell_{x, y}$ 时，有

$$
P^t(y \mid x) \geq P^{t - \ell_{x, y}}(x \mid x) P^{\ell_{x, y}}(y \mid x) > 0
$$

故取 $N = \displaystyle\max_{x, y \in \Omega} (N_x + \ell_{x, y})$ 即可。

由 **定理 16.3.3** 可知 $\pi$ 严格为正，又由于 $P^N$ 全正，可取 $0 < \epsilon < 1$ 使得

$$
\epsilon \leq \min_{x, y \in \Omega} \frac{P^N(y \mid x)}{\pi(y)}
$$

任给初始分布 $\mu$，对每个 $y$ 均有 $(\mu P^N)(y) \geq \epsilon \pi(y)$，故可分出 $\epsilon \pi$，写成

$$
\mu P^N = \epsilon \pi + (1 - \epsilon) \mu', \quad \mu' = \frac{\mu P^N - \epsilon \pi}{1 - \epsilon}
$$

其中 $\mu'$ 仍为概率分布。由 $\pi P^N = \pi$，每次对剩余的分布重复上述分解，归纳可得

$$
\mu P^{kN} = (1 - (1 - \epsilon)^k) \pi + (1 - \epsilon)^k \mu^{(k)}
$$

其中 $\mu^{(k)}$ 为概率分布，$k = 0$ 时取 $\mu^{(0)} = \mu$。任给 $t = kN + r$，其中 $0 \leq r < N$，有

$$
\mu P^t = (1 - (1 - \epsilon)^k) \pi + (1 - \epsilon)^k \mu^{(k)} P^r
$$

当 $t \to +\infty$ 时，$(1 - \epsilon)^k \to 0$，而 $\mu^{(k)} P^r$ 的各坐标一致有界，故 $\mu P^t$ 逐坐标收敛到 $\pi$。

#### 定义 16.4.5 (惰性化)

若每步以 $\dfrac{1}{2}$ 的概率原地不动，以 $\dfrac{1}{2}$ 的概率按原转移矩阵 $P$ 走一步，就得到 **惰性随机游走 (lazy random walk)**，其转移矩阵为 $P_{\mathrm{L}} = \dfrac{I + P}{2}$。

#### 例子 16.4.6 (超立方体上的随机游走)

取 $\Omega = \{0, 1\}^n$。每步均匀选择一个坐标，将该位翻转。记 $d(x, y)$ 为 $x, y$ 的 Hamming 距离，则 $d(x, y) = 1$ 时 $P(y \mid x) = \dfrac{1}{n}$，其余转移概率为 $0$。依次翻转不同的坐标可以到达任意目标状态，故链不可约。每一步都改变 $1$ 的个数的奇偶性，而连续两次翻转同一位即可回到原点，故各状态的周期均为 $2$。

对上述游走按 **定义 16.4.5** 作惰性化。两条链的转移矩阵都对称，故均匀分布满足细致平衡。惰性游走还有正概率自环，故由 **定理 16.4.4** 可知，从任意初始分布出发都收敛到均匀分布。

只记录当前顶点中 $1$ 的个数，记为 $W_t$。若 $W_t = w$，则有 $n - w$ 个坐标可使其增加、$w$ 个坐标可使其减少。同时转移概率仅依赖于 $w$，故 $(W_t)_{t \in \mathbb{N}}$ 本身也是 Markov 链。对原游走，其转移核为

$$
P_W(w + 1 \mid w) = \frac{n - w}{n} \quad (w < n), \quad P_W(w - 1 \mid w) = \frac{w}{n} \quad (w > 0)
$$

对惰性游走，上述两项各减半，另有 $\dfrac{1}{2}$ 的概率留在 $w$。顶点服从均匀分布时，恰有 $\binom{n}{w}$ 个顶点含 $w$ 个 $1$，故两条计数链的稳态分布均为 $\pi_W(w) = 2^{-n} \binom{n}{w}$。

### 16.5 Markov 链 Monte Carlo

给定目标分布 $\pi$，可以构造一条以 $\pi$ 为稳态分布的 Markov 链，运行若干步后用当前状态作近似样本。这是 **Markov 链 Monte Carlo (MCMC)** 的一种用法。怎样构造转移核 $P$ 使得 $\pi P = \pi$？

#### 定义 16.5.1 (对称提议核)

设 $\Omega$ 有限。在当前状态 $x$，先按随机核 $\Psi(\cdot \mid x)$ 抽取一个候选状态，称 $\Psi$ 为 **提议核 (proposal kernel)**。若 $\Psi(y \mid x) = \Psi(x \mid y)$ 对任意 $x, y$ 成立，则称其为对称提议核。记 $u$ 为 $\Omega$ 上的均匀分布，由于 $u(x) = \dfrac{1}{|\Omega|}$，对称性等价于 $u(x) \Psi(y \mid x) = u(y) \Psi(x \mid y)$。因此 $\Psi$ 关于 $u$ 满足细致平衡，且 $u\Psi = u$。

#### 命题 16.5.2 (Metropolis 构造)

> 设 $\pi$ 为 $\Omega$ 上严格为正的概率分布，$\Psi$ 为对称提议核。从状态 $x$ 提议 $y$ 后，以概率 $A_{x, y} = \min \left( 1, \dfrac{\pi(y)}{\pi(x)} \right)$ 接受，否则留在 $x$。所得转移核 $P$ 关于 $\pi$ 满足细致平衡。

_Proof._ 对 $y \neq x$，有 $P(y \mid x) = \Psi(y \mid x) A_{x, y}$，对角元由 $P(x \mid x) = 1 - \displaystyle\sum_{y \neq x} P(y \mid x)$ 给出。将接受概率代入，得

$$
\pi(x) P(y \mid x) = \Psi(y \mid x) \min(\pi(x), \pi(y)) = \pi(y) P(x \mid y)
$$

故由 **定义 16.3.6** 知 $\pi P = \pi$。当 $\pi(x) = \dfrac{w(x)}{Z}$ 时，只需计算 $\dfrac{w(y)}{w(x)}$。

> _Rmk._ 若提议链不可约，则接受概率严格为正，所得链仍不可约。需要保证无周期时，可按 **定义 16.4.5** 作惰性化。此时可由 **定理 16.4.4** 保证从任意起点收敛到 $\pi$。

#### 例子 16.5.3 (基于稳态分布的采样)

取均匀提议核 $\Psi(y \mid x) = \dfrac{1}{|\Omega|}$。设 $\Omega$ 为有限状态空间，$E: \Omega \to \mathbb{R}$ 为能量函数，希望从分布

$$
\pi(x) = Z^{-1} \exp \left( -\frac{E(x)}{T} \right), \quad Z = \sum_{x \in \Omega} \exp \left( -\frac{E(x)}{T} \right)
$$

中采样，其中 $T > 0$ 为温度，$Z$ 为归一化常数。

以下讨论取 $T = 1$。直接计算 $Z$ 需要对整个状态空间求和，而比值 $\dfrac{\pi(y)}{\pi(x)} = \exp(E(x) - E(y))$ 不涉及 $Z$。

为了使 $P$ 与 $\pi$ 满足细致平衡，要求一步转移的支撑对称，即 $P(y \mid x) > 0$ 当且仅当 $P(x \mid y) > 0$，并在 $P(y \mid x) > 0$ 时使

$$
\frac{P(y \mid x)}{P(x \mid y)} = \frac{\pi(y)}{\pi(x)} = \exp(E(x) - E(y))
$$

令

$$
\begin{aligned}
P(y \mid x) &= \frac{1}{|\Omega|} \min(1, \exp(E(x) - E(y))), &\quad y \neq x \\
P(x \mid x) &= 1 - \sum_{y \neq x} P(y \mid x)
\end{aligned}
$$

这等价于每一步从 $\Omega$ 中均匀提议一个状态 $y$：若 $E(y) \leq E(x)$ 则接受，否则以概率 $\exp(E(x) - E(y))$ 接受。拒绝时留在 $x$。此时对 $y \neq x$ 有

$$
\pi(x) P(y \mid x) = \frac{1}{Z |\Omega|} \exp(-\max(E(x), E(y)))
$$

右侧关于 $x, y$ 对称，故满足细致平衡，构造与验证均无需求出 $Z$。各非对角元素严格为正，故链不可约；又因每个非对角元素至多为 $\dfrac{1}{|\Omega|}$，有 $P(x \mid x) \geq \dfrac{1}{|\Omega|} > 0$，故链无周期。

由 **定理 16.4.4** 可知，运行充分多步后，当前状态的分布可以充分接近 $\pi$。

> _Rmk._ 但需要注意的是这一构造尽管保证收敛，但由于没有利用状态空间的结构，所以不一定高效。

#### 例子 16.5.4 (图上二元配置的采样)

给定有限无向图 $G = (V, E)$，其中 $V \neq \varnothing$。一个配置 $x \in \{0, 1\}^V$ 给每个顶点赋一个比特。取 $E(x) = \displaystyle\sum_{\{u, v\} \in E} x(u) x(v)$，它计数两个端点都取 $1$ 的边。

现欲从 $\pi_{\beta}(x) \propto \exp(\beta E(x))$ 中采样，其中 $\beta \in \mathbb{R}$。

把配置看成 $|V|$ 维超立方体的顶点。每次均匀选一个顶点并翻转它的比特，得到对称提议核。若 $x, y$ 恰有一位不同，则

$$
P(y \mid x) = \frac{1}{|V|} \min(1, \exp(\beta(E(y) - E(x))))
$$

相差超过一位的转移概率为 $0$，拒绝时留在 $x$。计算能量差 $E(y) - E(x)$ 只需检查与所选顶点相接的边。

### 16.6 混合时间与耦合

从指定起点出发，要走多少步才足够接近 $\pi$？

#### 定义 16.6.1 (混合时间)

设链有限、不可约且无周期，稳态分布为 $\pi$。沿用 **定义 11.2.1**，记

$$
\begin{aligned}
d(t) &= \max_{x \in \Omega} \Delta_{\text{TV}}(\delta_x P^t, \pi) = \max_{\mu} \Delta_{\text{TV}}(\mu P^t, \pi) \\
\bar d(t) &= \max_{x, y \in \Omega} \Delta_{\text{TV}}(\delta_x P^t, \delta_y P^t) = \max_{\mu, \nu} \Delta_{\text{TV}}(\mu P^t, \nu P^t)
\end{aligned}
$$

两个等号都用到 $\mu P^t = \displaystyle\sum_x \mu(x)\delta_x P^t$ 以及三角不等式，故最坏的初始分布可取点分布。取 $\nu = \pi$，由 $\pi P^t = \pi$ 得 $d(t) \leq \bar d(t)$。在两个起点的分布之间插入 $\pi$，再次用三角不等式即得 $\bar d(t) \leq 2d(t)$。

对 $0 < \epsilon < 1$，定义精度 $\epsilon$ 下的 **混合时间 (mixing time)** 为

$$
t_{\text{mix}}(\epsilon) = \min\{t \in \mathbb{N} \mid d(t) \leq \epsilon\}
$$

由于 $\delta_x P^{t + 1} = (\delta_x P) P^t$，而 $\delta_x P$ 也是一个初始分布，故 $d(t + 1) \leq d(t)$。因此到了混合时间以后，从任何起点出发的误差都至多为 $\epsilon$。

#### 定义 & 命题 16.6.2 (耦合)

若随机变量 $(X, Y)$ 的联合分布以 $\mu, \nu$ 为两个边缘分布，即 $X \sim \mu$ 且 $Y \sim \nu$，则称 $(X, Y)$ 为 $\mu, \nu$ 的一个 **耦合 (coupling)**。

> 在有限或可数状态空间上，有
> $$
> \Delta_{\text{TV}}(\mu, \nu) = \min_{(X, Y) \text{ 为 } \mu, \nu \text{ 的耦合}} \mathbb{P}(X \neq Y)
> $$

_Proof._ 令 $m(z) = \min(\mu(z), \nu(z))$。在任一耦合中，$\mathbb{P}(X = Y = z) \leq m(z)$，故

$$
\mathbb{P}(X \neq Y) \geq 1 - \sum_z m(z) = \frac{1}{2} \sum_z |\mu(z) - \nu(z)|
$$

要取到等号，先在每个 $(z, z)$ 上放质量 $m(z)$。剩余的两个边缘 $\mu - m, \nu - m$ 总质量相同、支撑不交。若剩余质量为正，将它按这两个边缘归一化后的分布独立配对，就补出所需联合分布，且剩余质量全落在 $X \neq Y$ 处。

------

对两条转移核均为 $P$ 的链，可在 $\Omega^2$ 上构造 **Markov 耦合 (Markovian coupling)**。给定当前状态对 $(x, y)$，下一对状态的第一个边缘须为 $P(\cdot \mid x)$，第二个须为 $P(\cdot \mid y)$。也就是说，联合转移核 $K$ 满足

$$
\sum_{y'} K((x', y') \mid (x, y)) = P(x' \mid x), \quad \sum_{x'} K((x', y') \mid (x, y)) = P(y' \mid y)
$$

以下都让两条链相遇后同步更新。记 $T = \inf\{t \in \mathbb{N} \mid X_t = Y_t\}$，则 $\{X_t \neq Y_t\} = \{T > t\}$。特别地，若 $X_0 \sim \mu$，$Y_0 \sim \pi$，则 $Y_t \sim \pi$，从而

$$
\Delta_{\text{TV}}(\mu P^t, \pi) \leq \mathbb{P}(T > t)
$$

因此，只要估计两条链到时刻 $t$ 还没有相遇的概率，就能给出采样误差的上界。

#### 例子 16.6.3 (整数线上的耦合)

在 $\mathbb{Z}$ 上考虑惰性随机游走，每步以 $\dfrac{1}{2}$ 的概率留在原处，以各 $\dfrac{1}{4}$ 的概率向左、向右走一步。取 $X_0 = a, Y_0 = b$，比较两个起点在 $t$ 步后的分布。

当 $X_t \neq Y_t$ 时，均匀选择其中一条链，再等概率让它向左或向右走一步，另一条留在原处。于是两条链各自都有正确的转移概率。当 $X_t = Y_t$ 时，两条链共用同一个惰性游走增量。

记 $Z_t = X_t - Y_t$。相遇前每步恰有一条链移动，故 $Z_t$ 每步以各 $\dfrac{1}{2}$ 的概率增减 $1$，相遇后则停在 $0$。因此 $T$ 恰是 $|Z_t|$ 从 $|a - b|$ 出发首次命中 $0$ 的时间。由 **例子 16.2.4** 可知，当 $t$ 充分大时有

$$
\Delta_{\text{TV}}(\delta_a P^t, \delta_b P^t) \leq \mathbb{P}(T > t) \leq \frac{2 |a - b|}{\sqrt{t}}
$$

因此固定 $a, b$ 后，两种起点的分布逐渐靠近。若固定 $t$ 而取 $|a - b| > 2t$，两种分布的支撑集不交，距离仍为 $1$。

事实上这条整数线游走没有稳态概率分布。若存在 $\pi$，则稳态方程给出 $\pi(j + 1) - \pi(j) = \pi(j) - \pi(j - 1)$ 对每个 $j \in \mathbb{Z}$ 成立。非负的双向等差数列只能为常数，与 $\displaystyle\sum_{j \in \mathbb{Z}} \pi(j) = 1$ 矛盾。

#### 例子 16.6.4 (有限环上的混合时间)

设 $n \geq 3$，将上面的惰性游走放在有限环 $\mathbb{Z}_n$ 上，此时加减一步均按模 $n$ 计算。转移核对称、环连通且有自环，故其唯一稳态分布 $\pi$ 为均匀分布，并且链无周期。

取 $X_0 = a$，$Y_0 \sim \pi$，沿用 **例子 16.6.3** 的耦合。给定 $Z_0 = (X_0 - Y_0) \bmod n = k \in \{0, \cdots, n - 1\}$，从整数 $k$ 开始累计位置差的每一步增量。相遇前它每步等概率走 $\pm 1$。走到 $0$ 或 $n$ 都表示模 $n$ 的差为 $0$，故 $T$ 就是线段 $\{0, \cdots, n\}$ 上首次到达任一端点的时间。

由 **例子 16.2.3** 可知 $\mathbb{E}[T \mid Z_0 = k] = k(n - k) \leq \dfrac{n^2}{4}$。对 $k$ 取平均，再用 Markov 不等式，得对任意 $a \in \mathbb{Z}_n$ 和 $t \geq 1$ 成立

$$
\Delta_{\text{TV}}(\delta_a P^t, \pi) \leq \mathbb{P}(T > t) \leq \frac{\mathbb{E}[T]}{t} \leq \frac{n^2}{4t}
$$

故 $d(t) \leq \dfrac{n^2}{4t}$，从而 $t_{\text{mix}}(\epsilon) \leq \left\lceil \dfrac{n^2}{4 \epsilon} \right\rceil$。

#### 例子 16.6.5 (超立方体上的耦合与卡片收集)

考虑 **例子 16.4.6** 中 $\{0, 1\}^n$ 上的惰性随机游走。均匀选一个坐标 $I$，将该位写成一个独立的公平比特 $B$，就实现了它的一步转移。选中的位有 $\dfrac{1}{2}$ 的概率改变，故每个相邻顶点的转移概率为 $\dfrac{1}{2n}$，留在原处的概率为 $\dfrac{1}{2}$。

任取 $a \in \{0, 1\}^n$，令 $X_0 = a, Y_0 \sim \pi$。构造二者的耦合如下：每一步均匀选取 $i \in [n]$，再独立地等概率取 $0$ 或 $1$，将两条链的第 $i$ 个分量均置为该值，其余分量保持不变。

注意到任一坐标首次被选中后，两条链在该坐标上的分量始终相等。记 $\sigma$ 为所有坐标均至少被选中一次的最早时刻，则 $X_{\sigma} = Y_{\sigma}$，故相遇时间 $T \leq \sigma$。

把每个坐标看作一种卡片，$\sigma$ 正是 **例子 16.2.5** 中集齐 $n$ 种卡片所需的时间。对任意起点都可应用同一尾界，故

$$
d(t) \leq \mathbb{P}(\sigma > t) \leq n \left( 1 - \frac{1}{n} \right)^t \leq n e^{-\frac{t}{n}}
$$

取 $c > 0$，即得 $t_{\text{mix}}(e^{-c}) \leq \lceil n \ln n + cn \rceil$。因此在固定精度下，$O(n \ln n)$ 步就足以混合。
