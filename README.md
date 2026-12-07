# Intelligent Self-Adaption of Marine Engine Degradation Based on a Digital-Twin Model

[![DOI](https://img.shields.io/badge/DOI-10.1016%2Fj.enconman.2025.119995-blue)](https://doi.org/10.1016/j.enconman.2025.119995)
[![Journal](https://img.shields.io/badge/Journal-Energy%20Conversion%20and%20Management-0072B2)](https://doi.org/10.1016/j.enconman.2025.119995)
[![Volume](https://img.shields.io/badge/Volume-341%20(2025)%20119995-teal)](https://doi.org/10.1016/j.enconman.2025.119995)

> **Official Research Overview & Citation Companion** for the peer-reviewed article published in *Energy Conversion and Management* (Vol. 341, 2025, Article 119995).  
> **Authors:** Long Liu, Weiyang Shao, Yusheng Yan, Dai Liu\*, and Jian Zhang  
> **Official Publication Link:** https://doi.org/10.1016/j.enconman.2025.119995

![Framework Overview](assets/framework_overview.svg)

---

## 1. What We Did (English Research Summary)

### Engineering Problem
During extended maritime service, marine diesel engines experience gradual component wear across the fuel injection system (injector nozzle wear, fuel-supply drift) and the valvetrain mechanism (intake valve timing drift). Direct physical inspection requires costly vessel docking and disassembly, while conventional forward thermodynamic simulations cannot directly infer unmeasured internal actuator offsets from standard onboard sensors. Furthermore, supervised deep-learning classifiers typically require extensive labeled degradation datasets that are impractical to collect on large-bore marine engines and cannot continuously quantify component offset magnitudes.

### Methodology Overview
To achieve continuous degradation-state assessment and benchmark model self-calibration using standard shipboard measurements, we developed a **three-step adaptive Digital Twin framework (DTM-NSGA)** verified within a Model-in-the-Loop (MIL) architecture on a four-stroke direct-injection marine diesel engine (`280 mm` bore, `350 mm` stroke, `350–750 rpm`, compression ratio `15`):

1. **Benchmark Digital Twin Construction (Hierarchical RSM-RBF):**  
   A calibrated high-fidelity thermodynamic engine model (validated against experimental cylinder pressure and heat-release curves across 25%–100% load) was sampled via a hybrid experimental design combining **70 Sobol sequence points** and **26 V-optimal design points** (96 global conditions; 1,056 total operating evaluations). A hierarchical **second-order Response Surface Model coupled with a Radial Basis Function kernel (RSM-RBF)** was constructed to map engine speed, cyclic fuel mass, injection timing, injection pressure, and intake valve opening timing to five macroscopic performance indicators: **Brake Power, Brake Specific Fuel Consumption (BSFC), $\mathrm{NO_x}$ emissions, peak cylinder pressure ($P_{\max}$), and Air-Fuel Ratio (AFR)**.
2. **Single- and Multi-Source Actuator Offset Evaluation:**  
   Twenty-one degradation scenarios (`A1–A7` across three severity levels `L1–L3`) were formulated to represent single-channel, dual-channel, and simultaneous three-channel actuator shifts in **fuel injection timing**, **cyclic injected fuel mass**, and **intake valve opening crank angle**.
3. **Constrained Multi-Objective Inverse Self-Adaption (NSGA-III):**  
   By comparing measured outputs from the degraded engine against predictions of the healthy Digital Twin receiving nominal ECU commands, component offset estimation was cast as a constrained five-objective inverse optimization problem solved via **NSGA-III** with weighted Pareto selection. Feeding the identified offsets back into the benchmark model synchronizes the Digital Twin with the aged physical engine state.

### Key Published Findings
- **Forward Surrogate Fidelity:** Across the 25%–100% operating envelope, the RSM-RBF Digital Twin achieved $R^2 > 0.978$ (adjusted $R^2 > 0.933$) across all regression coefficients, with maximum forward relative error within **3.15%**.
- **Inverse Degradation Reconstruction Accuracy:** Across all 21 single and concurrent actuator degradation scenarios, the DTM-NSGA framework identified component input offsets with relative error **below 4%** and reconstructed degraded engine output responses (including AFR, BSFC, power, $P_{\max}$, and $\mathrm{NO_x}$) with relative error **below 0.9%**.

---

## 2. 研究内容简介（中文概述）

针对船用四冲程大缸径柴油机（缸径 `280 mm`、行程 `350 mm`）在长期服役过程中喷油嘴磨损、供油偏移与配气机构磨损难以停航拆检直接测量的工程瓶颈，本研究提出了一种**基于数字孪生与多目标逆问题求解的船机性能退化智能自适应评估框架（DTM-NSGA）**：

1. **高保真扩充与二阶 RSM-RBF 基准孪生构建**：结合台架试验标定的热力学模型，采用 `70` 组 Sobol 序列与 `26` 组 V-optimal 实验设计（共 `1,056` 组样本点），构建分层二阶响应面叠加径向基核函数（RSM-RBF）的健康基准数字孪生模型，实现转速、循环喷油量、喷油正时、喷射压力与进气门开启正时到功率、BSFC、$\mathrm{NO_x}$、最高爆发压力与空燃比五项常规监测指标的高精度映射（决定系数 $R^2 > 0.978$，全负荷区间最大相对误差不超过 `3.15%`）。
2. **多源并发退化偏移模拟与 NSGA-III 自适应反演**：设计涵盖喷油正时滞后、循环油量衰减与进气门正时偏移的单参数及多参数耦合共 `21` 组退化算例（`A1–A7` 三级退化程度），利用退化实机响应与健康基准孪生输出之间的残差构造五目标约束逆问题，通过 **NSGA-III** 与加权准则反演未知执行器偏移量并回代同步孪生模型。
3. **核心定量结论**：在模型在环（MIL）验证中，单源及多源并发退化下关键控制参数偏移辨识误差**小于 `4%`**，自适应更新后的孪生模型与退化发动机之间的输出响应相对偏差**小于 `0.9%`**，仅依靠常规船载传感器即可实现关键部件健康状态定量跟踪与孪生模型在线自校准。

---

## 3. Related Studies in Our Marine Engine Digital Twin Sequence

1. **Combustion Physics Foundation (*Int. J. Engine Res.*, 2025):**  
   Weiyang Shao, Long Liu, Qian Xia, Yuchao Li, Dai Liu\*. *Phenomenological combustion modeling with swirl effects of a two-stroke marine engine for digital twins*. DOI: [10.1177/14680874251364576](https://doi.org/10.1177/14680874251364576)
2. **Adaptive Degradation Identification Foundation (*Energy Convers. Manage.*, 2025 — This Work):**  
   Long Liu, Weiyang Shao, Yusheng Yan, Dai Liu\*, Jian Zhang. *Intelligent self-adaption of marine engine degradation based on a digital-twin model*. DOI: [10.1016/j.enconman.2025.119995](https://doi.org/10.1016/j.enconman.2025.119995)
3. **Real-Time Sequential Decoupling of 6-Parameter Equifinality (*Energy Convers. Manage.*, 2026):**  
   Weiyang Shao, Long Liu, Xiaodong Qu, Gang Shen, Yangqian Meng, Dai Liu\*. *Physics-informed hybrid Digital Twin for decoupling multi-source degradation in marine propulsion systems*. DOI: [10.1016/j.enconman.2026.121589](https://doi.org/10.1016/j.enconman.2026.121589)

---

## 4. Citation (BibTeX)

If this work inspires or supports your research on marine engine condition monitoring, digital twins, surrogate modeling, or inverse parameter identification, please cite our article:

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
