# 遗传算法（Genetic Algorithms）

## 1. 简介（Introduction）

遗传算法是一种模仿达尔文"自然选择、适者生存"的全局随机搜索与优化算法，由 John Holland 在 1975 年系统提出。它不需要梯度，也不要求目标函数连续或可导。
适合问题：多峰、离散、组合优化、目标函数“黑箱”等。

概念对照：

| 生物学术语 | GA 中的含义 |
| :--- | :--- |
| 个体 / 染色体 | 一个候选解（编码后的形式） |
| 基因 | 编码中的一位或一个分量 |
| 种群 | 当前这一代所有候选解的集合 |
| 适应度 | 衡量解好坏的数值（越大越好） |
| 基因型 / 表现型 | 编码串 / 解码后的实际解 |
| 代（generation） | 一次完整的迭代 |

<img width="2720" height="2200" alt="genetic_algorithm_flowchart" src="[https://github.com/user-attachments/assets/70e33fc4-7535-4bae-9367-2a8728fcc508](https://github.com/user-attachments/assets/70e33fc4-7535-4bae-9367-2a8728fcc508)" />

## 2. 编码（Encoding）

编码主要由四个方向产生：
- 二进制编码（binary encoding）：经典做法。例如 $x \in [0, 10]$、精度 0.01 时，大约需要 10 位二进制。优点是交叉、变异都很简单；缺点是精度受位数限制，并且存在"汉明悬崖"（相邻整数的二进制可能差很多位，可以改用格雷码缓解）。
- 实数编码（real-valued encoding）：直接用浮点数向量表示解，适合连续参数优化，是现在最常用的方式。
- 排列编码（permutation encoding）：用于 TSP、调度等"排顺序"的问题，例如 `[3, 1, 4, 2, 5]`。
- 树编码（tree encoding）：用于遗传编程（GP），用来进化公式或程序本身。

### 2.1 二进制编码（Binary Encoding）

定义：用一串 0/1 位串（bit string）表示一个解，每一位是一个基因（gene），位串长度叫染色体长度（chromosome length, $L$）。

示例问题：在 $x \in [-1, 2]$ 上最大化 $f(x) = x \cdot \sin(10\pi x) + 2$，要求精度（precision）为 $0.01$。

位数满足：

$$2^L \ge \frac{2 - (-1)}{0.01} + 1 = 301$$

所以 $L = 9$。

#### $L$ 的推导过程：

对于连续区间 $`[x_{\min}, x_{\max}]`$ 和目标精度 $\epsilon$，二进制串长度 $L$ 需满足：

$$2^L - 1 \ge \frac{x_{\max} - x_{\min}}{\epsilon}$$

移项后即为公式形式（两者完全等价）：

$$2^L \ge \frac{x_{\max} - x_{\min}}{\epsilon} + 1 \implies L = \left\lceil \log_2 \left( \frac{x_{\max} - x_{\min}}{\epsilon} + 1 \right) \right\rceil$$

（注：$\lceil \cdot \rceil$ 表示向上取整）

```python
LOW, HIGH, PREC = -1.0, 2.0, 0.01
N_BITS = math.ceil(math.log2((HIGH - LOW) / PREC + 1))   # L = 9，将数学公式代码化，自动算出满足精度 0.01 所需的最小二进制位数。

# 在 GA 术语中，N_BITS 即为染色体长度（Chromosome Length）

#%%
# 二进制转十进制整数，线性区间缩放。
def bin_decode(bits):                       # 基因型 → 表现型
    integer = int("".join(map(str, bits)), 2)
    return LOW + integer * (HIGH - LOW) / (2 ** N_BITS - 1)

#%%
# 模拟生物繁殖中的染色体重组，将两个父代个体（p1, p2）的优良基因片段组合在一起，生成两个子代。
def single_point_crossover(p1, p2, cut):    # 单点交叉
    return p1[:cut] + p2[cut:], p2[:cut] + p1[cut:]

#%%
# 维持种群多样性，防止算法过早陷入局部最优解
def bit_flip_mutation(bits, pm):            # 位翻转变异，pm 常取 1/L
    return [1 - b if random.random() < pm else b for b in bits]

#%%
# （位翻转变异完全等同于这一段代码：）
def bit_flip_mutation(bits, pm):
    new_bits = []
    for b in bits:                      # 1. 逐个检查染色体上的每一位
        if random.random() < pm:        # 2. 掷骰子：生成 [0, 1) 随机数，判断是否小于变异率 pm
            new_bits.append(1 - b)      # 3. 触发变异：0 变 1，1 变 0
        else:
            new_bits.append(b)          # 4. 未触发：保持原基因不变
    return new_bits
```

（在“选择 $\to$ 交叉 $\to$ 变异”的循环中，交叉只能“重组”已有基因，无法“创造”新基因。）

汉明悬崖（Hamming Cliff）：在表现型空间（phenotype space）中相邻的两个值，在二进制下可能差很多位。例如 `7 = 0111`、`8 = 1000`，四位全都不同，变异很难让 7 "走一步"到 8。解决办法是用格雷码（Gray code），它保证相邻整数只差一位。

#### Gray code：

核心性质是：任意两个相邻整数对应的格雷码，海明距离严格等于 1（永远只有 1 个比特不同）。

```python
def to_gray(bits):   # g_i = b_{i-1} XOR b_i
    return [bits[0]] + [bits[i-1] ^ bits[i] for i in range(1, len(bits))]
# 7 → 0100,  8 → 1100   只差 1 位
```

在真正运行格雷码遗传算法时，种群染色体本身存储的就是格雷码（交叉和变异直接作用在格雷码上）。因此，在计算适应度 $f(x)$ 时，我们需要的是它的逆操作（格雷码 $\to$ 标准二进制），再代入之前的 `bin_decode` 还原成实数 $x$：

```math
\text{染色体（格雷码）} \xrightarrow{\text{gray\_to\_bin}} \text{标准二进制} \xrightarrow{\text{bin\_decode}} \text{实数 } x \xrightarrow{f(x)} \text{适应度}
```


### 2.2 实数编码（Real-Valued Encoding）

定义：染色体直接就是一个实数向量 $`x = (x_1, x_2, \dots, x_n)`$，每个分量对应一个决策变量（decision variable），不需要额外的解码步骤。

示例问题：参数标定（parameter calibration）。为某个模型寻找 3 个参数 $(a, b, c)$，每个参数都有自己的取值边界（bounds）。

```python
# 几何意义：BOUNDS 在三维空间里框出了一个长方体“搜索盒子”。
# 种群里的每一条染色体（例如 x = np.array([0.35, 6.2, -1.8])）都是这个盒子里的一个空间坐标点，算法只能在盒子内部寻找最优解。

BOUNDS = np.array([[0.0, 1.0],     # a
                   [0.0, 10.0],    # b
                   [-5.0, 5.0]])   # c

#%%
# 算术交叉就是对两个父代向量做随机加权平均（数学上称为凸组合 / 线性插值）
def arithmetic_crossover(p1, p2):           # 算术交叉
    alpha = rng.random()
    return alpha*p1 + (1-alpha)*p2, (1-alpha)*p1 + alpha*p2

#%%
# 模拟二进制交叉（SBX, Simulated Binary Crossover）是实数编码遗传算法（如著名的 NSGA-II）中最经典的交叉算子。
def sbx_crossover(p1, p2, eta=15):          # 模拟二进制交叉 SBX
                                            # eta（η_c，Distribution Index）控制着子代距离父代的远近
    u = rng.random(p1.shape)
    beta = np.where(u <= 0.5, (2*u)**(1/(eta+1)),
                    (1/(2*(1-u)))**(1/(eta+1)))
    return (0.5*((1+beta)*p1 + (1-beta)*p2),
            0.5*((1-beta)*p1 + (1+beta)*p2))

#%%
# 高斯变异（Gaussian Mutation）是实数编码中最常用的变异算子。
# 核心思想：给选中的参数加上一个均值为 0 的正态分布随机噪声——绝大多数时候做小幅度的局部微调，偶尔触发一次大幅度跳跃，帮助算法跳出局部最优。
def gaussian_mutation(x, pm=0.3, scale=0.1):  # 高斯变异
    sigma = scale * (BOUNDS[:, 1] - BOUNDS[:, 0])   # 步长按各维取值范围缩放
    mask = rng.random(x.shape) < pm
    y = x + mask * rng.normal(0, sigma)
    return np.clip(y, BOUNDS[:, 0], BOUNDS[:, 1])   # 越界修复
```

### 2.3 排列编码（Permutation Encoding）

定义：染色体是 $0 \dots n-1$ 的一个排列（permutation），每个元素出现且只出现一次。基因的顺序本身就是解。
一个关键陷阱是：普通的单点交叉会破坏排列，产生不可行解（infeasible solution）。

```python
#%%
# 核心思想：完整保留 p1 的一段连续子路径（继承局部好路线），剩下的空位严格按照 p2 的访问顺序依次填满（继承 p2 的相对顺序）
def order_crossover(p1, p2):        # 顺序交叉 OX
    n = len(p1)
    i, j = sorted(random.sample(range(n), 2))
    child = [None] * n
    child[i:j+1] = p1[i:j+1]                     # 保留 p1 的一段
    fill = [g for g in p2 if g not in child]     # 其余位置按 p2 中的相对顺序填入
    for k, idx in enumerate(list(range(j+1, n)) + list(range(0, i))):
        child[idx] = fill[k]
    return child

# 因为不能凭空改数字，排列变异只能通过调换现有元素的位置来制造新解。
# 两段代码开头都写了 t = tour[:]，是为了先拷贝一份新列表，避免直接修改原染色体。

def swap_mutation(tour):            # 交换变异
    t = tour[:]; i, j = random.sample(range(len(t)), 2)
    t[i], t[j] = t[j], t[i]
    return t

def inversion_mutation(tour):       # 倒位变异
    t = tour[:]; i, j = sorted(random.sample(range(len(t)), 2))
    t[i:j+1] = reversed(t[i:j+1])
    return t
```

#### 对比部分映射交叉（PMX）、顺序交叉（OX）和边重组交叉（ERX）：

- **PMX**（目标：尽可能让每个元素待在它在父代中原本的索引位置上）
  1. 截取片段并建立映射表：复制 `p1[2:6]` 到 `child`，同时记录 `p1` 与 `p2` 在切段内一一对应的双向映射关系：

     ```text
     p1 切段:  2   3   4   5
               ↕   ↕   ↕   ↕
     p2 切段:  5   1   6   0
     child:  [_, _, 2, 3, 4, 5, _, _]
     ```

  2. 尝试按 `p2` 的绝对位置直接填入空位：
     - 索引 1：`p2[1] = 7`，不在 `child` 中，无冲突 $\to$ 直接原地保留 `child[1] = 7`。
  3. 遇到冲突，沿映射表级联替换（直到找到未出现的元素）：
     - 索引 0：`p2[0] = 3`（冲突）$\xrightarrow{\text{映射}}$ `1`（无冲突）$\to$ `child[0] = 1`。
     - 索引 6：`p2[6] = 2`（冲突）$\xrightarrow{\text{映射}}$ `5`（依然冲突！）$\xrightarrow{\text{继续映射}}$ `0`（无冲突）$\to$ `child[6] = 0`。
     - 索引 7：`p2[7] = 4`（冲突）$\xrightarrow{\text{映射}}$ `6`（无冲突）$\to$ `child[7] = 6`。
     - **PMX 结果**：`[1, 7, 2, 3, 4, 5, 0, 6]`（注意 `7` 稳稳留在了原本的 1 号位）。

- **OX**（目标：放弃绝对位置，严格保留 `p2` 中剩余元素的先后相对顺序）
  1. 复制 `p1` 片段：`child = [_, _, 2, 3, 4, 5, _, _]`。
  2. 筛出 `p2` 中缺失元素并保序：踢掉 `{2, 3, 4, 5}`，得到 `fill = [7, 1, 6, 0]`。
  3. 从 `j+1` 开始环形回填：将 `[7, 1, 6, 0]` 依次填入索引 `6, 7, 0, 1`。
     - **OX 结果**：`[6, 0, 2, 3, 4, 5, 7, 1]`（所有来自 `p2` 的元素绝对位置全变了，但彼此前后顺序完全没乱）。

- **ERX**（目标：彻底忘掉位置和顺序，只关心“谁和谁在父代里直接相连”）
  1. 合并两父代的邻接表（TSP 为闭合环，首尾相连）：
     - `0: {1, 2, 6, 7}` | `1: {0, 2, 5, 6}` | `2: {0, 1, 3, 4}` | `3: {2, 4, 7}`
     - `4: {2, 3, 5}` | `5: {1, 4, 6, 7}` | `6: {0, 1, 5, 7}` | `7: {0, 3, 5, 6}`
     - （注：`3-4` 在两个父代中都相邻，属于“公共边”，改良版 ERX 会优先选择公共边。）
  2. 贪心构造路径（每次选定当前城市 `curr` 后，从所有邻接表中删去 `curr`，下一步优先跳往剩余邻居数量最少的邻接城市，防止某个城市沦为“孤岛”）：
     - 起点取 `p1[0] = 0`，删去 `0`；`0` 的邻居 `{1, 2, 6, 7}` 剩余度均为 3，随机选 `2`。
     - 删去 `2`；`2` 的邻居 `{1, 3, 4}` 剩余度均为 2，随机选 `3`。
     - 删去 `3`；`3` 的邻居 `4` 剩余度为 1，`7` 剩余度为 2 $\to$ 必须选 `4`（成功保护了公共边 `3-4`）。
     - 删去 `4`；仅剩邻居 `5` $\to$ 选 `5`。
     - 删去 `5`；`1` 和 `7` 剩余度均为 1，随机选 `1` $\to$ 仅剩 `6` $\to$ 仅剩 `7`。
     - **ERX 结果**：`[0, 2, 3, 4, 5, 1, 6, 7]`。
     - **检验保边率**：这条子代的 8 条边 `(0,2), (2,3), (3,4), (4,5), (5,1), (1,6), (6,7), (7,0)` 100% 全部直接来自 `p1` 或 `p2`，一条“凭空瞎连的废边”都没有产生。

### 2.4 树编码（Tree Encoding）

定义：染色体是一棵语法树（syntax tree / expression tree）。内部节点来自函数集（function set），比如 `+`、`−`、`×`；叶子节点来自终端集（terminal set），即变量和常数。GA 在这里进化的不是参数，而是公式或程序的结构本身。

```python
FUNCS = {'+': lambda a, b: a + b, '-': lambda a, b: a - b, '*': lambda a, b: a * b}
TERMS = ['x', 1.0, 2.0]

def random_tree(depth=3):                  # grow 法随机生成
    if depth == 0 or (depth < 3 and random.random() < 0.3):
        return random.choice(TERMS)
    op = random.choice(list(FUNCS))
    return (op, random_tree(depth-1), random_tree(depth-1))

def evaluate(tree, x):                     # 递归求值 = 解码
    if isinstance(tree, tuple):
        op, l, r = tree
        return FUNCS[op](evaluate(l, x), evaluate(r, x))
    return x if tree == 'x' else tree

def subtree_crossover(t1, t2):             # 子树交叉：交换两棵树的随机子树
    p1, s1 = random.choice(list(subtrees(t1)))
    p2, s2 = random.choice(list(subtrees(t2)))
    return replace(t1, p1, s2), replace(t2, p2, s1)

def subtree_mutation(tree):                # 子树变异：用新生成的子树替换
    path, _ = random.choice(list(subtrees(tree)))
    return replace(tree, path, random_tree(depth=2))
```

## 3. 选择（Selection）

选择（selection）负责决定当前种群中哪些个体能成为父代（parents），进入交配池（mating pool）参与繁殖。它不产生新解，只改变好解和差解在种群中的比例。

评价一种选择方式，主要看下面几个指标：
- 选择压力（selection pressure）：好个体比差个体多获得多少繁殖机会。压力大，收敛快；压力过大，种群会迅速被少数个体占满，出现早熟收敛（premature convergence），困在局部最优。
- 期望复制数（expected number of copies）：一次选出 $N$ 个父代时，某个个体平均会被选中几次。
- 接管时间（takeover time）：只做选择、不做交叉和变异时，最优个体占满整个种群需要的代数。接管时间越短，选择压力越大。
- 遗传漂变（genetic drift）/ 采样误差（sampling error）：选择是随机抽样，好个体也可能纯粹因为运气差而一次都没被选中，从此丢失。
- 尺度不变性（scale invariance）：适应度整体加上一个常数，或者乘以一个正数，选择概率是否保持不变。

### 3.1 轮盘赌选择（Roulette Wheel Selection）

核心思想：把所有个体的适应度拼成一个大圆盘，每个个体占有的扇形面积与其适应度成正比。转动指针，指针停在谁的扇区，谁就获得繁殖权。个体 $i$ 被选中的概率等于它的适应度占总适应度的比例：

$$p_i = \frac{f_i}{\sum_{j=1}^{N} f_j}$$

```python
def roulette_probs(fit):
    if np.any(fit < 0):
        raise ValueError("roulette needs non-negative fitness")
    return fit / fit.sum()

def roulette_select(fit, n):
    cum = np.cumsum(roulette_probs(fit))     # 累积概率，即转盘上的刻度
    r = rng.random(n)                        # 独立转 n 次
    return np.searchsorted(cum, r)           # 找到 r 落在哪个扇区
```

主要缺点：

① 尺度敏感（scale sensitivity）。把所有适应度都加上 1000：

```text
roulette, original : [0.571 0.091 0.08 ] ...
roulette, +1000    : [0.104 0.1   0.1  ] ...   ← 几乎变成均匀随机选择
```

问题本身没有变，好坏排序也没有变，选择压力却几乎消失了。这意味着适应度函数怎么构造（比如 $-f(x)$ 还是 $C - f(x)$）会直接影响算法行为。

② 不能处理负适应度。概率不能为负，所以最小化问题必须先转换成非负的适应度（如 $\text{fit} = -f(x)$ 仍可能为负，常改用 $\text{fit} = 1/(1+f(x))$）。

③ 前期压力过强，后期压力不足。前期个体差异大，超级个体会垄断种群；后期大家的适应度都很接近（比如 99 和 100），概率几乎相同，选择压力又几乎为零，算法在最优解附近"原地打转"。

④ 采样噪声大。转 $N$ 次是 $N$ 次独立抽样，实际复制数波动很大。

改进 1：随机遍历抽样（Stochastic Universal Sampling, SUS）
只转一次转盘，但盘上有 $N$ 个等间距指针（equally spaced pointers），一次选出全部 $N$ 个父代：

```python
def sus_select(fit, n):
    cum = np.cumsum(roulette_probs(fit))
    start = rng.uniform(0, 1 / n)            # 只随机一次
    pointers = start + np.arange(n) / n      # N 个等间距指针
    return np.searchsorted(cum, pointers)
```

改进 2：适应度缩放（Fitness Scaling）
先对适应度做变换，再用轮盘赌。例如 Sigma 缩放（sigma scaling）：

$$f'_i = \max\big(f_i - (\bar{f} - c \cdot \sigma_f),\ 0\big)$$

总之，目前一般不推荐直接使用原始轮盘赌。在适应度天然非负、量纲稳定的问题上，或者在教学中，"SUS + 适应度缩放"仍然可以用。

### 3.2 排序选择（Rank Selection / Ranking Selection）

核心思想：把全种群按适应度从差到好排个名次（最差为第 1 名，最好为第 $N$ 名），然后丢掉原始适应度数值，直接把“名次”当作权重来转轮盘。

最常用的是线性排序（linear ranking）：最差个体 $\text{rank} = 1$，最好个体 $\text{rank} = N$，

$$p(r) = \frac{2 - SP}{N} + \frac{2(r - 1)(SP - 1)}{N(N - 1)}$$

$SP$（selective pressure，选择压力参数）取值在 $[1, 2]$ 之间。它的含义是：最优个体的期望复制数就等于 $SP$。$SP = 1$ 时等于均匀随机选择；$SP = 2$ 时，最差个体的概率为 0。

```python
def linear_rank_probs(fit, sp=1.5):
    n = len(fit)
    ranks = np.empty(n)
    ranks[np.argsort(fit)] = np.arange(1, n + 1)     # 最差=1, 最好=N
    return (2 - sp) / n + 2 * (ranks - 1) * (sp - 1) / (n * (n - 1))

def rank_select(fit, n, sp=1.5):
    return rng.choice(len(fit), size=n, p=linear_rank_probs(fit, sp))
```

缺点：
- 丢失了适应度差距的信息。50 对 8 和 9 对 8，在排序选择看来都只是"第一名对第二名"。如果最优个体确实远远好于其他个体，它的优势反而被压低了。
- 每一代都要排序，复杂度是 $O(N \log N)$，比锦标赛慢。不过种群规模通常只有几百，实际影响不大。
- 还需要选择 $SP$ 这个参数。如果需要更强的压力，可以用指数排序（exponential ranking），$`p_r \propto c^{N-r}`$，其中 $0 < c < 1$。

适用场景：适应度尺度变化大、会出现负值，或者早期很容易出现超级个体的问题。

### 3.3 锦标赛选择（Tournament Selection）

每次从种群中随机抽取 $k$ 个个体组成一场"比赛"，适应度最高的胜出并进入交配池，一共重复 $N$ 次。$k$ 叫锦标赛规模（tournament size），它直接控制选择压力。$k = 2$ 时叫二元锦标赛（binary tournament）。

```python
def tournament_select(fit, n, k=3):
    contestants = rng.integers(0, len(fit), size=(n, k))      # n 场比赛，每场 k 人
    winners = contestants[np.arange(n), np.argmax(fit[contestants], axis=1)]
    return winners
```

只需要做比较（`argmax`），不需要求和、归一化或排序，这是它最大的优点。

理论概率：有放回抽样时，排名为 $r$（最差 = 1）的个体胜出的概率是：

$$p(r) = \frac{r^k - (r - 1)^k}{N^k}$$

也就是"$k$ 个参赛者里最好的恰好是它"的概率。

主要优点：
- 不需要全局信息：每场比赛只看 $k$ 个个体，不需要计算总适应度，也不需要全局排序，所以天然适合并行计算（parallel computing）和分布式 GA。
- 只依赖比较：最小化只需把 `argmax` 改成 `argmin`，负值也没问题。
- 容易扩展到复杂比较规则：
  - 约束处理（constraint handling）：Deb 的可行性规则（feasibility rules）规定，可行解胜过不可行解；两个都可行时比较目标值；两个都不可行时比较违反约束的程度。
  - 多目标优化（multi-objective optimization）：NSGA-II 使用拥挤度锦标赛（crowded tournament），先比较 Pareto 等级（Pareto rank），等级相同时再比较拥挤距离（crowding distance）。

目前主要的默认选择方法就是锦标赛选择。单目标、多目标和带约束的问题都适用。$k = 2$ 到 $3$ 是最常用的设置。

### 3.4 精英保留（Elitism / Elitist Strategy）

每一代把适应度最高的 $e$ 个个体（精英个体，elite individuals）原样复制到下一代，不参与交叉和变异；剩下的 $N - e$ 个位置由正常的"选择 $\to$ 交叉 $\to$ 变异"流程产生。

要注意的是，精英保留不是一种独立的选择算子，它是一个"外挂"，可以和前面三种任意一种组合，属于替换策略（replacement strategy）的范畴。

```python
def next_generation(pop, fit_fn, select_fn, n_elite, mutate_fn):
    fit = fit_fn(pop)
    elite_idx = np.argsort(-fit)[:n_elite]
    elites = pop[elite_idx]                                   # 精英：直接保留
    parents = pop[select_fn(fit, len(pop) - n_elite)]         # 其余：正常选择
    children = mutate_fn(parents)                             # （这里只演示变异）
    return np.concatenate([elites, children])
```

在普通的代际替换（generational replacement）中，父代会被子代全部替换。而当前最优个体：
1. 可能因为采样误差根本没被选中（见遗传漂变）；
2. 即使被选中，交叉和变异也可能破坏它。

结果就是"历史最优解"丢失，最优适应度曲线来回震荡。

精英数量的取舍：
- 一般取种群的 1% 到 5%，或者干脆只取 1 到 2 个。
- 精英太多会导致多样性下降、早熟收敛，因为精英会在交配池中被反复选中，不断复制自己。
- 相关的思路是 $(\mu + \lambda)$ 策略：父代 $\mu$ 个和子代 $\lambda$ 个合并之后，取最好的 $\mu$ 个进入下一代，可以看作"全员精英"。NSGA-II 就是这种结构，所以选择压力很强，需要靠拥挤距离来维持多样性。
- 另一种思路是稳态 GA（steady-state GA）：每次只生成一两个子代，替换掉最差的个体，最优个体自然会被保留下来。

## 4. 交叉（Crossover）

核心框架和绝大部分算子（单点交叉、算术交叉、SBX、OX、PMX）前面都已经拆解过了。

## 5. 变异（Mutation）

把“选择、交叉、变异”放在一起看，三者的分工非常清晰：
- 选择在“做减法”：淘汰差解、复制好解，会让种群越来越趋同。
- 交叉在“做重组”：只能把种群里已经存在的基因重新排列组合，无法凭空变出新基因。
- 变异在“做加法”：强行引入种群中原本不存在的新特征（探索 / Exploration）。

在高斯变异之外，实数编码还有一个在工业界和顶会论文中出镜率极高的算子——多项式变异。它是 SBX（模拟二进制交叉）的官方原配搭档（两者同为著名多目标算法 NSGA-II 的默认算子，由同一位学者 Deb 提出）。

- 高斯变异（$x' = x + \mathcal{N}(0, \sigma^2)$）：噪声是无界的（理论上可能抽出 $-\infty$ 到 $+\infty$），加完后容易跑出边界，只能事后用 `np.clip` 强行截断。
- 多项式变异：扰动是天然有界的，直接在 $`[x_{\min}, x_{\max}]`$ 范围内按多项式概率分布采样，永远不会越界，并且越靠近边界时，向边界外侧扰动的幅度会自动收敛。

```python
def polynomial_mutation(x, low, high, pm=0.3, eta_m=20):
    u = rng.random(x.shape)
    # 50% 概率向左微调 (delta < 0)，50% 概率向右微调 (delta > 0)
    delta = np.where(
        u < 0.5,
        (2 * u) ** (1 / (eta_m + 1)) - 1,
        1 - (2 * (1 - u)) ** (1 / (eta_m + 1))
    )
    mask = rng.random(x.shape) < pm
    # 扰动直接按区间宽度缩放，并确保落在 [low, high] 内
    y = x + mask * delta * (high - low)
    return np.clip(y, low, high)
```

（注：标准严格版还会把当前点到上下界的距离 $`\delta_1 = \frac{x - \text{low}}{\text{high} - \text{low}}`$ 和 $`\delta_2 = \frac{\text{high} - x}{\text{high} - \text{low}}`$ 代入幂次内部，使新点严格无需 `clip`；上面是最常用的简化等价写法。）

超参数 `eta_m`：
- `eta_m` 越大（如 20 ~ 50）：$\delta$ 被强烈压缩在 0 附近，变异基本只做极精细的局部微调。
- `eta_m` 越小（如 1 ~ 5）：$\delta$ 更容易接近 -1 或 +1，产生大跨度跳跃，增强跳出局部最优的能力。

无论换哪种编码，设计变异算子都必须死守两条铁律：① 不能破坏解的合法性；② 变异率必须够小（否则退化为纯随机乱猜）。

## 6. 遗传算法（GA）与 GIS 的关系

GIS 中的大量核心问题（设施选址、土地分配、路网规划、地图注记）本质上都是高维、非线性、带空间拓扑约束的组合优化或多目标决策问题（其中许多属于 NP-hard 问题）。当栅格像元数或路网节点数达到成千上万时，精确求解算法（如整数规划、穷举）极易遭遇“组合爆炸”，而遗传算法不依赖梯度、能处理离散与空间约束，且天然擅长多目标权衡，因此成为 GIS 空间优化（Spatial Optimization）的标配工具。

- **空间选址与设施布局（Location-Allocation）**
  例如最大覆盖选址（MCLP）、P-中位问题、新能源与基建选址。
  *一般来说，如果涉及到“建设成本最低 + 人口覆盖率最高 + 空间公平性最好”等冲突目标时，直接上 NSGA-II 输出 Pareto 前沿供规划部门比选。*

- **土地利用空间优化配置（Land Use Allocation）**
  城市规划与生态保护需要在有限的国土空间栅格上，决定每个像元（Cell）未来应该分配给耕地、林地、建设用地还是水域。不仅要满足面积总量约束（如耕地红线），还要兼顾空间形态约束——比如建设用地不能东一块西一块地零散分布，必须保持较高的空间紧凑度（Compactness）和连通性。
  典型应用：多目标空间优化、耦合元胞自动机（GA-CA，用 GA 优化土地利用的空间格局与数量结构，或校准 CA 模型的转换规则，用于模拟和调控未来城市扩张边界）。
  *常用二维栅格矩阵编码或图斑（Patch）编码，配合专用的空间交叉/变异算子（如整块交换相邻斑块，避免产生破碎的“椒盐像元”），并结合 NSGA-II / NSGA-III 求解多目标权衡。*

- **空间网络与路径规划（Routing & Network Design）**
  在 GIS 路网分析（Network Analysis）和三维地形分析中，GA 负责求解带复杂现实约束的动态路径与线网设计。
  典型问题：
  1. 车辆路径问题（VRP）及变种：在真实路网上规划多辆快递车、垃圾清运车或校车的路线，同时满足载重限制、时间窗（VRPTW）和实时路况。
  2. 灾害应急疏散：地震、洪水发生时，动态分配受灾区人群的撤离路径与避难所，避免主干道拥堵。
  3. 三维空间航迹与选线：结合 DEM 地形高程、禁飞区和障碍物，规划无人机（UAV）巡检/测绘航线，或辅助公路、输电线路、油气管道的自动选线（平衡土方成本与地质灾害风险）。

  *路网节点排序采用排列编码（OX / ERX + 倒位变异），并常与 2-opt 等局部搜索结合构成 Memetic 算法；三维连续航迹则常用实数编码。*

- **自动制图综合与地图注记配置（Cartography & Generalization）**
  在大比例尺缩编到小比例尺的自动制图过程中，存在大量高难度的几何排布优化问题。
  地图注记自动配置（Map Label Placement）：在要素密集的地图上，为成百上千个点/线/面要素摆放文字标签，要求标签互不压盖、不遮挡重要地物、与所属要素指向明确。这是一个经典的 NP-hard 组合优化问题，GA（或模拟退火 SA）是自动排版引擎的常用核心算法。
