### 16.1 Markov 链的概念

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

#### 定义 16.1.4 (稳态分布)

称 $\Omega$ 上的概率分布 $\pi$ 为 **稳态分布 (stationary distribution)**，若

$$
\pi P = \pi
$$

若 $X_0 \sim \pi$ 且 $\pi P = \pi$，则任意 $t \in \mathbb{N}$ 均有 $X_t \sim \pi$，因为 $\pi P^t = \pi$。

#### 定义 16.1.5 (命中时间, 返回时间)

任给 $x \in \Omega$，沿每条样本路径定义

$$
\tau_x = \inf \{t \in \mathbb{N} \mid X_t = x\}, \quad \tau_x^+ = \inf \{t \in \mathbb{N}_+ \mid X_t = x\}
$$

此处约定 $\inf \varnothing = +\infty$。

称 $\tau_x$ 为 $x$ 的 **命中时间 (hitting time)**，$X_0 = x$ 时称 $\tau_x^+$ 为 **返回时间 (return time)**。

#### 引理 16.1.6 (命中时间与返回时间的期望)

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

#### 定理 16.1.7 (稳态分布的存在性)

> 当状态空间 $\Omega$ 有限时，稳态分布存在。

_Proof._ 在 **定义 16.1.3** 的有限商偏序 $\Omega / {\sim}$ 中取任一极大元，记其对应的等价类为 $C$。由极大性可知，从 $C$ 出发不能到达 $C$ 之外，故限制在 $C$ 上的转移核仍为随机核，且对应的链不可约。在 $C$ 上构造稳态分布后，零延拓至 $\Omega$ 即可。

以下设链不可约。固定 $z \in \Omega$，记 $\tau = \tau_z^+$。由 **引理 16.1.6** 可知从 $z$ 出发时 $\tau$ 几乎必然有限，且 $\mathbb{E}_z[\tau] < +\infty$。记一次返回周期内访问 $y$ 的期望次数为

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

#### 定理 16.1.8 (稳态分布的唯一性)

> 有限不可约 Markov 链的稳态分布唯一，且在每个状态上严格为正。

_Proof._ 稳态分布 $\pi$ 已由 **定理 16.1.7** 给出。将行向量 $\pi$ 转置，稳态方程即 $(P - I)^T \pi^T = \mathbf{0}$。虑及归一化，只需证明 $\dim \ker((P - I)^T) = 1$。由行秩等于列秩，等价地证明 $\ker(P - I)$ 只含常值函数。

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

> _Rmk._ **定理 16.1.7** 的构造还给出 $\pi(z) = \dfrac{1}{\mathbb{E}_z[\tau_z^+]}$，因为首次返回周期 $(0, \tau_z^+]$ 内恰好访问 $z$ 一次。

### 16.2 Markov 链的收敛性

PageRank 可以用 Markov 链来建模。若用 power iteration 反复更新分布 $\mu P^t$，自然要问这些分布是否收敛到稳态分布。

#### 例子 16.2.1 (交替跳转)

设 $\Omega = \{0, 1\}$，令 $P(y \mid x) = [x \neq y]$。该链不可约，唯一稳态分布为 $\pi = \left( \dfrac{1}{2}, \dfrac{1}{2} \right)$。但从 $\delta_0$ 出发，有

$$
\delta_0 P^{2t} = \delta_0, \quad \delta_0 P^{2t + 1} = \delta_1
$$

故分布不收敛。问题在于链每隔两步才可能回到原状态。

#### 定义 16.2.2 (周期, 无周期)

对状态 $x \in \Omega$，记 $S_x = \{n \in \mathbb{N}_+ \mid P^n(x \mid x) > 0\}$，定义其周期为 $T(x) \triangleq \gcd S_x$，约定 $\gcd \varnothing = 0$。对于有限不可约链，$S_x$ 非空（见 **引理 16.1.6** 的证明）。

注意 $P^{m + n}(x \mid x) \geq P^m(x \mid x) P^n(x \mid x)$，故 $S_x$ 对加法封闭。

称 $x$ **无周期 (aperiodic)**，若 $T(x) = 1$。若每个状态都无周期，则称整个 Markov 链无周期。

#### 引理 16.2.3 (周期的性质)

> > (1) 若 $x \sim y$，则 $T(x) = T(y)$。\
> > (2) 若 $T(x) = d > 0$，则存在 $N_x \in \mathbb{N}_+$，使得任给 $n \geq N_x$，有 $n \in S_x \Leftrightarrow d \mid n$。

_Proof._ (1) $x = y$ 时显然。否则，由互达性，取从 $x$ 到 $y$、从 $y$ 到 $x$ 的正概率路径，长度分别为 $a, b \in \mathbb{N}_+$。于是 $a + b$ 同时属于 $S_x, S_y$。任给 $n \in S_y$，拼接路径可知 $a + n + b \in S_x$。故 $T(x)$ 整除 $(a + n + b) - (a + b) = n$，从而 $T(x) \mid T(y)$。交换 $x, y$ 即得 $T(y) \mid T(x)$。

(2) 用到如下数论事实：若非空集 $S \subset \mathbb{N}_+$ 对加法封闭，且 $\gcd S = d$，则 $S$ 包含所有充分大的 $d$ 的倍数。由于 $T(x) > 0$，$S_x$ 非空，又对加法封闭，故将此结论用于 $S_x$ 即得所需的充分性；必要性由 $d = \gcd S_x$ 即得。

> _Rmk._ 对不可约链，只需验证一个状态无周期。特别地，若某个状态有正概率自环，则整个链无周期。

#### 定理 16.2.4 (Markov 链的收敛性)

> 对于有限、不可约且无周期的 Markov 链，任给初始分布 $\mu$，当 $t \to +\infty$ 时，$\mu P^t$ 逐坐标收敛到唯一稳态分布 $\pi$。

_Proof._ 先证存在 $N \in \mathbb{N}_+$，使得 $P^N$ 的所有元素严格为正。由无周期性及 **引理 16.2.3**，对每个 $x$ 可取 $N_x$，使得任给 $t \geq N_x$ 均有 $P^t(x \mid x) > 0$。再由不可约性，对每对 $x, y$ 取 $\ell_{x, y} \in \mathbb{N}$ 使 $P^{\ell_{x, y}}(y \mid x) > 0$。当 $t \geq N_x + \ell_{x, y}$ 时，有

$$
P^t(y \mid x) \geq P^{t - \ell_{x, y}}(x \mid x) P^{\ell_{x, y}}(y \mid x) > 0
$$

故取 $N = \displaystyle\max_{x, y \in \Omega} (N_x + \ell_{x, y})$ 即可。

由 **定理 16.1.8** 可知 $\pi$ 严格为正，又由于 $P^N$ 全正，可取 $0 < \epsilon < 1$ 使得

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

### 16.3 时间反演 Markov 链

#### 定义 16.3.1 (时间反演 Markov 链)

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

#### 命题 16.3.2 (时间反演的轨迹分布)

> 设 $\pi$ 为 $P$ 的严格为正的稳态分布，$\widehat{P}$ 为关于 $\pi$ 的反向核。任给 $n \in \mathbb{N}$，设 $(X_0, \cdots, X_n)$ 由 $(\pi, P)$ 生成，$(\widehat{X}_0, \cdots, \widehat{X}_n)$ 由 $(\pi, \widehat{P})$ 生成，则
> $$
> (X_0, \cdots, X_n) \equiv_{\text{d}} (\widehat{X}_n, \cdots, \widehat{X}_0)
> $$

_Proof._ 由 **定义 16.1.2** 中的轨迹联合分布公式，两侧在 $(x_0, \cdots, x_n)$ 上的概率分别对应下式的右、左两端。代入反向核后，中间的 $\pi(x_i)$ 逐项消去：

$$
\pi(x_n) \prod_{i = 0}^{n - 1} \widehat{P}(x_i \mid x_{i + 1}) = \pi(x_0) \prod_{i = 0}^{n - 1} P(x_{i + 1} \mid x_i)
$$

明所欲证。

#### 定义 16.3.3 (细致平衡)

对于概率分布 $\pi$ 与转移核 $P$，若

$$
\forall x, y \in \Omega, \pi(x) P(y \mid x) = \pi(y) P(x \mid y)
$$

则称二者满足 **细致平衡 (detailed balance)** 条件。细致平衡蕴含稳态，因为

$$
(\pi P)(y) = \sum_{x \in \Omega} \pi(x) P(y \mid x) = \sum_{x \in \Omega} \pi(y) P(x \mid y) = \pi(y)
$$

当 $\pi$ 严格为正时，由 **定义 16.3.1**，细致平衡当且仅当 $P = \widehat{P}$。此时称该链关于 $\pi$ **可逆 (reversible)**。

> _Intuition._ 从轨迹看，可逆性意味着从 $\pi$ 出发时，一段轨迹与把它倒过来具有相同的分布，仅看轨迹无法区分时间的方向。

> _Intuition._ 也可以把 $F(x, y) = \pi(x) P(y \mid x)$ 理解为每一步从 $x$ 付给 $y$ 的钱。稳态只要求每个状态的总收入等于总支出；细致平衡则要求任意两个状态间的“双向流量”相等，这是比稳态性更强的条件。

#### 例子 16.3.4 (基于稳态分布的采样)

设 $\Omega$ 为有限状态空间，$E: \Omega \to \mathbb{R}$ 为能量函数，希望从分布

$$
\pi(x) = Z^{-1} \exp\left( -\frac{E(x)}{T} \right), \quad Z = \sum_{x \in \Omega} \exp\left( -\frac{E(x)}{T} \right)
$$

中采样，其中 $T > 0$ 为温度，$Z$ 为归一化常数。以下取 $T = 1$。直接计算 $Z$ 需要对整个状态空间求和，而比值 $\dfrac{\pi(y)}{\pi(x)} = \exp(E(x) - E(y))$ 不涉及 $Z$。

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

由 **定理 16.2.4** 可知，运行充分多步后，当前状态的分布可以充分接近 $\pi$。

> _Rmk._ 但需要注意的是这一构造尽管保证收敛，但由于没有利用状态空间的结构，所以不一定高效。
