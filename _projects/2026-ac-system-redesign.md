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


As part of my MAE 2210: Thermodynamics course, I redesigned an automobile AC system to run with a different refrigerant but operate with the same cooling capacity and evaporator temperature. The system I was given operated with R-134a, and I had to recalculate its specs if it were to use R-1234yf instead.

First, I determined the R-1234yf operating pressures from a property table. The evaporator pressure at $$5^{\circ}C$$, $$P_1 = 3.731 \text{ bar}$$. The condenser pressure at $$50^{\circ}C$$, $$P_3 = 13.023 \text{ bar}$$. This gives a pressure ratio of $$3.49$$. 

Because the refrigerant leaves the evaporator as a saturated gas, $$h_1 = h_g (5^{\circ}C) = 366.52 \frac{\text{kJ}}{\text{kg}}$$. Similar logic yields entropy $$s_1 = 1.5987\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$ and specific volume $$v_1 = 0.048235\frac{\text{m}^3}{\text{kg}}$$

The condenser output will be a saturated liquid, so $$h_3 = h_f(50^{\circ}C) = 269.85\frac{\text{kJ}}{\text{kg}}$$. Applying the isenthalpic expansion-valve ratio yields $$h_3 = h_4 = 269.85\frac{\text{kJ}}{\text{kg}}$$.

The refrigerant leaves the expansion valve as a liquid vapor mix at $$5^{\circ}C$$ with enthalpy $$h_4 = 269.85\frac{\text{kJ}}{\text{kg}}$$. Using $$h_f(5^{\circ}C)$$ and $$h_g(5^{\circ}C)$$, I solved for the quality $$x_4 = \frac{h_4 - h_f}{h_g-h_f} = \frac{269.85 - 206.51}{366.52-206.51} = 0.396$$

Next, I solved for $$h_{2s}$$. $$s_{2s} = s_1 = 1.5987\frac{\text{kJ}}{\text{kg} \cdot \text{K}} $$, $$s_f(50^{\circ}C) = 1.2312\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$ and $$s_g(50^{\circ}C) = 1.6092\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$. Since $$s_1 < s_g$$, State 2s is inside the saturation dome and is a liquid-vapor mix. Quality $$x_{2s} = \frac{s_{2s}-s_f}{s_g - s_f} = \frac{1.5987-1.2312}{1.6092-1.2312} = 0.9722$$. From here, $$h_{2s} = h_f(50^{\circ}C) + x_{2s} \cdot (h_g(50^{\circ}C) - h_f(50^{\circ}C)) = 388.59\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$

Rearranging $${\eta}_c = \frac{h_{2s}-h_1}{h_2-h_1}$$ into $$h_2 = \frac{h_{2s}-h_1}{ {\eta}_c} + h_1$$ lets me solve for $$h_2$$. Plugging in the enthalpy values already calculated and a given value $${\eta}_c = 0.75$$ results in $$h_{2s} = \frac{388.59-366.52}{0.75} + 366.52 = 395.94\frac{\text{kJ}}{\text{kg}}$$. 

$$h_g(13\text{ bar}) \approx h_g(13.023 \text{ bar}) < h_{2s}$$, so state 2 is a superheated vapor. Using the 13 bar superheated vapor table, I interpolated between the enthalpy values at 50 and 55 degrees to estimate $$T_2$$. I didn't interpolate the enthalpy values between 12 bar and 13 bar to estimate the enthalpies at 13.023 bar, as the ~0.17% error this introduces is negligible. 





$$\begin{array}{cccc}
  \hline
   \text{State}  & \text{State Description} & \text{P(bar)} & \text{T}(^{\circ}C) & \text{h (kJ/kg)} \\


  \hline
  \text{State 1} & \text{Saturated vapor} & 3.731 & 5 & 366.52 \\


  \hline
  \text{State 2s} & \text{Liquid-vapor mix} & 13.023 & 50 & - \\


  \hline
  \text{State 2} & \text{Superheated vapor} & 13.023 & - & - \\


  \hline
  \text{State 3} & \text{Saturated liquid} & 13.023 & 50 & - \\


  \hline
  \text{State 4} & \text{Liquid-vapor mix} & 3.731 & 5 & - \\


  \hline
\end{array}$$