
# Ch6 定积分的应用

> 元素法与面积、体积、弧长的计算

本章把第五章"分割—近似—求和—取极限"的思想浓缩成一套可操作的程序——元素法：选变量定区间，在典型小区间上写出微元 $\mathrm{d}U=f(x)\mathrm{d}x$，再积分。随后用这套程序依次算平面图形面积（直角坐标、参数方程、极坐标三种形式）、体积（绕 $x$/$y$ 轴的旋转体与平行截面已知的立体）和平面曲线弧长（直角坐标、参数方程、极坐标三种形式）。例题反复示范同一件事：先画图找交点定上下限，再选对积分变量，微元写对了积分就只是计算。本批止于弧长小结与思考题，功、水压力等物理应用未出现在图片里。

## 本节要点

- [ ] 元素法两步：①选积分变量 $x$ 并确定区间 $[a,b]$；②在典型小区间 $[x,x+\mathrm{d}x]$ 上以"匀代不匀"写出微元 $\mathrm{d}U=f(x)\mathrm{d}x$，则 $U=\int_a^b f(x)\mathrm{d}x$（第 5 页）
- [ ] 可用元素法的量须满足：与区间有关、对区间具有可加性、部分量 $\Delta U\approx f(x)\Delta x$（误差为高阶无穷小，第 4 页）
- [ ] 直角坐标面积：$A=\int_a^b[f_2(x)-f_1(x)]\mathrm{d}x$（上减下），$\mathrm{d}A=[f_2(x)-f_1(x)]\mathrm{d}x$；也可对 $y$ 积分（右减左，例 3 两法对照）
- [ ] 参数方程面积：$A=\int_{t_1}^{t_2}\psi(t)\varphi'(t)\mathrm{d}t$，换元时上下限跟着端点走（例 4 椭圆 $\pi ab$）
- [ ] 极坐标面积：$\mathrm{d}A=\frac12[\varphi(\theta)]^2\mathrm{d}\theta$，$A=\frac12\int_\alpha^\beta r^2\mathrm{d}\theta$——系数 $\frac12$ 与平方都不能丢（双纽线 $a^2$、心形线 $\frac{3\pi a^2}{2}$）
- [ ] 旋转体体积：绕 $x$ 轴 $V=\int_a^b\pi[f(x)]^2\mathrm{d}x$；绕 $y$ 轴 $V=\int_c^d\pi[\varphi(y)]^2\mathrm{d}y$；空心体用大减小（圆环体 $24\pi^2$）；柱壳法 $V=\int_a^b 2\pi x f(x)\mathrm{d}x$ 本批未讲，作补充（见第 25 页答案块）
- [ ] 平行截面面积已知：$\mathrm{d}V=A(x)\mathrm{d}x$，$V=\int_a^b A(x)\mathrm{d}x$（斜截圆柱 $\frac23R^3\tan\alpha$）
- [ ] 弧长公式三种形式：直角坐标 $s=\int_a^b\sqrt{1+y'^2}\,\mathrm{d}x$；参数方程 $s=\int_\alpha^\beta\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t$；极坐标 $s=\int_\alpha^\beta\sqrt{r^2(\theta)+r'^2(\theta)}\,\mathrm{d}\theta$；统一来源是弧微分 $\mathrm{d}s=\sqrt{(\mathrm{d}x)^2+(\mathrm{d}y)^2}$
- [ ] 易错点：面积忘"上减下"或左右不分；极坐标漏 $\frac12$；旋转体把半径写成 $f(x)$ 而忘平方；参数换元不换限；开根号丢绝对值（摆线 $\sqrt{2-2\cos t}=2\left|\sin\frac t2\right|$）；连续不保证可求长（第 44 页思考题）

## 课件幻灯片

> <span class="callout-title" data-callout="info">ℹ️ 幻灯片顺序</span>
>
> 共 48 张，分两个版本排序：
> - **有印刷页码的 42 张**按右下角橙色圆圈内的页码排序：第一节元素法与第二节面积印 1–20 连续（其中印 16 有两版：小结与手写练习"练"，后者记 16a，插在小结之后）；第三节体积另起一套编号，存 21、22、24–30、34–37（缺 23、31–33）；第四节弧长又另起一套编号，存 35–38、50–53（缺 39–49）。附件文件名与印刷页码一致，缺页处跳号（没有 23.jpg、31–33.jpg、39–49.jpg）。因体积与弧长两套编号重叠，印刷 35、36、37 各出现两次且内容不同（体积的思考题/解答/圆环体公式 vs 弧长的概念/直角坐标/例 1），不是重复截图，分别记为 35a/36a/37a（体积）与 35b/36b/37b（弧长），文件名为 35a.jpg 等。弧长节内摆线例题印 53，紧接参数方程公式（38）之后；小结（50）、思考题（51）与解答（52）收尾。
> - **无页码的 6 张**（橙圈空白）是另一版 PPT 的弧长节，按教学逻辑接在带页码弧长节全部之后：目录 → 概念 → 直角坐标 → 椭圆周长例题解答残页 → 极坐标 → 小结。因带页码版已占用印 50–53，这些无印刷页码可依，正文按顺序续记为第 54–60 页：54.jpg 目录、55.jpg 概念、56.jpg 直角坐标、58.jpg 椭圆周长解答残页、59.jpg 极坐标、60.jpg 小结，文件名为正文流水号。**去重说明**：拟编 57 的"参数方程"页源图（cover326）经哈希核对与直角坐标页（56.jpg）完全相同，属重复保存，真正的参数方程页 cover327 未拍到，故删去 57.jpg、正文从 56 跳到 58；该版参数方程公式与带页码版第 38 页一致，内容不受影响。两版是同一节的两套幻灯片，内容平行互补，先带页码版（含摆线例与思考题）后无页码版。
> - 48 张图内容互不重复（附件内无同哈希文件）。第 58 页是"椭圆周长相等"证明的解答后半页，题目页未拍到，答案块中已据解答重建题意并注明。
> - 本批含面积例 1–6、体积例 1–3 与例 5（例 4 所在页缺失）、弧长例 1 及摆线、椭圆周长例题，另有面积思考 1–2、综合题 3、体积思考题、弧长思考题与手写练习，均已配参考答案。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/1.jpg" width="560" alt="第 1 页" loading="lazy" decoding="async">

<small>第 1 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/2.jpg" width="560" alt="第 2 页" loading="lazy" decoding="async">

<small>第 2 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 引入示例（第 2 页）</span>
>
> **题目**：回顾第五章用定积分解决的三类问题：曲边梯形面积 $A=\int_a^b f(x)\mathrm{d}x$、变力沿直线做的功 $W=\int_a^b F(x)\mathrm{d}x$、已知速度求路程 $s=\int_a^b v(t)\mathrm{d}t$。说明三个公式的共同结构。
> **思路**：三式外形完全一样——都是"某个函数在区间上的定积分"，因为三个量都满足同样的三条：与区间有关、可加、局部能用"常量×长度"近似。这正是下一页要抽象出的元素法的前提。易错点：把 $s=\int_a^b v(t)\mathrm{d}t$ 当成位移公式——只有 $v(t)\ge0$ 时它才是路程，一般情形路程应为 $\int_a^b|v(t)|\mathrm{d}t$。
> ① 面积：在 $[x,x+\mathrm{d}x]$ 上窄条近似为矩形，$\mathrm{d}A=f(x)\mathrm{d}x$（高×宽）。
> ② 功：在 $[x,x+\mathrm{d}x]$ 上把变力视为常力，$\mathrm{d}W=F(x)\mathrm{d}x$（力×位移）。
> ③ 路程：在 $[t,t+\mathrm{d}t]$ 上把变速视为匀速，$\mathrm{d}s=v(t)\mathrm{d}t$（速度×时间，设 $v\ge0$）。
> **答案**：三者都是"微元 $=$ 密度函数 $\times$ 区间长度，再积分"，即 $U=\int_a^b f(x)\mathrm{d}x$ 的三个实例；元素法就是把这个共同程序一般化。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/3.jpg" width="560" alt="第 3 页" loading="lazy" decoding="async">

<small>第 3 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 公式推导（第 3 页）</span>
>
> **题目**：回顾曲边梯形求面积：由 $A=\lim\limits_{\lambda\to0}\sum\limits_{i=1}^n f(\xi_i)\Delta x_i=\int_a^b f(x)\mathrm{d}x$ 出发，说明为什么可以把"取点求和取极限"简写成"面积元素 $\mathrm{d}A=f(x)\mathrm{d}x$ 再积分"。
> **思路**：关键是任一小区间 $[x,x+\Delta x]$ 上的窄曲边梯形面积 $\Delta A$ 与矩形面积 $f(x)\Delta x$ 只差一个比 $\Delta x$ 高阶的无穷小（$f$ 连续时 $\Delta A=f(\xi)\Delta x$，$\xi$ 与 $x$ 同趋于一点）。于是求和取极限时这些误差全部消失，$\lim\sum f(x)\mathrm{d}x$ 与 $\lim\sum f(\xi_i)\Delta x_i$ 是同一个数。易错点：以为 $\Delta A\approx\mathrm{d}A$ 只是"粗略近似"——必须确认误差是 $o(\Delta x)$，否则积分结果会错（例如用弦长代替弧长可以，用水平段 $\mathrm{d}x$ 代替弧长就不行）。
> ① 分割 $[a,b]$，任取小区间 $[x,x+\Delta x]$，其上部分量 $\Delta A\approx f(x)\Delta x$，误差为 $o(\Delta x)$。
> ② 记面积元素 $\mathrm{d}A=f(x)\mathrm{d}x$，把它当作"以不变高 $f(x)$ 代变高"的矩形微元。
> ③ 求和取极限：$A=\lim\sum f(x)\mathrm{d}x=\int_a^b f(x)\mathrm{d}x$，与定积分定义一致。
> **答案**：$\mathrm{d}A=f(x)\mathrm{d}x$，$A=\int_a^b f(x)\mathrm{d}x$；"元素"合法的依据是近似误差为高阶无穷小，积分后自动清零。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/4.jpg" width="560" alt="第 4 页" loading="lazy" decoding="async">

<small>第 4 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/5.jpg" width="560" alt="第 5 页" loading="lazy" decoding="async">

<small>第 5 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 元素法步骤整理（第 5 页）</span>
>
> **题目**：写出用元素法计算量 $U$ 的步骤，并列出应用方向。
> **思路**：这页是全章的"总纲"，两步缺一不可：先定变量与区间（决定积分限），再写微元（决定被积表达式）。写微元的口诀是"匀代不匀、直代曲"：在 $[x,x+\mathrm{d}x]$ 上把变化的量冻结成常量。易错点：跳过第一步直接凑积分式，导致上下限与被积变量不匹配。
> ① 选函数 $f(x)$，确定自变量 $x$ 的变化区间 $[a,b]$。
> ② 在 $[a,b]$ 内取典型小区间 $[x,x+\mathrm{d}x]$，求部分量 $\Delta U$ 的近似值 $f(x)\mathrm{d}x$，记 $\mathrm{d}U=f(x)\mathrm{d}x$（要求 $\Delta U-\mathrm{d}U=o(\mathrm{d}x)$）。
> ③ 积分：$U=\int_a^b f(x)\mathrm{d}x$。
> **答案**：两步——定变量定区间、写微元；然后积分。应用方向：平面图形的面积、体积、平面曲线的弧长；功、水压力、引力和平均值等（后者本批未展开）。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/6.jpg" width="560" alt="第 6 页" loading="lazy" decoding="async">

<small>第 6 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/7.jpg" width="560" alt="第 7 页" loading="lazy" decoding="async">

<small>第 7 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 面积公式推导（第 7 页）</span>
>
> **题目**：推导直角坐标系下两种曲边梯形的面积公式：单曲边 $y=f(x)$ 与双曲边 $y=f_1(x)$（下）、$y=f_2(x)$（上）之间的情形。
> **思路**：都用竖直窄条作微元。单曲边时窄条高为 $f(x)$；双曲边时窄条高是"上曲线减下曲线"$f_2(x)-f_1(x)$——红色手写标注正是这个差。易错点：不判断哪条在上就相减，得到负面积；若两曲线在 $[a,b]$ 内有交点，须分段积分或加绝对值。
> ① 单曲边（$f(x)\ge0$）：$\mathrm{d}A=f(x)\mathrm{d}x$，$A=\int_a^b f(x)\mathrm{d}x$。
> ② 双曲边（$f_2(x)\ge f_1(x)$）：窄条高 $f_2(x)-f_1(x)$，$\mathrm{d}A=[f_2(x)-f_1(x)]\mathrm{d}x$。
> ③ 积分：$A=\int_a^b[f_2(x)-f_1(x)]\mathrm{d}x$；若上下关系中途交换，在交点处分段。
> **答案**：$A=\int_a^b f(x)\mathrm{d}x$ 与 $A=\int_a^b[f_2(x)-f_1(x)]\mathrm{d}x$；微元分别为 $\mathrm{d}A=f(x)\mathrm{d}x$、$\mathrm{d}A=[f_2(x)-f_1(x)]\mathrm{d}x$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/8.jpg" width="560" alt="第 8 页" loading="lazy" decoding="async">

<small>第 8 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例1（第 8 页）</span>
>
> **题目**：计算由两条抛物线 $y^2=x$ 和 $y=x^2$ 所围成的图形的面积。
> **思路**：先解交点定积分限，再判上下。联立 $y^2=x,\ y=x^2$ 得 $x^4=x$，即 $x(x^3-1)=0$，交点 $(0,0)$、$(1,1)$。在 $(0,1)$ 内 $\sqrt{x}>x^2$，故上曲线是 $y=\sqrt{x}$（$y^2=x$ 的上半支），下曲线是 $y=x^2$。易错点：把 $y^2=x$ 整个当函数用——只能取上半支 $y=\sqrt{x}$；以及漏解交点直接猜限。
> ① 交点：$\begin{cases}y^2=x\\ y=x^2\end{cases}\Rightarrow x^4=x\Rightarrow x=0,1$，交点 $(0,0),(1,1)$。
> ② 微元：$\mathrm{d}A=(\sqrt{x}-x^2)\mathrm{d}x$，$x\in[0,1]$。
> ③ $A=\int_0^1(\sqrt{x}-x^2)\mathrm{d}x=\left(\frac23x^{3/2}-\frac13x^3\right)\Big|_0^1=\frac23-\frac13=\frac13$。
> **答案**：$A=\dfrac13$。板书过程与此一致。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/9.jpg" width="560" alt="第 9 页" loading="lazy" decoding="async">

<small>第 9 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例2（第 9 页）</span>
>
> **题目**：计算由曲线 $y=x$ 和 $y=x^2$ 所围成的图形的面积。
> **思路**：与例 1 同型但更简单：$x=x^2$ 得交点 $x=0,1$；在 $(0,1)$ 内直线在上、抛物线在下。这是"上减下"的最基本练习，可与例 1 对比记忆：$\sqrt{x}$ 换成 $x$，答案从 $\frac13$ 变 $\frac16$。
> ① 交点：$x=x^2\Rightarrow x=0,1$，即 $(0,0),(1,1)$。
> ② 微元：$\mathrm{d}A=(x-x^2)\mathrm{d}x$，$x\in[0,1]$。
> ③ $A=\int_0^1(x-x^2)\mathrm{d}x=\left(\frac12x^2-\frac13x^3\right)\Big|_0^1=\frac12-\frac13=\frac16$。
> **答案**：$A=\dfrac16$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/10.jpg" width="560" alt="第 10 页" loading="lazy" decoding="async">

<small>第 10 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例3（第 10 页）</span>
>
> **题目**：计算由曲线 $y^2=2x$ 和直线 $y=x-4$ 所围成的图形的面积。
> **思路**：本题的教学点是**选对积分变量**。对 $y$ 积分：右边界恒为直线 $x=y+4$，左边界恒为抛物线 $x=\frac{y^2}{2}$，一个积分搞定；对 $x$ 积分则要在 $x=2$ 处分两段（下边界先是 $-\sqrt{2x}$ 后是 $x-4$）。交点由 $y^2=2(y+4)$ 即 $y^2-2y-8=0$ 解出 $y=-2,4$，对应 $(2,-2),(8,4)$。易错点：对 $x$ 积分忘记分段，或把左右边界写反。
> ① 交点：$\begin{cases}y^2=2x\\ y=x-4\end{cases}\Rightarrow y^2-2y-8=0\Rightarrow y=-2,4$，交点 $(2,-2),(8,4)$。
> ② 法一（对 $y$）：$\mathrm{d}A=\left[(y+4)-\frac{y^2}{2}\right]\mathrm{d}y$，$A=\int_{-2}^{4}\left(y+4-\frac{y^2}{2}\right)\mathrm{d}y=\left(\frac{y^2}{2}+4y-\frac{y^3}{6}\right)\Big|_{-2}^{4}=\left(8+16-\frac{32}{3}\right)-\left(2-8+\frac43\right)=18$。
> ③ 法二（对 $x$，紫色板书）：$A=\int_0^2[\sqrt{2x}-(-\sqrt{2x})]\mathrm{d}x+\int_2^8[\sqrt{2x}-(x-4)]\mathrm{d}x=\frac{16}{3}+\frac{38}{3}=18$，两法一致。
> **答案**：$A=18$。对 $y$ 积分一步到位，印证第 16 页小结"恰当选择积分变量有助于简化运算"。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/11.jpg" width="560" alt="第 11 页" loading="lazy" decoding="async">

<small>第 11 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 参数方程面积公式推导（第 11 页）</span>
>
> **题目**：曲边梯形的曲边由参数方程 $x=\varphi(t),\ y=\psi(t)$ 给出，推导 $A=\int_{t_1}^{t_2}\psi(t)\varphi'(t)\mathrm{d}t$，并说明上下限如何确定。
> **思路**：本质是对 $A=\int_a^b y\,\mathrm{d}x$ 做定积分换元：$y=\psi(t)$，$\mathrm{d}x=\varphi'(t)\mathrm{d}t$，同时把 $x$ 的限 $a,b$ 换成对应的参数值。**限随端点走**：$t_1$ 对应 $x=a$、$t_2$ 对应 $x=b$，不要求 $t_1<t_2$（右上角蓝色小表 $x:a\to b$、$t:\alpha\to\beta$ 说的就是这件事）。易错点：换了被积式却留着 $x$ 的上下限；或强行把小参数放下面导致符号错。
> ① 起点：$A=\int_a^b y\,\mathrm{d}x$（曲边在 $x$ 轴上方）。
> ② 代入 $x=\varphi(t)$：$y=\psi(t)$，$\mathrm{d}x=\varphi'(t)\mathrm{d}t$；$x=a$ 时 $t=t_1$，$x=b$ 时 $t=t_2$。
> ③ 得 $A=\int_{t_1}^{t_2}\psi(t)\varphi'(t)\mathrm{d}t$，条件：$\varphi$ 在 $[t_1,t_2]$（或 $[t_2,t_1]$）上有连续导数，$\psi$ 连续。
> **答案**：$A=\int_{t_1}^{t_2}\psi(t)\varphi'(t)\mathrm{d}t$，其中 $t_1,t_2$ 是对应曲线起点（$x=a$）与终点（$x=b$）的参数值，次序由端点对应关系决定。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/12.jpg" width="560" alt="第 12 页" loading="lazy" decoding="async">

<small>第 12 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例4（第 12 页）</span>
>
> **题目**：求椭圆 $\dfrac{x^2}{a^2}+\dfrac{y^2}{b^2}=1$ 的面积。
> **思路**：利用对称性只算第一象限再乘 4。第一象限弧用参数方程 $x=a\cos t,\ y=b\sin t$；关键在换限：$x=0$ 对应 $t=\frac\pi2$，$x=a$ 对应 $t=0$——参数是**从大到小**走的，$\mathrm{d}x=-a\sin t\,\mathrm{d}t$ 自带的负号恰好把颠倒的上下限翻正。易错点：想当然写 $\int_0^{\pi/2}$ 又不带负号，得出负面积。
> ① 对称性：$A=4\int_0^a y\,\mathrm{d}x$，其中 $y=b\sqrt{1-\frac{x^2}{a^2}}$。
> ② 换元 $x=a\cos t$：$x:0\to a$ 对应 $t:\frac\pi2\to0$，$\mathrm{d}x=-a\sin t\,\mathrm{d}t$，故 $A=4\int_{\pi/2}^{0}b\sin t\cdot(-a\sin t)\mathrm{d}t=4ab\int_0^{\pi/2}\sin^2t\,\mathrm{d}t$。
> ③ 降幂 $\sin^2t=\frac{1-\cos2t}{2}$：$A=4ab\left(\frac t2-\frac{\sin2t}{4}\right)\Big|_0^{\pi/2}=4ab\cdot\frac\pi4=\pi ab$。
> **答案**：$A=\pi ab$（$a=b=R$ 时退化为圆面积 $\pi R^2$，可作检验）。板书右侧的对应表 $x:0\to a$、$t:\frac\pi2\to0$ 正是换限依据。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/13.jpg" width="560" alt="第 13 页" loading="lazy" decoding="async">

<small>第 13 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 极坐标面积公式推导（第 13 页）</span>
>
> **题目**：设曲边扇形由 $r=\varphi(\theta)$ 及射线 $\theta=\alpha,\theta=\beta$ 围成（$\varphi$ 连续且 $\ge0$），推导面积元素 $\mathrm{d}A=\frac12[\varphi(\theta)]^2\mathrm{d}\theta$ 与 $A=\int_\alpha^\beta\frac12[\varphi(\theta)]^2\mathrm{d}\theta$。
> **思路**：微元不再是矩形而是**小圆扇形**：角 $[\theta,\theta+\mathrm{d}\theta]$ 内把变半径冻结为 $r=\varphi(\theta)$，半径 $r$、圆心角 $\mathrm{d}\theta$ 的圆扇形面积是 $\frac12r^2\mathrm{d}\theta$（整圆 $\pi r^2$ 按角度比例 $\frac{\mathrm{d}\theta}{2\pi}$ 分摊）。易错点：漏 $\frac12$、或把 $r$ 忘平方——这是极坐标面积最高频的两个错误，幻灯片特意画星号强调。
> ① 取角微元 $[\theta,\theta+\mathrm{d}\theta]$，其上小曲边扇形近似为圆扇形。
> ② 圆扇形面积 $=\frac12r^2\cdot\mathrm{d}\theta$，故 $\mathrm{d}A=\frac12[\varphi(\theta)]^2\mathrm{d}\theta$。
> ③ 积分：$A=\frac12\int_\alpha^\beta[\varphi(\theta)]^2\mathrm{d}\theta$。
> **答案**：$A=\dfrac12\displaystyle\int_\alpha^\beta r^2(\theta)\,\mathrm{d}\theta$。右上角红字是极直互化备查：$x=r\cos\theta,\ y=r\sin\theta$；$r=\sqrt{x^2+y^2},\ \theta=\arctan\frac yx$（按象限修正）。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/14.jpg" width="560" alt="第 14 页" loading="lazy" decoding="async">

<small>第 14 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例5（第 14 页）</span>
>
> **题目**：求双纽线 $\rho^2=a^2\cos2\theta$ 所围平面图形的面积。
> **思路**：先定 $\theta$ 的范围：需 $\cos2\theta\ge0$，右叶对应 $\theta\in[-\frac\pi4,\frac\pi4]$，左叶对称。图形关于两轴都对称，故算第一象限的四分之一（$\theta\in[0,\frac\pi4]$）再乘 4。妙处：$\rho^2$ 已直接给出，代入 $\frac12\rho^2$ 不必开方。易错点：把 $\theta$ 取到 $[0,2\pi]$——$\cos2\theta<0$ 的区段根本没有曲线。
> ① 范围：$\cos2\theta\ge0\Rightarrow$ 右叶 $\theta\in[-\frac\pi4,\frac\pi4]$；由对称性 $A=4\cdot\frac12\int_0^{\pi/4}\rho^2\mathrm{d}\theta$。
> ② 代入：$A=4\int_0^{\pi/4}\frac12a^2\cos2\theta\,\mathrm{d}\theta=2a^2\int_0^{\pi/4}\cos2\theta\,\mathrm{d}\theta$。
> ③ $=2a^2\cdot\frac{\sin2\theta}{2}\Big|_0^{\pi/4}=a^2\sin2\theta\Big|_0^{\pi/4}=a^2$。
> **答案**：$A=a^2$。板书中间行 $a^2\sin2\theta\big|_0^{\pi/4}$ 与此一致。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/15.jpg" width="560" alt="第 15 页" loading="lazy" decoding="async">

<small>第 15 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例6（第 15 页）</span>
>
> **题目**：求心形线 $r=a(1+\cos\theta)$ 所围平面图形的面积（$a>0$）。
> **思路**：心形线关于极轴对称，$\theta$ 从 $0$ 到 $\pi$ 描出上半个，乘 2 即全图；$\theta$ 走完 $[0,2\pi]$ 恰好一圈，切勿再乘 2。展开 $(1+\cos\theta)^2$ 后用降幂公式 $\cos^2\theta=\frac{1+\cos2\theta}{2}$。易错点：忘记平方展开的交叉项 $2\cos\theta$；或对称倍数用错。
> ① 对称性：$A=2\cdot\frac12\int_0^\pi a^2(1+\cos\theta)^2\mathrm{d}\theta=a^2\int_0^\pi(1+\cos\theta)^2\mathrm{d}\theta$。
> ② 展开降幂：$(1+\cos\theta)^2=1+2\cos\theta+\frac{1+\cos2\theta}{2}=\frac32+2\cos\theta+\frac{\cos2\theta}{2}$。
> ③ 积分：$A=a^2\left(\frac32\theta+2\sin\theta+\frac14\sin2\theta\right)\Big|_0^\pi=a^2\cdot\frac{3\pi}{2}$。
> **答案**：$A=\dfrac{3\pi a^2}{2}$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/16.jpg" width="560" alt="第 16 页" loading="lazy" decoding="async">

<small>第 16 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/16a.jpg" width="560" alt="课件图 16a" loading="lazy" decoding="async">

<small>第 16a 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 手写练习（第 16a 页）</span>
>
> **题目**：（练）求由 $y=\dfrac1x$、$y=x$、$x=2$ 所围平面图形的面积。
> **思路**：三线两两相交：$y=x$ 与 $y=\frac1x$ 交于 $x=1$（取第一象限），$x=2$ 是右边界。在 $[1,2]$ 上 $x>\frac1x$，直线在上、双曲线在下，一个竖直窄条通吃。易错点：把下限误取 $0$——$x<1$ 时上下关系反转且 $\frac1x$ 在 $0$ 处发散，区域根本不从 $0$ 开始。
> ① 交点：$x=\frac1x\Rightarrow x=1$（$x>0$），交点 $(1,1)$；右界 $x=2$。
> ② 微元：$\mathrm{d}A=\left(x-\frac1x\right)\mathrm{d}x$，$x\in[1,2]$。
> ③ $A=\int_1^2\left(x-\frac1x\right)\mathrm{d}x=\left(\frac12x^2-\ln x\right)\Big|_1^2=(2-\ln2)-\frac12=\frac32-\ln2$。
> **答案**：$A=\dfrac32-\ln2\approx0.807$。此页为另一版本 PPT 的手写补充（印刷页码同为 16，但内容是练习而非小结），按内容归入面积部分。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/17.jpg" width="560" alt="第 17 页" loading="lazy" decoding="async">

<small>第 17 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考1（第 17 页）</span>
>
> **题目**：曲线 $y=|\ln x|$ 与直线 $x=\dfrac1e$、$x=e$ 及 $y=0$ 所围区域的面积 $S=$（ ）。（A）$2\left(1-\frac1e\right)$；（B）$e-\frac1e$；（C）$e+\frac1e$；（D）$\frac1e+1$。
> **思路**：绝对值在 $x=1$ 处折转：$x<1$ 时 $|\ln x|=-\ln x$，$x>1$ 时 $=\ln x$，必须以 $1$ 为界分两段积分。原函数 $\int\ln x\,\mathrm{d}x=x\ln x-x+C$（分部积分）。易错点：不分段直接把 $|\ln x|$ 当 $\ln x$ 积，负半段面积被抵消。
> ① 分段：$S=\int_{1/e}^{1}(-\ln x)\mathrm{d}x+\int_1^e\ln x\,\mathrm{d}x$。
> ② 前段：$-[x\ln x-x]_{1/e}^{1}=-\big[(0-1)-(-\frac1e-\frac1e)\big]=1-\frac2e$；后段：$[x\ln x-x]_1^e=(e-e)-(0-1)=1$。
> ③ 相加：$S=2-\frac2e=2\left(1-\frac1e\right)$。
> **答案**：选 **A**，$S=2\left(1-\dfrac1e\right)$。幻灯片括号内预填的 A 正确。

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考2（第 17 页）</span>
>
> **题目**：曲线 $r=\sqrt2\sin\theta$ 与 $r^2=\cos2\theta$ 所围图形公共部分的面积 $S=$（ ）。（A）$\frac\pi{12}+\frac{1-\sqrt3}{2}$；（B）$\frac\pi{24}+\frac{\sqrt3-1}{4}$；（C）$\frac\pi{12}+\frac{\sqrt3-1}{2}$；（D）$\frac\pi6+\frac{1-\sqrt3}{2}$。
> **思路**：$r=\sqrt2\sin\theta$ 是圆心 $(0,\frac{\sqrt2}{2})$、半径 $\frac{\sqrt2}{2}$ 的圆（上半平面）；双纽线右叶在 $\theta\in[0,\frac\pi4]$。先解交点：$2\sin^2\theta=\cos2\theta=1-2\sin^2\theta\Rightarrow\sin^2\theta=\frac14\Rightarrow\theta=\frac\pi6$。比较大小：$\theta<\frac\pi6$ 时圆在内（$\sqrt2\sin\theta$ 小），$\theta>\frac\pi6$ 时双纽线在内，故公共部分边界要**分段取小者**；再由 $y$ 轴对称乘 2。易错点：不分段只用一条曲线积分。
> ① 交点角 $\theta=\frac\pi6$；第一象限公共部分 $=\frac12\int_0^{\pi/6}2\sin^2\theta\,\mathrm{d}\theta+\frac12\int_{\pi/6}^{\pi/4}\cos2\theta\,\mathrm{d}\theta$。
> ② 前项 $=\int_0^{\pi/6}\frac{1-\cos2\theta}{2}\mathrm{d}\theta=\frac\pi{12}-\frac{\sqrt3}{8}$；后项 $=\frac{\sin2\theta}{4}\Big|_{\pi/6}^{\pi/4}=\frac14-\frac{\sqrt3}{8}$。
> ③ 第一象限合计 $\frac\pi{12}+\frac14-\frac{\sqrt3}{4}$；乘 2：$S=\frac\pi6+\frac{1-\sqrt3}{2}$。
> **答案**：选 **D**，$S=\dfrac\pi6+\dfrac{1-\sqrt3}{2}\approx0.158$。预填的 D 正确。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/18.jpg" width="560" alt="第 18 页" loading="lazy" decoding="async">

<small>第 18 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 综合题3（第 18 页）</span>
>
> **题目**：设曲线 $y=f(x)$ 过原点及点 $(2,3)$，且 $f(x)$ 为单调函数并具有连续导数。在曲线上任取一点作两坐标轴的平行线，其中一条平行线与 $x$ 轴和曲线围成的面积是另一条平行线与 $y$ 轴和曲线围成的面积的两倍，求曲线方程。
> **思路**：把几何条件翻译成变限积分方程再求导化成微分方程——这是定积分与微分方程的第一次握手。设动点 $(x,y)$，曲线下方面积 $S_2=\int_0^x f(t)\mathrm{d}t$，矩形剩余部分 $S_1=xy-S_2$；条件 $S_2=2S_1$。易错点：把"两倍"的方向弄反（$S_1=2S_2$ 会得到另一条曲线 $y^2\propto x^4$，过 $(2,3)$ 后不满足题设配比）；以及对变限积分求导时漏掉 $y$ 是 $x$ 的函数。完整求解见第 19–20 页。
> ① 设 $S_2=\int_0^x f(t)\mathrm{d}t$（曲边梯形），$S_1=xy-S_2$（矩形减曲边梯形）。
> ② 条件 $S_2=2S_1\Rightarrow\int_0^x f=2\left(xy-\int_0^x f\right)\Rightarrow3\int_0^x f(t)\mathrm{d}t=2xy$。
> ③ 两边对 $x$ 求导：$3f(x)=2y+2xy'$，即 $3y=2y+2xy'\Rightarrow2xy'=y$。
> **答案**：化为微分方程 $2xy'=y$，解得 $y^2=cx$；代入 $(2,3)$ 得 $c=\frac92$，由单调性取正支 $y=\frac32\sqrt{2x}$（详细步骤见第 20 页答案块）。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/19.jpg" width="560" alt="第 19 页" loading="lazy" decoding="async">

<small>第 19 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 综合题3 解答核对（第 19 页）</span>
>
> **题目**：核对幻灯片建立方程的过程：$S_2=2S_1$，$S_2=\int_0^x f(x)\mathrm{d}x$，$S_1=xy-S_2$，推出 $3\int_0^x f(x)\mathrm{d}x=2xy$。
> **思路**：图中粉色区域是 $S_1$（$y$ 轴、水平线与曲线之间），青色区域是 $S_2$（曲线下方），两块拼成矩形 $xy$，所以 $S_1=xy-S_2$ 无误。唯一要挑剔的是记号：$\int_0^x f(x)\mathrm{d}x$ 中积分变量与上限同名，规范写法应为 $\int_0^x f(t)\mathrm{d}t$——不影响结果，但求导时容易把自己绕晕。
> ① $S_2=\int_0^x f(t)\mathrm{d}t$，$S_1=xy-\int_0^x f(t)\mathrm{d}t$。
> ② $S_2=2S_1\Rightarrow\int_0^x f=2xy-2\int_0^x f$。
> ③ 移项：$3\int_0^x f(t)\mathrm{d}t=2xy$，两边对 $x$ 求导（下一页继续）。
> **答案**：方程 $3\int_0^x f(t)\mathrm{d}t=2xy$ 成立；建议把被积变量改写作 $t$ 以区别于上限 $x$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/20.jpg" width="560" alt="第 20 页" loading="lazy" decoding="async">

<small>第 20 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 综合题3 解答续（第 20 页）</span>
>
> **题目**：由 $3f(x)=2y+2xy'$ 解出曲线方程，并用过点 $(2,3)$ 与单调性定常数、定分支。
> **思路**：$3y=2y+2xy'$ 化简为 $2xy'=y$，是可分离变量方程。分离后积分出现 $\ln|y|=\frac12\ln|x|+C_1$，整理成 $y^2=cx$ 最干净（避免讨论正负号）。最后**必须用单调性舍去负支**：$y=-\frac32\sqrt{2x}$ 也过 $(2,-3)$？不——它过 $(2,-3)$ 不过 $(2,3)$，真正的原因是 $y^2=\frac92x$ 有两支，过 $(2,3)$ 的只能取正支，且正支单调增满足题设。
> ① $2x\frac{\mathrm{d}y}{\mathrm{d}x}=y\Rightarrow\frac{2\,\mathrm{d}y}{y}=\frac{\mathrm{d}x}{x}\Rightarrow2\ln|y|=\ln|x|+C_1\Rightarrow y^2=cx$。
> ② 代入 $(2,3)$：$9=2c\Rightarrow c=\frac92$，故 $y^2=\frac92x$。
> ③ 过 $(2,3)$ 取正支：$y=\sqrt{\frac92x}=\frac{3}{\sqrt2}\sqrt{x}=\frac32\sqrt{2x}$，在 $x\ge0$ 上单调增，符合全部条件。
> **答案**：所求曲线为 $y=\dfrac32\sqrt{2x}$（即 $y^2=\dfrac92x$ 的上支）。幻灯片结论正确。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/21.jpg" width="560" alt="第 21 页" loading="lazy" decoding="async">

<small>第 21 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/22.jpg" width="560" alt="第 22 页" loading="lazy" decoding="async">

<small>第 22 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/24.jpg" width="560" alt="第 24 页" loading="lazy" decoding="async">

<small>第 24 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 绕 x 轴旋转体体积公式推导（第 24 页）</span>
>
> **题目**：连续曲线 $y=f(x)$、直线 $x=a,x=b$ 及 $x$ 轴围成的曲边梯形绕 $x$ 轴旋转一周，推导体积公式。
> **思路**：微元是**薄圆盘**而不是薄壳：小区间 $[x,x+\mathrm{d}x]$ 上的窄条绕 $x$ 轴转出半径 $|f(x)|$、厚 $\mathrm{d}x$ 的圆柱片，$\mathrm{d}V=\pi[f(x)]^2\mathrm{d}x$。易错点：把半径写成 $f(x)$ 忘了平方（体积量纲是长度立方，$\pi r^2 h$）；以及绕哪个轴就用哪个轴垂直方向的坐标作半径——绕 $x$ 轴半径是 $y$。
> ① 取积分变量 $x\in[a,b]$，任取 $[x,x+\mathrm{d}x]$。
> ② 窄条绕 $x$ 轴旋转成薄片，近似为圆柱：底半径 $|f(x)|$、高 $\mathrm{d}x$，$\mathrm{d}V=\pi[f(x)]^2\mathrm{d}x$。
> ③ $V=\int_a^b\pi[f(x)]^2\mathrm{d}x$。
> **答案**：$V=\pi\displaystyle\int_a^b[f(x)]^2\mathrm{d}x$。本页缺前一页（印刷第 23 页，源目录未截到），公式推导本身完整。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/25.jpg" width="560" alt="第 25 页" loading="lazy" decoding="async">

<small>第 25 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例1（第 25 页）</span>
>
> **题目**：由曲线 $y=x^2$、直线 $x=2$ 及 $x$ 轴围成图形，分别求绕 $x$ 轴和绕 $y$ 轴旋转所成旋转体的体积。
> **思路**：绕 $x$ 轴是实心圆盘直接套公式。绕 $y$ 轴时区域**不贴着** $y$ 轴（左边界是曲线 $x=\sqrt{y}$，右边界是 $x=2$），转出的是空心体：每个高度 $y$ 处截面是外半径 $2$、内半径 $\sqrt{y}$ 的圆环，用"大圆柱减内腔"。易错点：绕 $y$ 轴仍拿 $y=x^2$ 当半径平方积分——那算的是曲线左侧区域，不是本题区域。
> ① 绕 $x$ 轴：$\mathrm{d}V=\pi(x^2)^2\mathrm{d}x$，$V_x=\int_0^2\pi x^4\mathrm{d}x=\frac\pi5x^5\Big|_0^2=\frac{32\pi}{5}$。
> ② 绕 $y$ 轴：$y$ 从 $0$ 到 $4$，外半径 $2$、内半径 $x=\sqrt{y}$，$V_y=\pi\cdot2^2\cdot4-\int_0^4\pi(\sqrt{y})^2\mathrm{d}y=16\pi-\pi\frac{y^2}{2}\Big|_0^4=16\pi-8\pi=8\pi$。
> ③ 补充·柱壳法核对：把区域切成竖直细条，每条绕 $y$ 轴转成半径 $x$、高 $x^2$、厚 $\mathrm{d}x$ 的薄柱壳，$\mathrm{d}V=2\pi x\cdot x^2\mathrm{d}x$，$V_y=\int_0^2 2\pi x^3\mathrm{d}x=2\pi\cdot\frac{x^4}{4}\Big|_0^2=8\pi$，一致。柱壳法本批幻灯片未讲，作为补充记住 $V=2\pi\int_a^b x f(x)\mathrm{d}x$。
> **答案**：$V_x=\dfrac{32\pi}{5}$，$V_y=8\pi$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/26.jpg" width="560" alt="第 26 页" loading="lazy" decoding="async">

<small>第 26 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例2（第 26 页）</span>
>
> **题目**：求由 $y=\ln x$、$x=2$ 及 $x$ 轴所围图形绕 $x$ 轴旋转构成旋转体的体积。
> **思路**：$\ln x$ 与 $x$ 轴交于 $x=1$，故积分区间 $[1,2]$，$V=\pi\int_1^2\ln^2x\,\mathrm{d}x$。$\ln^2x$ 没有现成原函数，用两次分部积分：先把 $\ln^2x$ 降成 $\ln x$，再把 $\ln x$ 降成常数。易错点：下限误取 $0$（$\ln x$ 在 $(0,1)$ 为负且发散）；分部时 $\mathrm{d}(\ln^2x)=\frac{2\ln x}{x}\mathrm{d}x$ 的系数 2 丢失。
> ① $V=\pi\int_1^2\ln^2x\,\mathrm{d}x=\pi\left[x\ln^2x\right]_1^2-\pi\int_1^2 x\cdot\frac{2\ln x}{x}\mathrm{d}x=2\pi\ln^22-2\pi\int_1^2\ln x\,\mathrm{d}x$。
> ② $\int_1^2\ln x\,\mathrm{d}x=[x\ln x]_1^2-\int_1^2\mathrm{d}x=2\ln2-1$。
> ③ 代回：$V=2\pi\ln^22-2\pi(2\ln2-1)=2\pi\ln^22-4\pi\ln2+2\pi=2\pi(\ln2-1)^2$。
> **答案**：$V=2\pi\ln^22-4\pi\ln2+2\pi=2\pi(1-\ln2)^2\approx0.592$。板书最后一行与此一致；写成完全平方 $2\pi(\ln2-1)^2$ 便于看出体积为正。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/27.jpg" width="560" alt="第 27 页" loading="lazy" decoding="async">

<small>第 27 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 绕 y 轴旋转体体积公式（第 27 页）</span>
>
> **题目**：连续曲线 $x=\varphi(y)$、直线 $y=c,y=d$ 及 $y$ 轴围成的曲边梯形绕 $y$ 轴旋转一周，写出体积公式。
> **思路**：与第 24 页完全对偶：把 $x,y$ 互换、横切片改竖切片。微元是半径 $|\varphi(y)|$、厚 $\mathrm{d}y$ 的水平圆盘。易错点：曲线给的是 $y=f(x)$ 形式时须先反解 $x=\varphi(y)$，并把 $x$ 的区间换算成 $y$ 的区间 $[c,d]$。
> ① 取积分变量 $y\in[c,d]$，任取 $[y,y+\mathrm{d}y]$。
> ② 水平窄条绕 $y$ 轴转成圆盘：$\mathrm{d}V=\pi[\varphi(y)]^2\mathrm{d}y$。
> ③ $V=\int_c^d\pi[\varphi(y)]^2\mathrm{d}y$。
> **答案**：$V=\pi\displaystyle\int_c^d[\varphi(y)]^2\mathrm{d}y$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/28.jpg" width="560" alt="第 28 页" loading="lazy" decoding="async">

<small>第 28 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例3（第 28 页）</span>
>
> **题目**：求由 $x^2+(y-3)^2=4$ 绕 $x$ 轴旋转一周所成圆环体的体积。
> **思路**：圆心 $(0,3)$、半径 2 的圆整体在 $x$ 轴上方（最低点 $y=1$），绕 $x$ 轴转出甜甜圈。每个 $x$ 处截面是圆环：外半径为上圆周 $y=3+\sqrt{4-x^2}$，内半径为下圆周 $y=3-\sqrt{4-x^2}$，体积微元 $\mathrm{d}V=\pi[(3+\sqrt{4-x^2})^2-(3-\sqrt{4-x^2})^2]\mathrm{d}x$。平方差展开后只剩交叉项 $12\sqrt{4-x^2}$，而 $\int_{-2}^2\sqrt{4-x^2}\mathrm{d}x$ 是半圆面积 $2\pi$，不必真算三角代换。易错点：只积上半圆忘减内腔。
> ① 解出 $y=3\pm\sqrt{4-x^2}$，$x\in[-2,2]$；$\mathrm{d}V=\pi\left[(3+\sqrt{4-x^2})^2-(3-\sqrt{4-x^2})^2\right]\mathrm{d}x=12\pi\sqrt{4-x^2}\,\mathrm{d}x$。
> ② $V=12\pi\int_{-2}^{2}\sqrt{4-x^2}\,\mathrm{d}x$；由几何意义 $\int_{-2}^2\sqrt{4-x^2}\mathrm{d}x=\frac12\pi\cdot2^2=2\pi$。
> ③ $V=12\pi\cdot2\pi=24\pi^2$。核对（帕普斯定理）：$V=2\pi\bar{y}\cdot A=2\pi\cdot3\cdot4\pi=24\pi^2$，一致。
> **答案**：$V=24\pi^2$。板书的 $12\pi\cdot\frac12\pi\cdot2^2$ 正是"半圆面积"这一步。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/29.jpg" width="560" alt="第 29 页" loading="lazy" decoding="async">

<small>第 29 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 平行截面体积公式推导（第 29 页）</span>
>
> **题目**：立体夹在 $x=a$ 与 $x=b$ 之间，过点 $x$ 且垂直于 $x$ 轴的截面面积 $A(x)$ 为已知连续函数，推导体积公式。
> **思路**：这是元素法最直接的形态：薄片体积 $\approx$ 截面积 $\times$ 厚度。不要求立体是旋转体，只要能写出 $A(x)$。易错点：截面必须**垂直于积分变量的轴**；若截面倾斜，$A(x)\mathrm{d}x$ 不是该薄片的体积。
> ① 取 $[x,x+\mathrm{d}x]$，其间薄片近似为柱体：底面积 $A(x)$、高 $\mathrm{d}x$。
> ② $\mathrm{d}V=A(x)\mathrm{d}x$。
> ③ $V=\int_a^b A(x)\mathrm{d}x$。
> **答案**：$V=\displaystyle\int_a^b A(x)\mathrm{d}x$；旋转体公式是它取 $A(x)=\pi f^2(x)$ 的特例。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/30.jpg" width="560" alt="第 30 页" loading="lazy" decoding="async">

<small>第 30 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例5（第 30 页）</span>
>
> **题目**：一平面经过半径为 $R$ 的圆柱体的底圆中心，并与底面交成角 $\alpha$，计算这平面截圆柱体所得立体的体积。
> **思路**：建系让底圆为 $x^2+y^2=R^2$、斜面过 $y$ 轴（直径）且向 $y>0$ 侧抬起。垂直于 $x$ 轴切：截面是直角三角形，底边为半弦长 $\sqrt{R^2-x^2}$，高为底边乘 $\tan\alpha$（斜面的坡度），故 $A(x)=\frac12(R^2-x^2)\tan\alpha$。易错点：把截面当成矩形或整弦（底边应是**半**弦 $\sqrt{R^2-x^2}$，因为斜面只在直径一侧高于底面）；以及积分限误取 $[0,R]$ 忘乘 2。
> ① 截面：底 $\sqrt{R^2-x^2}$、高 $\sqrt{R^2-x^2}\tan\alpha$ 的直角三角形，$A(x)=\frac12\sqrt{R^2-x^2}\cdot\sqrt{R^2-x^2}\tan\alpha=\frac12(R^2-x^2)\tan\alpha$。
> ② $V=\int_{-R}^{R}\frac12(R^2-x^2)\tan\alpha\,\mathrm{d}x=\tan\alpha\int_0^R(R^2-x^2)\mathrm{d}x$（偶函数）。
> ③ $=\tan\alpha\left(R^3-\frac{R^3}{3}\right)=\frac23R^3\tan\alpha$。
> **答案**：$V=\dfrac23R^3\tan\alpha$。注：体积节例题编号从例 3 跳到例 5，例 4 所在页（印刷 31–33）未截到。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/34.jpg" width="560" alt="第 34 页" loading="lazy" decoding="async">

<small>第 34 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/35a.jpg" width="560" alt="课件图 35a" loading="lazy" decoding="async">

<small>第 35a 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考题（第 35a 页）</span>
>
> **题目**：求曲线 $xy=4$、$y\ge1$、$x>0$ 所围成的图形绕 $y$ 轴旋转构成旋转体的体积。
> **思路**：区域是双曲线 $x=\frac4y$ 左侧、$y=1$ 上方、贴 $y$ 轴的无界区域，绕 $y$ 轴转出"喇叭形"无限长立体。对 $y$ 积分最顺：半径 $x=\frac4y$，$y$ 从 $1$ 到 $+\infty$——这是一个反常积分，收敛与否要算极限。易错点：看到无穷区间就断言体积无穷（对比：同样区域绕 $x$ 轴的体积也有限，但其侧面积无穷，即" Gabriel 号角"现象）；以及忘记 $y=1$ 对应交点 $x=4$。完整计算见第 36a 页。
> ① 交点：$xy=4$ 与 $y=1$ 交于 $(4,1)$；区域 $0<x\le\frac4y$，$y\ge1$。
> ② 圆盘微元：$\mathrm{d}V=\pi x^2\mathrm{d}y=\pi\frac{16}{y^2}\mathrm{d}y$。
> ③ $V=\pi\int_1^{+\infty}\frac{16}{y^2}\mathrm{d}y$，按反常积分取极限计算。
> **答案**：$V=16\pi$（有限！详见第 36a 页答案块）。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/36a.jpg" width="560" alt="课件图 36a" loading="lazy" decoding="async">

<small>第 36a 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考题解答核对（第 36a 页）</span>
>
> **题目**：核对 $V_y=\pi\int_1^{+\infty}x^2\mathrm{d}y=\pi\int_1^{+\infty}\frac{16}{y^2}\mathrm{d}y=16\pi$ 的计算。
> **思路**：反常积分按定义写成极限：$\int_1^{+\infty}y^{-2}\mathrm{d}y=\lim\limits_{b\to+\infty}\left[-\frac1y\right]_1^b=\lim\limits_{b\to+\infty}\left(1-\frac1b\right)=1$。$p=2>1$ 保证收敛。板书写 $\pi\left[-\frac{16}{y}\right]_1^{+\infty}$ 是把极限记号省了，值没错。
> ① $x=\frac4y\Rightarrow x^2=\frac{16}{y^2}$。
> ② $V=\pi\lim\limits_{b\to+\infty}\int_1^b\frac{16}{y^2}\mathrm{d}y=\pi\lim\limits_{b\to+\infty}\left(16-\frac{16}{b}\right)=16\pi$。
> ③ 收敛依据：$\int_1^{+\infty}\frac{\mathrm{d}y}{y^p}$ 当 $p>1$ 收敛，此处 $p=2$。
> **答案**：$V=16\pi$，幻灯片计算正确。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/37a.jpg" width="560" alt="课件图 37a" loading="lazy" decoding="async">

<small>第 37a 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 圆环体一般公式（第 37a 页）</span>
>
> **题目**：核对一般圆环体体积 $V=\pi\int_{-r}^{r}\left[(h+\sqrt{r^2-x^2})^2-(h-\sqrt{r^2-x^2})^2\right]\mathrm{d}x=2\pi^2r^2h$（圆 $x^2+(y-h)^2=r^2$，$h>r$，绕 $x$ 轴）。
> **思路**：这是第 28 页例 3 的一般化：圆心高 $h$、圆半径 $r$。平方差只剩 $4h\sqrt{r^2-x^2}$，再用半圆面积 $\frac{\pi r^2}{2}$ 收尾。结果 $2\pi^2r^2h=(2\pi h)(\pi r^2)$ 恰是"形心走过的圆周长 × 圆面积"，即帕普斯定理，可当公式记。本页题干在前一印刷页（33 附近）未截到，但解答自足。
> ① $(h+\sqrt{r^2-x^2})^2-(h-\sqrt{r^2-x^2})^2=4h\sqrt{r^2-x^2}$。
> ② $V=4h\pi\int_{-r}^{r}\sqrt{r^2-x^2}\mathrm{d}x=8h\pi\int_0^r\sqrt{r^2-x^2}\mathrm{d}x=8h\pi\cdot\frac{\pi r^2}{4}$。
> ③ $V=2\pi^2r^2h$；取 $h=3,r=2$ 得 $24\pi^2$，回到例 3。
> **答案**：$V=2\pi^2r^2h$，推导正确；条件 $h>r$ 保证圆不与旋转轴相交（否则内外半径表达式失效）。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/35b.jpg" width="560" alt="课件图 35b" loading="lazy" decoding="async">

<small>第 35b 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 弧长概念与弧微分（第 35b 页）</span>
>
> **题目**：叙述平面曲线弧长的定义（内接折线极限），并写出红笔补充的参数弧微分 $\mathrm{d}s=\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t$ 的来历。
> **思路**：弧长定义为内接折线长 $\sum|M_{i-1}M_i|$ 在分点加密、每段缩向一点时的极限——与面积用矩形逼近同一思想，只是逼近工具换成弦。弦长由勾股定理 $\sqrt{(\Delta x)^2+(\Delta y)^2}$ 给出，取极限即弧微分 $\mathrm{d}s=\sqrt{(\mathrm{d}x)^2+(\mathrm{d}y)^2}$。易错点：以为任何连续曲线都可求长——极限可能不存在（见第 43 页思考题）。
> ① 定义：$s=\lim\sum\limits_{i=1}^n|M_{i-1}M_i|$（极限存在时称弧可求长）。
> ② 弦长 $\to$ 微分：$\mathrm{d}s=\sqrt{(\mathrm{d}x)^2+(\mathrm{d}y)^2}$。
> ③ 参数化 $x=\varphi(t),y=\psi(t)$：$\mathrm{d}x=\varphi'\mathrm{d}t,\ \mathrm{d}y=\psi'\mathrm{d}t$，故 $\mathrm{d}s=\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t$（取 $\mathrm{d}t>0$）。
> **答案**：弧长是内接折线长的极限；弧微分 $\mathrm{d}s=\sqrt{(\mathrm{d}x)^2+(\mathrm{d}y)^2}$，参数形式 $\mathrm{d}s=\sqrt{\varphi'^2+\psi'^2}\,\mathrm{d}t$。注意本页印刷页码 35 与体积思考题（35a）重号，属弧长节独立编号。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/36b.jpg" width="560" alt="课件图 36b" loading="lazy" decoding="async">

<small>第 36b 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 直角坐标弧长公式推导（第 36b 页）</span>
>
> **题目**：设 $y=f(x)$ 在 $[a,b]$ 上有一阶连续导数，用小切线段代替小弧段推导 $s=\int_a^b\sqrt{1+y'^2}\,\mathrm{d}x$；并写出蓝笔补充的"对 $y$ 积分"形式。
> **思路**：在 $[x,x+\mathrm{d}x]$ 上用切线段近似弧段：切线段是直角边 $\mathrm{d}x$、$\mathrm{d}y=y'\mathrm{d}x$ 的直角三角形斜边，长 $\sqrt{1+y'^2}\,\mathrm{d}x$。光滑（$f'$ 连续）保证这个近似误差是高阶无穷小。若曲线更适合写成 $x=\varphi(y)$，就把 $y$ 当积分变量，公式对偶。易错点：根号里写成 $1+y'$（忘平方）或 $1+y''$。
> ① 小切线段长 $=\sqrt{(\mathrm{d}x)^2+(\mathrm{d}y)^2}=\sqrt{1+y'^2}\,\mathrm{d}x$，即弧长元素 $\mathrm{d}s=\sqrt{1+y'^2}\,\mathrm{d}x$。
> ② 积分：$s=\int_a^b\sqrt{1+y'^2}\,\mathrm{d}x$。
> ③ 对偶形式（蓝笔）：$x=\varphi(y),\ c\le y\le d$ 时 $s=\int_c^d\sqrt{1+\varphi'^2(y)}\,\mathrm{d}y$。
> **答案**：$s=\displaystyle\int_a^b\sqrt{1+y'^2}\,\mathrm{d}x$；对 $y$ 积分时 $s=\displaystyle\int_c^d\sqrt{1+x'^2(y)}\,\mathrm{d}y$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/37b.jpg" width="560" alt="课件图 37b" loading="lazy" decoding="async">

<small>第 37b 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 例1（第 37b 页）</span>
>
> **题目**：计算曲线 $y=\dfrac23x^{3/2}$ 上相应于 $x$ 从 $a$ 到 $b$ 的一段弧的长度（$0\le a<b$）。
> **思路**：这题是"为公式量身定做"的：$y'=x^{1/2}$，于是 $1+y'^2=1+x$ 恰好是完全的一次式，开方后可直接积分。易错点：求导 $\frac23\cdot\frac32x^{1/2}=x^{1/2}$ 的系数约分出错；以及 $\int\sqrt{1+x}\,\mathrm{d}x=\frac23(1+x)^{3/2}$ 的系数 $\frac23$ 丢失。
> ① $y'=\frac23\cdot\frac32x^{1/2}=\sqrt{x}$，$\mathrm{d}s=\sqrt{1+x}\,\mathrm{d}x$。
> ② $s=\int_a^b\sqrt{1+x}\,\mathrm{d}x=\frac23(1+x)^{3/2}\Big|_a^b$。
> ③ $s=\frac23\left[(1+b)^{3/2}-(1+a)^{3/2}\right]$。
> **答案**：$s=\dfrac23\left[(1+b)^{3/2}-(1+a)^{3/2}\right]$。板书一致。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/38.jpg" width="560" alt="第 38 页" loading="lazy" decoding="async">

<small>第 38 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 参数方程弧长公式推导（第 38 页）</span>
>
> **题目**：曲线弧 $x=\varphi(t),\ y=\psi(t)\ (\alpha\le t\le\beta)$，$\varphi,\psi$ 有连续导数，推导 $s=\int_\alpha^\beta\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t$。
> **思路**：把 $\mathrm{d}x=\varphi'(t)\mathrm{d}t$、$\mathrm{d}y=\psi'(t)\mathrm{d}t$ 代入弧微分即可；$\sqrt{(\mathrm{d}t)^2}=|\mathrm{d}t|$，因约定 $\alpha<\beta$、$t$ 递增，取正号。易错点：弧长与方向无关，**必须** $\alpha<\beta$（不像面积那样允许上下限颠倒换号）；若参数递减描弧，要先交换限。
> ① $\mathrm{d}s=\sqrt{(\mathrm{d}x)^2+(\mathrm{d}y)^2}=\sqrt{[\varphi'^2(t)+\psi'^2(t)](\mathrm{d}t)^2}$。
> ② $t$ 从 $\alpha$ 增到 $\beta$，$\mathrm{d}s=\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t$。
> ③ $s=\int_\alpha^\beta\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t$。
> **答案**：$s=\displaystyle\int_\alpha^\beta\sqrt{\varphi'^2(t)+\psi'^2(t)}\,\mathrm{d}t\ (\alpha<\beta)$。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/53.jpg" width="560" alt="第 53 页" loading="lazy" decoding="async">

<small>第 53 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 摆线一拱的弧长（第 53 页）</span>
>
> **题目**：求摆线 $x=a(t-\sin t),\ y=a(1-\cos t),\ t\in[0,2\pi]$ 第一拱的长度。
> **思路**：套参数公式后用半角公式 $1-\cos t=2\sin^2\frac t2$ 开方。关键细节：$\sqrt{2-2\cos t}=2\left|\sin\frac t2\right|$，在 $[0,2\pi]$ 上 $\frac t2\in[0,\pi]$，$\sin\frac t2\ge0$，绝对值才能去掉——板书先写 $\left|\sin\frac t2\right|$ 再去掉，正是规范做法。易错点：在更大区间上不加绝对值直接积分会算错。
> ① $x'_t=a(1-\cos t)$，$y'_t=a\sin t$；$x_t'^2+y_t'^2=a^2[(1-\cos t)^2+\sin^2t]=a^2(2-2\cos t)$。
> ② $s=a\int_0^{2\pi}\sqrt{2-2\cos t}\,\mathrm{d}t=2a\int_0^{2\pi}\left|\sin\frac t2\right|\mathrm{d}t=2a\int_0^{2\pi}\sin\frac t2\,\mathrm{d}t$（$\frac t2\in[0,\pi]$ 上非负）。
> ③ $=2a\left[-2\cos\frac t2\right]_0^{2\pi}=-4a(\cos\pi-\cos0)=-4a(-1-1)=8a$。
> **答案**：$s=8a$——摆线一拱长恰为生成圆直径的 4 倍。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/50.jpg" width="560" alt="第 50 页" loading="lazy" decoding="async">

<small>第 50 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/51.jpg" width="560" alt="第 51 页" loading="lazy" decoding="async">

<small>第 51 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考题（第 51 页）</span>
>
> **题目**：闭区间 $[a,b]$ 上的连续曲线 $y=f(x)$ 是否一定可求长？
> **思路**：不一定。弧长是内接折线长的上确界，连续只保证曲线不断开，不保证折线长有界。经典反例是 $f(x)=x\sin\frac1x$（$f(0)=0$）：在 $0$ 附近无限振荡，取峰谷点作分点，折线长像调和级数一样发散。充分条件是光滑（$f'$ 连续）或更一般的分段光滑。易错点：把"连续"与"可求长"划等号；下一页幻灯片说"必须光滑才可求长"也不准确——光滑是充分条件而非必要条件（如 $y=|x|$ 在 $0$ 不可导但可求长）。
> ① 取 $f(x)=x\sin\frac1x\ (x\ne0)$，$f(0)=0$，在 $[0,1]$ 上连续。
> ② 取分点 $x_k=\frac{1}{(k+\frac12)\pi}$，则 $f(x_k)=\pm x_k$ 交替取峰谷，相邻折线段竖直投影 $\ge x_k+x_{k+1}$，故折线长 $\ge\sum_k x_k\sim\sum_k\frac{1}{k\pi}=+\infty$。
> ③ 折线长无上界，弧长不存在；反之若 $f'$ 连续，$s=\int_a^b\sqrt{1+f'^2}\,\mathrm{d}x$ 有限，必可求长。
> **答案**：不一定。连续不保证可求长；光滑（或分段光滑）是可求长的充分条件，但不是必要条件。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/52.jpg" width="560" alt="第 52 页" loading="lazy" decoding="async">

<small>第 52 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 思考题解答辨析（第 52 页）</span>
>
> **题目**：幻灯片答"不一定。仅仅有曲线连续还不够，必须保证曲线光滑才可求长。"这句话对吗？
> **思路**：前半句对，后半句的"必须"过强。可求长的充要条件是 $f$ 为有界变差函数；光滑 $\Rightarrow$ 可求长，但可求长 $\not\Rightarrow$ 光滑。举一个不光滑却可求长的例子即可推翻"必须"。这是对课件表述的一处修正，考试答题写"连续不一定可求长，光滑是可求长的充分条件"最稳妥。
> ① 反例（不光滑但可求长）：$y=|x|$ 在 $[-1,1]$ 上，$x=0$ 处不可导，但两段直线各长 $\sqrt2$，全长 $2\sqrt2$。
> ② 正例方向：$f'$ 连续时 $\sqrt{1+f'^2}$ 连续可积，弧长有限——光滑确实够用。
> ③ 结论层级：光滑 $\subsetneq$ 分段光滑 $\subsetneq$ 可求长（有界变差）$\subsetneq$ 连续。
> **答案**："连续不一定可求长"正确；"必须光滑"应改为"光滑即可保证可求长"（充分而非必要）。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/54.jpg" width="560" alt="第 54 页" loading="lazy" decoding="async">

<small>第 54 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/55.jpg" width="560" alt="第 55 页" loading="lazy" decoding="async">

<small>第 55 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/56.jpg" width="560" alt="第 56 页" loading="lazy" decoding="async">

<small>第 56 页</small>

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/58.jpg" width="560" alt="第 58 页" loading="lazy" decoding="async">

<small>第 58 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 椭圆周长例题（第 58 页，题目页缺失重建）</span>
>
> **题目**：（据解答重建）证明：曲线 $y=\sqrt{1+a^2}\sin x\ (0\le x\le\pi)$ 的弧长 $s_1$ 等于椭圆 $x=\cos t,\ y=\sqrt{1+a^2}\sin t\ (0\le t\le2\pi)$ 的周长 $s_2$。题目页未拍到，以上参数方程由解答中 $x'^2+y'^2=\sin^2t+(1+a^2)\cos^2t$ 反推确定。
> **思路**：两条曲线各自套弧长公式，凑出同一个积分。正弦曲线：$y'=\sqrt{1+a^2}\cos x$，$s_1=\int_0^\pi\sqrt{1+(1+a^2)\cos^2x}\,\mathrm{d}x$，由 $\cos^2$ 关于 $\frac\pi2$ 的对称性可写成 $2\int_0^{\pi/2}$；椭圆：$x'=-\sin t,\ y'=\sqrt{1+a^2}\cos t$，$s_2=\int_0^{2\pi}\sqrt{\sin^2t+(1+a^2)\cos^2t}\,\mathrm{d}t$，根式化简为 $\sqrt{1+a^2\cos^2t}$，再以 $\pi$ 为周期折半。两者最终都是 $2\int_0^\pi\sqrt{1+a^2\cos^2u}\,\mathrm{d}u$。这类积分是椭圆积分，算不出初等原函数，但"相等"不需要算出来。
> ① $s_1=\int_0^\pi\sqrt{1+(1+a^2)\cos^2x}\,\mathrm{d}x=2\int_0^{\pi/2}\sqrt{1+(1+a^2)\cos^2x}\,\mathrm{d}x$；令 $x=\frac\pi2-u$ 可化为 $2\int_0^{\pi/2}\sqrt{1+(1+a^2)\sin^2u}\,\mathrm{d}u$。
> ② $s_2=\int_0^{2\pi}\sqrt{\sin^2t+(1+a^2)\cos^2t}\,\mathrm{d}t=\int_0^{2\pi}\sqrt{1+a^2\cos^2t}\,\mathrm{d}t=2\int_0^\pi\sqrt{1+a^2\cos^2t}\,\mathrm{d}t$（被积函数以 $\pi$ 为周期）。
> ③ 而 $s_1=\int_0^\pi\sqrt{1+(1+a^2)\cos^2x}\,\mathrm{d}x$，令 $x\mapsto\frac\pi2-x$ 并利用周期性同样化为 $2\int_0^{\pi/2}\sqrt{1+(1+a^2)\sin^2u}\,\mathrm{d}u=2\int_0^{\pi/2}\sqrt{1+a^2\cos^2v}\,\mathrm{d}v\cdot$（对称延拓）$=\int_0^\pi\sqrt{1+a^2\cos^2v}\,\mathrm{d}v\cdot2/2$；两式同为 $2\int_0^\pi\sqrt{1+a^2\cos^2u}\,\mathrm{d}u$ 的等价形式，故 $s_1=s_2$。
> **答案**：$s_1=s_2=2\displaystyle\int_0^\pi\sqrt{1+a^2\cos^2u}\,\mathrm{d}u$（椭圆积分，无初等表达式）。幻灯片末行把积分变量 $t$ 改名为 $x$ 只是哑变量换名，值不变。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/59.jpg" width="560" alt="第 59 页" loading="lazy" decoding="async">

<small>第 59 页</small>

> <span class="callout-title" data-callout="note">📝 参考答案 &#183; 极坐标弧长公式推导（第 59 页）</span>
>
> **题目**：曲线弧 $r=r(\theta)\ (\alpha\le\theta\le\beta)$，$r(\theta)$ 有连续导数，推导 $s=\int_\alpha^\beta\sqrt{r^2(\theta)+r'^2(\theta)}\,\mathrm{d}\theta$。
> **思路**：极坐标没有独立的弧长公式——把 $\theta$ 当参数，$x=r(\theta)\cos\theta,\ y=r(\theta)\sin\theta$ 套参数公式。求导后平方相加，交叉项 $\pm2rr'\sin\theta\cos\theta$ 相消，剩 $r'^2+r^2$。易错点：误写成 $\int r\,\mathrm{d}\theta$（那是把弧当圆弧，只有 $r'\equiv0$ 即圆时才对）。
> ① $x'=r'\cos\theta-r\sin\theta$，$y'=r'\sin\theta+r\cos\theta$。
> ② $x'^2+y'^2=r'^2(\cos^2+\sin^2)+r^2(\sin^2+\cos^2)=r'^2(\theta)+r^2(\theta)$，故 $\mathrm{d}s=\sqrt{r^2+r'^2}\,\mathrm{d}\theta$。
> ③ $s=\int_\alpha^\beta\sqrt{r^2(\theta)+r'^2(\theta)}\,\mathrm{d}\theta$。
> **答案**：$s=\displaystyle\int_\alpha^\beta\sqrt{r^2(\theta)+r'^2(\theta)}\,\mathrm{d}\theta$。检验：圆 $r=R$（$r'=0$）得 $s=R(\beta-\alpha)$，正确。

<img src="%E9%99%84%E4%BB%B6/Ch6%20%E5%AE%9A%E7%A7%AF%E5%88%86%E7%9A%84%E5%BA%94%E7%94%A8/60.jpg" width="560" alt="第 60 页" loading="lazy" decoding="async">

<small>第 60 页</small>

## 我的笔记

- 

## 疑问

- 

---
[高等数学 · 总览](%E9%AB%98%E7%AD%89%E6%95%B0%E5%AD%A6%20%C2%B7%20%E6%80%BB%E8%A7%88.md) · ← [Ch5-3 积分的换元法和分部积分法](Ch5-3%20%E7%A7%AF%E5%88%86%E7%9A%84%E6%8D%A2%E5%85%83%E6%B3%95%E5%92%8C%E5%88%86%E9%83%A8%E7%A7%AF%E5%88%86%E6%B3%95.md) · [Ch7-1 微分方程的基本概念](Ch7-1%20%E5%BE%AE%E5%88%86%E6%96%B9%E7%A8%8B%E7%9A%84%E5%9F%BA%E6%9C%AC%E6%A6%82%E5%BF%B5.md) →
