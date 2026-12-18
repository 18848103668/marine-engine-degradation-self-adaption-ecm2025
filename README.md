# Intelligent self-adaption of marine engine degradation based on a digital-twin model

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.enconman.2025.119995-blue)](https://doi.org/10.1016/j.enconman.2025.119995)
[![Journal](https://img.shields.io/badge/Energy%20Conversion%20and%20Management-Vol.%20341%20(2025)%20119995-0072B2)](https://doi.org/10.1016/j.enconman.2025.119995)

**Authors:** Long Liu, Weiyang Shao, Yusheng Yan, Dai Liu\*, Jian Zhang  
**Journal:** *Energy Conversion and Management*, Vol. 341, 2025, Article 119995  
**DOI:** https://doi.org/10.1016/j.enconman.2025.119995  
**Open Access Technical Note (Zenodo):** https://zenodo.org/records/24922925 (DOI: https://doi.org/10.5281/zenodo.24922925)

![Framework Overview](assets/framework_overview.svg)

[Weiyang Shao’s publications](https://weiyang-shao.github.io/) · [Study details](https://weiyang-shao.github.io/papers/adaptive-twin.html) · [中文解读](https://weiyang-shao.github.io/papers/adaptive-twin.zh.html)

## Overview

During long-term shipboard operation, marine four-stroke diesel engines undergo gradual mechanical wear in fuel injector orifices, high-pressure fuel supply components, and valvetrain mechanisms. These wear processes introduce unmeasured internal offsets in fuel injection timing, cyclic fuel delivery, and intake valve opening timing, which alter air-fuel mixing and increase fuel consumption and exhaust emissions. Because direct physical inspection requires vessel docking and component disassembly, and because degraded bench datasets on large-bore marine engines are too scarce to train purely supervised classifiers, continuous degradation quantification from standard shipboard sensors remains difficult.

In this study, we developed a three-step adaptive Digital Twin framework (DTM-NSGA) on a four-stroke direct-injection marine diesel engine (`280 mm` bore, `350 mm` stroke, `350-750 rpm`, compression ratio `15`) and evaluated it in a Model-in-the-Loop (MIL) setup. First, an experimentally calibrated thermodynamic engine benchmark covering 25% to 100% load was sampled at 96 global conditions (70 Sobol sequence points and 26 V-optimal points, yielding 1,056 operating points) to construct a hierarchical second-order Response Surface Model coupled with a Radial Basis Function kernel (RSM-RBF). This benchmark model maps engine speed, cyclic fuel mass, injection timing, injection pressure, and intake valve opening timing to brake power, brake specific fuel consumption (BSFC), NOx emissions, peak cylinder pressure, and air-fuel ratio (AFR), achieving $R^2 > 0.978$ (adjusted $R^2 > 0.933$) with a maximum forward relative error within 3.15%.

Second, 21 single-channel and multi-channel actuator degradation cases (modes A1 to A7 across three severity levels) were introduced across injection timing, cyclic fuel quantity, and intake valve opening timing. Third, based on the residuals between degraded engine outputs and healthy Digital Twin predictions under identical nominal ECU commands, actuator offset estimation was formulated as a constrained five-objective inverse problem solved by NSGA-III with weighted Pareto selection. Across all 21 single and concurrent degradation cases, input actuator offsets were identified with relative errors below 4%, and synchronized Digital Twin outputs matched the degraded engine responses within 0.9% relative error.

## 中文简介

针对船用四冲程大缸径柴油机（缸径 `280 mm`、行程 `350 mm`）长期服役中喷油器磨损、供油偏移与配气机构磨损难以在线直接测量的问题，本文提出了一种基于基准数字孪生与多目标逆问题求解的性能退化自适应评估方法（DTM-NSGA）。研究首先结合经台架试验标定的热力学基准模型，采用 70 组 Sobol 序列与 26 组 V-optimal 实验设计（共 1,056 组工况点），构建分层二阶响应面与径向基核函数耦合模型（RSM-RBF），将转速、循环油量、喷油正时、喷射压力及进气门开启正时映射至功率、BSFC、NOx、最高爆发压力与空燃比五项常规监测指标，全工况正向决定系数 $R^2 > 0.978$，最大相对误差不超过 3.15%。

在此基础上，研究设置了涵盖喷油正时滞后、循环喷油量衰减与进气门开启时刻偏移的单源及多源耦合共 21 组退化算例（A1 至 A7 三级退化程度），利用退化状态输出与健康基准模型预测值之间的残差构建五目标约束逆问题，并通过 NSGA-III 算法与加权准则反演未知执行器偏移量。模型在环（MIL）验证表明，21 组单源与并发退化算例的控制输入偏移辨识误差均小于 4%，自适应修正后的数字孪生输出与退化发动机响应之间的相对偏差小于 0.9%。

## Related Publications

1. W. Shao, L. Liu, Q. Xia, Y. Li, D. Liu\*, "Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins," *International Journal of Engine Research*, vol. 27, no. 3, pp. 323-336, 2026. https://doi.org/10.1177/14680874251364576
2. L. Liu, W. Shao, Y. Yan, D. Liu\*, J. Zhang, "Intelligent self-adaption of marine engine degradation based on a digital-twin model," *Energy Conversion and Management*, vol. 341, p. 119995, 2025. https://doi.org/10.1016/j.enconman.2025.119995
3. W. Shao, L. Liu, X. Qu, G. Shen, Y. Meng, D. Liu\*, "Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems," *Energy Conversion and Management*, vol. 363, p. 121589, 2026. https://doi.org/10.1016/j.enconman.2026.121589

## Citation

```bibtex
@article{Liu2025IntelligentSelfAdaption,
  title   = {Intelligent self-adaption of marine engine degradation based on a digital-twin model},
  author  = {Liu, Long and Shao, Weiyang and Yan, Yusheng and Liu, Dai and Zhang, Jian},
  journal = {Energy Conversion and Management},
  volume  = {341},
  pages   = {119995},
  year    = {2025},
  doi     = {10.1016/j.enconman.2025.119995}
}
```
