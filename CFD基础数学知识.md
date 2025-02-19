# 张量的表示及其运算
# N‐S方程中重要的积分公式
## 高斯公式
空间中穿过某一封闭曲面 $S$ 的净通量等于净通量的散度在 $S$ 包围的控制体 $V$ 上的体积分：

$$\oint_S \vec{\nu} \bullet \vec{n} \mathrm{d}S = \int_V \nabla \bullet \vec{\nu} \mathrm{d}V$$

其中 $\vec{\nu}$ 是流速， $\vec{n}$ 是控制体表面的外法向量， $\nabla$ 是梯度算子。用 CFD 中习惯的矢量表示:

$$\oint_S \begin{bmatrix}
u\\
v\\
w
\end{bmatrix}\bullet \vec{n} \mathrm{d}S = \int_V \begin{bmatrix}
\frac{\partial}{\partial x}&\frac{\partial}{\partial y}&\frac{\partial}{\partial z}
\end{bmatrix} \bullet \begin{bmatrix}
u\\
v\\
w
\end{bmatrix} \mathrm{d}V=\int_V \frac{\partial u}{\partial x}+\frac{\partial v}{\partial y}+\frac{\partial w}{\partial z} \mathrm{d}V$$

其中， 

$$\vec{\nu} = \begin{bmatrix}
u\\
v\\
w
\end{bmatrix}$$ 

$u,v,w$ 均是时间 $t$ 和空间坐标 $x,y,z$ 的函数。

## 莱布尼兹积分法则
在三维空间中，假设流场中某一控制体的体积 $V(t)$ 以及表面 $S(t)$ 都是时间 $t$ 的函数，即该控制体的形状随时间发生变化。设表面上任意一点变化的速度为 $\vec{\nu_s},s\in S$，设 $\phi(t,x,y,z)$ 是定义在这个控制体上的某个关于时间和空间的函数，则：

$$ \frac{\mathrm{d}}{\mathrm{d} t} \int_{V(t)}\phi\mathrm{d}V=\int_{V(t)}\frac{\partial\phi}{\partial t}\mathrm{d}V + \int_{S(t)}\phi(\vec{\nu_s}\bullet \vec{n})\mathrm{d}S$$
