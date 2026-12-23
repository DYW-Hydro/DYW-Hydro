![Dongyi Wang · Computational Hydraulics · 计算水力学 — Schematic of a travelling pressure pulse / 压力脉冲传播示意图](./hydraulics.png)

I study **hydraulic transients in pipelines**. As a pipe fills, how does trapped air affect the magnitude and timing of the first pressure peak?

我研究**管道瞬变流**。管道充水时，滞留的空气会如何改变第一个压力峰的大小和出现时间？

## Current research · 在研方向

### Mixed flow in pipes · 明满流过渡

I use the Preissmann slot method in a one-dimensional model to track the filling front as flow changes from free-surface to pressurized.

我在一维模型中采用 Preissmann 狭缝法，追踪管道从明流转为有压流时充水前锋的推进过程。

### Trapped air and venting · 滞留气团与排气

I compare sealed and vented pipes to study how air compression and release shape the pressure oscillations that follow the first peak.

我对比管道末端封闭和开孔排气两种工况，研究气团压缩与排气如何影响首个压力峰之后的振荡。

## Numerical experiments · 数值实验

I develop one-dimensional solvers and regression tests in **Python and NumPy**. I check mass balance and vary grid spacing and time step independently before comparing simulated and measured pressure traces.

我用 **Python 和 NumPy** 开发一维求解器并编写回归测试。先检查质量守恒，再分别调整网格尺寸和时间步长，最后对比模拟与实测的压力过程线。

| Quantity · 对比指标 | What I look for · 关注的问题 |
| --- | --- |
| Peak pressure · 压力峰值 | How large is the error in the first peak?<br>首个压力峰的幅值误差有多大？ |
| Time to peak · 达峰时间 | Does the peak occur too early or too late?<br>模拟峰值比实测提前还是滞后？ |
| Oscillation period · 振荡周期 | Does the spacing between successive peaks agree with measurements?<br>相邻峰值的时间间隔与实测是否一致？ |
