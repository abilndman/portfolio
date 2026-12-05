---
layout: project
title: AC System Redesign
description: MAE 2230 Portfolio Project
technologies:
  - LaTex
featured: false  # change to true to always show this project on your home page
image: /assets/images/Refrigeration-cycle.png
imagealt: A diagram of the refrigeration cycle.
---


As part of my MAE 2210: Thermodynamics course, I redesigned an automobile AC system to run with a different refrigerant but operate with the same cooling capacity and evaporator temperature. The system I was given operated with R-134a, and I had to recalculate its' specs if it were to use R-1234yf instead.

First, I determined the R-1234yf operating pressures from a property table. The evaporator pressure at $$5^{\circ}C$$, $$P_1 = 3.731 \text{ bar}$$. The condenser pressure at $$50^{\circ}C$$, $$P_3 = 13.023 \text{ bar}$$. This gives a pressure ratio of $$3.49$$. 

Because the refrigerant leaves the evaporator as a saturated gas, $$h_1 = h_g (5^{\circ}C) = 366.52 \frac{\text{kJ}}{\text{kg}}$$. Similar logic yields entropy $$s_1 = 1.5987\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$ and specific volume $$v_1 = 0.048235\frac{\text{m}^3}{\text{kg}}$$

The condenser output will be a saturated liquid, so $$h_3 = h_f(50^{\circ}C) = 269.85\frac{\text{kJ}}{\text{kg}}$$. Applying the isenthalpic expansion-valve ratio yields $$h_3 = h_4 = 269.85\frac{\text{kJ}}{\text{kg}}$$.

The refrigerant leaves the expansion valve as a liquid vapor mix at $$5^{\circ}C$$ with enthalpy $$h_4 = 269.85\frac{\text{kJ}}{\text{kg}}$$. Using $$h_f(5^{\circ}C)$$ and $$h_g(5^{\circ}C)$$, I solved for the quality $$x_4 = \frac{h_4 - h_f}{h_g-h_f} = \frac{269.85 - 206.51}{366.52-206.51} = 0.396$$

Next, I solved for $$h_{2s}$$. $$s_{2s} = s_1 = 1.5987\frac{\text{kJ}}{\text{kg} \cdot \text{K}} $$, $$s_f(50^{\circ}C) = 1.2312\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$ and $$s_g(50^{\circ}C) = 1.6092\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$. Since $$s_1 < s_g$$, State 2s is inside the saturation dome and is a liquid-vapor mix. Quality $$x_{2s} = \frac{s_{2s}-s_f}{s_g - s_f} = \frac{1.5987-1.2312}{1.6092-1.2312} = 0.9722$$. From here, $$h_{2s} = h_f(50^{\circ}C) + x_{2s} \cdot (h_g(50^{\circ}C) - h_f(50^{\circ}C)) = 388.59\frac{\text{kJ}}{\text{kg} \cdot \text{K}}$$

Rearranging $${\eta}_c = \frac{h_{2s}-h_1}{h_2-h_1}$$ into $$h_2 = \frac{h_{2s}-h_1}{ {\eta}_c} + h_1$$ lets me solve for $$h_2$$. Plugging in the enthalpy values already calculated and a given value $${\eta}_c = 0.75$$ results in $$h_{2s} = \frac{388.59-366.52}{0.75} + 366.52 = 395.94\frac{\text{kJ}}{\text{kg}}$$. 

$$h_g(13\text{ bar}) \approx h_g(13.023 \text{ bar}) < h_{2s}$$, so state 2 is a superheated vapor. Using the 13 bar superheated vapor table, I interpolated between the enthalpy values at 50 and 55 degrees to estimate $$T_2$$. I didn't interpolate the enthalpy values between 12 bar and 13 bar to estimate the enthalpies at 13.023 bar as not doing so only introduces a ~0.17% error, which is negligible. $$T_2 =  50 + t \cdot (\Delta T)$$ where $$t = \frac{h_2 - h(50^{\circ}C)}{h(55^{\circ}C)-h(50^{\circ}C)} = \frac{395.94-392.0}{398.3-392.0} = 0.625$$. Therefore, $$T_2 = 50 + 0.625 \cdot 5 = 53.13^{\circ}C$$

Using these values, I assembled a full state table for the new process (empty values are those unneccessary for both past and future calculations) :

$$\begin{array}{llrrrr}
  \hline
   \text{State}  & \text{Phase Desc.} & \text{P(bar)} & \text{T}(^{\circ}C) & \text{h } (\frac{\text{kJ}}{\text{kg}}) & \text{s } (\frac{\text{kJ}}{\text{kg} \cdot \text{K}}) & \text{v }(\frac{\text{m}^3}{kg}) \\


  \hline
  \text{1} & \text{Sat. vapor} & 3.731 & 5 & 366.52 & 1.5987 & 0.048235 \\


  \text{2s} & \text{liquid-vapor mix} & 13.023 & 50 & 388.59 & 1.5987 & - \\


  \text{2} & \text{Superheated vapor} & 13.023 & 53.13 & 395.94&  & - \\


  \text{3} & \text{Sat. liquid} & 13.023 & 50 & 269.85 & - & - \\


  \text{4} & \text{liquid-vapor mix} & 3.731 & 5 & 269.85 & - & - \\
  \hline
\end{array}$$

I next calculated several key performance metrics:

$$\begin{array}{lrrr}
  \hline
  \text{Quantity} & \text{Equation} & \text{Calculation} & \text{Result} \\
  \hline


  \text{Refrigeration effect, } q_e & q_e = h_1-h_4 & 366.52-269.85 & 96.67 \frac{kJ}{kg} \\


  \text{Refrigerant mass flow rate, } \dot{m} & \dot{m} = \frac{\dot{Q_e}}{v_1} & \frac{6.5}{96.67} & 0.06724 \frac{kg}{s} \\


  \text{Compressor power, } \dot{W_c} & \dot{W_c} = \dot{m} \cdot (h_2-h_1) & 0.06724 \cdot (395.94-366.52) & 1.98 \text{ kW} \\
  

  \text{Cooling COP, } COP_R & COP_R = \frac{\dot{Q_e}}{\dot{W_c}}& \frac{6.5}{1.978} & 3.29 \\


  \text{Condenser heat-rejection rate, } \dot{Q_c} & \dot{Q_c} = \dot{Q_e} + \dot{W_c} & 6.5+1.978 & 8.48 kW \\


  \text{Compressor inlet vol. flow rate, } \dot{V}_{yf} & \dot{V}_{yf} = \dot{m} \cdot v_1 & 0.06724 \cdot 0.048235 & 0.003243 \frac{\text{m}^3}{s} \\
  \hline
\end{array}$$

And created a full comparison table:

$$
\begin{array}{lrrr}
  \hline
  \text{Quantity} & \text{R-134a} & \text{R-1234yf} & \text{Percent change}\\
  \hline

  \text{Evaporator pressure (bar)} & 3.626 & 3.731 & +2.9\% \\

  \text{Condenser pressure (bar)} & 13.189 & 13.023 & -1.3\% \\

  \text{Refrigeration effect (kJ/kg)} & 129.2 & 96.67 & -25.2\% \\

  \text{Refrigerant mass flow rate (kg/s)} & 0.05031 & 0.06724 & +33.6\% \\

  \text{Compressor discharge enthalpy (kJ/kg)} & 286.22 & 395.94 & +38.33\% \\

  \text{Compressor power (kW)} & 1.79 & 1.98 & +10.5\% \\

  \text{Cooling COP} & 3.63 & 2.29 & -9.5\% \\

  \text{Condeser heat rejection (kW))} & 8.29 & 8.48 & +2.3\% \\

  \text{Compresssor inlet volume flow (m}^3\text{/h}) & 10.19 & 11.68 & +14.6\% \\

  \text{Compressor pressure ratio} & 3.626 & 3.49 & -3.75\% \\
  \hline
\end{array}
$$


Compared to the original R-134a system, the R-1234yf system has a 33.6% higher mass flow rate as a consequence of its' 25.2% smaller refrigeration effect. It has a 14.6% higher volumetric flow rate, which is a smaller increase than to the mass flow rate because of R-1234yf's smaller specific volume. 

If the compressor speed and volumetric efficiency were to stay the same between the two systems, the compressor would need to displace a 14.6% greater volume of refrigerant to maintain the same cooling capacity. This makes sense, as the volumetric flow rate also had to increase by 14.6%. The compressor also consumes 10.5% more power in this configuration with a 9.5% worse COP and 2.3% greater heat rejection. 

Both operating pressures change with the new refrigerant. The evaporator will need to handle a 2.9% greater pressure while the condenser pressure drops 1.3%. 

To convert the system, the compressor and expansion valves will definitely need replaced or redesigned. The compressor draws more power and has to pass more refrigerant, which means the current compressor is likely underspec. The expansion valve, too, will also need adapted to handle the higher volume flow rate. The system will also need larger refrigerant lines connecting the components. While they may be strong enough to handle the new pressures, the volume flow rate has increased such that they will inevitably need to be replaced with greater diameter tubes. 