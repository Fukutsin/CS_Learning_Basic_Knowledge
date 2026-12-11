# 单目标优化（Single-Objective Optimization）
## 1. 定义
最优化（optimization）就是在所有可行的方案中，找出让某个指标最好的那一个。单目标优化指的是这个评价指标只有一个。

**标准形式（standard form）**：

```math
\begin{aligned}
\min_{\mathbf{x}} \quad & f(\mathbf{x}) \\
\text{s.t.} \quad & g_i(\mathbf{x}) \le 0, \quad i = 1, \dots, m \\
& h_j(\mathbf{x}) = 0, \quad j = 1, \dots, p \\
& \mathbf{x} \in \mathcal{X}
\end{aligned}
```

| 符号 | 名称 | 含义 | GA 中的对应 |
| :--- | :--- | :--- | :--- |
| $x = (x_1, \dots, x_n)$ | 决策变量（decision variables） | 你能控制、需要求出的量 | 染色体（chromosome） |
| $f(x)$ | 目标函数（objective function） | 衡量方案好坏的唯一标准，也叫代价函数（cost function）或损失函数（loss function） | 适应度函数（fitness function）的来源 |
| $g_i(x) \le 0$ | 不等式约束（inequality constraints） | 如预算上限、容量限制 | 罚函数或可行性规则 |
| $h_j(x) = 0$ | 等式约束（equality constraints） | 如总面积必须等于某个值 | 同上 |
| $\mathcal{X}$ | 定义域 / 搜索空间（search space） | 变量的取值范围，如上下界 | 编码范围（bounds） |
| $\text{s.t.}$ | subject to | “满足……条件” | — |

满足全部约束的 x 的集合叫可行域（feasible region / feasible set），其中的点叫可行解（feasible solution）。可行域中让 f 最小的点 x* 叫最优解（optimal solution），对应的 f(x*) 叫最优值（optimal value）。

最大化和最小化可以互相转换（标准库通常只写最小化形式）：

$$\max f(\mathbf{x}) \iff \min\, -f(\mathbf{x})$$

## 2. 难点：局部最优和全局最优

<img width="2720" height="1200" alt="local_vs_global_optimum" src="https://github.com/user-attachments/assets/6dc89c88-81be-4555-87a7-cb9be6ac481a" />

- **全局最优（global optimum）**：整个可行域中 f 最小的点。
- **局部最优（local optimum）**：在它附近的一个小邻域里最小，但放到全局不一定最小。

据此可以把目标函数分为：

- 单峰函数（unimodal function）：只有一个谷底，局部最优就是全局最优。
- 多峰函数（multimodal function）：有多个谷底，容易陷入局部最优。

凸优化（convex optimization）是一个极其重要的特例。如果目标函数是凸函数（convex function）（形状像一只碗），可行域也是凸集（convex set），那么任何局部最优都是全局最优。线性规划、最小二乘都属于凸优化，所以能高效、可靠地求出全局最优。非凸问题则没有这个保证，这正是 GA 这类全局搜索方法存在的意义。

## 3. 最优性条件（Optimality Conditions）

对可微的无约束问题：

- **一阶必要条件（first-order necessary condition）**：在最优点处梯度为零，∇f(x*) = 0。满足它的点叫驻点（stationary point），可能是极小值、极大值或鞍点（saddle point）。
- **二阶充分条件（second-order sufficient condition）**：同时满足海森矩阵（Hessian matrix）∇²f(x*) 正定（positive definite），就能确定是局部极小值。

对有约束问题，对应的条件是 KKT 条件（Karush–Kuhn–Tucker conditions）。直观理解：在最优点处，目标函数"想下降的方向"恰好被起作用的约束"挡住"了。它是拉格朗日乘子法（Lagrange multipliers）向不等式约束的推广。

这些条件告诉我们：梯度类方法本质上是在找驻点。它们只能保证找到局部最优，无法分辨图中三个谷底哪个才是最深的。

## 4. 求解方法（Solutions）

*没有免费午餐定理（No Free Lunch theorem, NFL）指出，在所有可能的问题上取平均，任何优化算法的表现都一样。一个算法在某类问题上表现好，必然在另一类问题上付出代价。所以要根据问题特征选择算法。*

| 方法类别 | 代表算法 | 需要梯度 | 结果保证 | 适用场景 |
| :--- | :--- | :---: | :--- | :--- |
| 解析法（analytical） | 令梯度为零直接求解 | 是 | 精确 | 简单问题，如最小二乘的正规方程 |
| 梯度类方法（gradient-based） | 梯度下降（gradient descent）、牛顿法（Newton's method）、拟牛顿法 BFGS | 是 | 局部最优 | 光滑问题；凸问题上即为全局最优 |
| 数学规划（mathematical programming） | 单纯形法（simplex）、内点法（interior point）、分支定界（branch and bound） | 视问题而定 | 可证明的全局最优 | LP、MILP（求解器有 Gurobi、CPLEX、HiGHS） |
| 无导数局部方法（derivative-free） | Nelder–Mead 单纯形 | 否 | 局部最优 | 低维黑箱 |
| 元启发式算法（metaheuristics） | GA、差分进化（DE）、粒子群（PSO）、模拟退火（SA）、CMA-ES | 否 | 无保证，但全局搜索能力强 | 多峰、离散、黑箱、难以建模的约束 |

实验：三个 5 维测试函数，每种方法独立运行 20 次（BFGS 每次随机选取起点），f < 0.001 计为成功

```plain
function    method     mean f     best f  success%  mean nfev
sphere      BFGS       0.0000   1.49e-16      100%         27
sphere      DE         0.0000   0.00e+00      100%      15190
sphere      GA         0.0000   3.76e-07      100%      18060
rosenbrock  BFGS       0.5896   2.33e-11       85%        530
rosenbrock  DE         0.5896   0.00e+00       85%      40932
rosenbrock  GA         1.6049   8.75e-01        0%      18060
rastrigin   BFGS      33.9279   9.95e+00        0%        136
rastrigin   DE         0.0497   0.00e+00       95%      13953
rastrigin   GA         0.0025   6.46e-04       20%      18060
```
*（nfev 为函数评估次数（number of function evaluations），是衡量优化算法计算代价的标准指标。）*

- 凸的单峰问题（Sphere）：三种方法都能成功，但 BFGS 只用了 27 次评估，GA 用了 18000 次，慢了约 700 倍。这种问题用 GA 纯属浪费。
- 多峰问题（Rastrigin）：BFGS 的成功率是 0%，平均停在 f ≈ 34 的某个局部谷底，就像图里从起点滑进最近的谷底。DE 的成功率是 95%，这正是全局方法存在的理由。
- 简单 GA 的精度弱点：在 Rastrigin 上，GA 平均已经到达 f ≈ 0.0025，说明它找到了正确的谷，但精度不够细，所以按 0.001 的标准只有 20% 算成功。在 Rosenbrock 狭长弯曲的山谷里，它更是一次都没成功。这印证了前面说的"GA 全局搜索强、局部精细搜索弱"。实际应用中常用 Memetic 算法补足：先用 GA 找到全局最优所在的山谷，再用 BFGS 从 GA 的结果出发做局部精修。

## 5. 约束处理（Constraint Handling）

梯度类和数学规划方法可以直接处理约束（如基于 KKT 条件的 SLSQP）。GA、DE 这类方法本身只会在边界框内搜索，需要额外的约束处理技术：
- 罚函数法（penalty method）：把违反约束的程度加到目标函数上，转化为无约束问题：
  $$F(\mathbf{x}) = f(\mathbf{x}) + \lambda \sum_i \max\big(0,\, g_i(\mathbf{x})\big)^2$$
  其中 λ 为罚因子（penalty factor）。
- 可行性规则（feasibility rules）：锦标赛选择中规定可行解优于不可行解（例如 Deb 规则）。
- 修复（repair）：把不可行解修正为可行解，例如越界截断（clip），或排列编码中的专用算子。

问题：min (x−2)² + (y−1)²，约束 x + y ≤ 2。无约束时的最优点 (2, 1) 违反约束，解析最优解在约束边界上，为 (1.5, 0.5)，f* = 0.5。
```plain
penalty lambda=    1: x = [1.6667 0.6667], f = 0.2222, g = +0.3333 (VIOLATED)
penalty lambda=   10: x = [1.5238 0.5238], f = 0.4535, g = +0.0476 (VIOLATED)
penalty lambda= 1000: x = [1.5002 0.5002], f = 0.4995, g = +0.0005 (VIOLATED)
SLSQP (exact, KKT-based): x = [1.5 0.5], f = 0.5000
```
罚因子太小时，算法宁可违反约束也要换取更小的 f，表面上 f 更小（0.22），实际上解根本不可行。λ 增大后解逐渐逼近边界，但二次罚函数永远只能从外侧无限逼近，严格来说始终略微违反约束。这是罚函数法的固有特性。λ 也不能无限加大，否则搜索空间会变得非常"陡峭"，难以搜索。实际应用中常用自适应罚因子，或者改用可行性规则。

这个实验同时说明了一个普遍规律：带约束问题的最优解常常落在约束边界上。约束越紧，边界附近越重要。

## 6. GIS领域的应用

**最小二乘平差（least-squares adjustment**就是一个标准的单目标优化问题：
$$\min_{\hat{\mathbf{x}}}\ \mathbf{v}^{T}\mathbf{P}\,\mathbf{v}, \qquad \mathbf{v} = \mathbf{A}\hat{\mathbf{x}} - \mathbf{l}$$

决策变量是待估参数 x̂（例如 GNSS 中的接收机坐标），目标函数是加权残差平方和，P 是权阵。它是凸的二次函数，所以令梯度为零就能直接得到**法方程（normal equations**的解析解：
$$\hat{\mathbf{x}} = (\mathbf{A}^{T}\mathbf{P}\mathbf{A})^{-1}\mathbf{A}^{T}\mathbf{P}\,\mathbf{l}$$

一些常见的GIS问题：
| 问题 | 决策变量 | 目标函数 | 推荐方法 |
| :--- | :--- | :--- | :--- |
| 地理加权回归（GWR）带宽选择 | 带宽 h | AICc 最小 | 一维搜索（黄金分割法） |
| p-中位选址（p-median） | 选哪 p 个点 | 总加权距离最小 | MILP；大规模时用 GA |
| 遥感模型参数反演 | 物理模型参数（如 PROSAIL） | 模拟光谱与观测光谱的误差最小 | 查找表或 GA / PSO（模型非线性、多峰） |
| 元胞自动机（CA）参数标定 | 转换规则权重 | 模拟与真实土地利用的 Kappa 最大 | GA（黑箱、不可导） |
| 随机森林 / SVM 超参数 | 树深、C、γ 等 | 验证集误差最小 | 网格搜索、贝叶斯优化、GA |

决策思路：
是线性问题，或可以写成 MILP？ → 用数学规划求解器（HiGHS、Gurobi），能得到可证明的全局最优。
光滑、可导，而且是凸的？ → 用梯度法或解析法，又快又能保证全局最优。
可导但是多峰？ → 多起点（multi-start） BFGS，或全局方法加局部精修。
黑箱、不可导、离散，或者约束很复杂？ → 用元启发式：连续问题优先考虑 DE 或 CMA-ES，离散 / 组合问题考虑 GA。

**无论用哪种随机算法，都要独立运行多次，报告均值、标准差和收敛曲线。单次运行的结果没有说服力**
