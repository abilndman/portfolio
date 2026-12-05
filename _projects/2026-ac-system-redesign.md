---
layout: project
title: AC System Redesign
description: MAE 2230 Portfolio Project
technologies:
  - Autodesk Fusion
featured: false  # change to true to always show this project on your home page
image: /assets/images/radio-machine-cad.jpg
imagealt: Line-art CAD drawing of a vintage tabletop radio, with four vacuum tubes and a tuning coil mounted above the dial and speaker grilles
---


As part of my MAE 2210: Thermodynamics course, I redesigned an automobile AC system to run with a different refrigerant but operate with the same cooling capacity and evaporator temperature.

First, I determined the R-1234yf operating pressures from a property table. The evaporator pressure at $$5^{\circ}C$$, $$P_1 = 3.731 \text{ bar}$$. The condenser pressure at $$50^{\circ}C$$, $$P_3 = 13.023 \text{ bar}$$. This yields a pressure ratio of $$3.49$$. 

Because the refrigerant leaves the evaporator as a saturated gas, $$h_1 = h_g (5^{\circ}C) = 366.52 \frac{\text{kJ}}{\text{kg}}$$. Similar logic yields entropy $$s_1 = 1.5987\frac{\text{kJ}}{\text{kg}*\text{K}}$$ and specific volume $$v_1 = 0.048235\frac{\text{m}^3}{\text{kg}}$$

The condenser output will be a saturated liquid, so $$h_3 = h_f(50^{\circ}C) = 269.85\frac{\text{kJ}}{\text{kg}}$$. Applying the isenthalpic expansion-valve ratio yields $$h_3 = h_4 = 269.85\frac{\text{kJ}}{\text{kg}}$$.

The refrigerant leaves the expansion valve as a liquid vapor mix at $$5^{\circ}C$$ with enthalpy $$h_4 = 269.85\frac{\text{kJ}}{\text{kg}}$$. Using $$h_f(5^{\circ}C)$$ and $$h_g(5^{\circ}C)$$, I solved for the quality $$x_4 = \frac{h_4 - h_f}{h_g-h_f} = \frac{269.85 - 206.51}{366.52-206.51} = 0.396$$

Next, I solved for $$h_{2s}$$


$$\begin{array}{cccc}
  \hline
   \text{State}  & \text{State Description} & \text{P(bar)} & \text{T}(^{\circ}C) & \text{h (kJ/kg)} \\


  \hline
  \text{State 1} & \text{Saturated vapor} & 3.731 & 5 & 366.52 \\


  \hline
  \text{State 2s} & - & - & - & - \\


  \hline
  \text{State 2} & \text{Superheated vapor} & - & - & - \\


  \hline
  \text{State 3} & \text{Saturated liquid} & - & - & - \\


  \hline
  \text{State 4} & \text{Liquid-vapor mix} & - & - & - \\


  \hline
\end{array}$$