---
layout: project
title: Pedestrian Footbridge Design
description: MAE 2020 Portfolio Project
technologies:
  - Fusion360
  - Excel
featured: false   # change to true to always show this project on your home page
image: /assets/images/bridge-render-zoomed.png
imagealt: Line plot titled "Analysis of Standard Functions" showing sin(x), cos(x) and 0.1*tan(x) for x from 0 to 10
---

<!-- > 📄 **Example page.** Replace all of it with your own project. The Latin text below is -->
<!-- > filler, here to show what a finished page looks like. -->

For my MAE 2020: Statics and Mechanics of solids course, I designed and analyzed a truss for hypothetical use as a pedestrian footbridge. The requirements were as follows:

$$

\begin{array}{lr}
  \hline
  \text{Parameter} & \text{Specification} \\
  \hline
  \text{Bridge Span}& 12 \text{ m} \\

  \text{Truss Height}& 2.0-3.0 \text{ m}  \\

  \text{Bridge Width}& 2.0 \text{ m}  \\

  \text{Maximum Vertical Load}& 30 \text{ kN}\\

  \text{Minimum Factor of Safety}& 2.0 \\

  \text{Maximum Allowable Vertical Deflection}& 25 \text{ mm}  \\

  \text{Support Conditions}& \text{Pin and roller}  \\

  \text{Structural Configuration} & \text{Planar, pin-jointed truss} \\

  \hline
\end{array}
$$

The bridge must also be symmetrical along its midspan and both sides of the bridge must be identical. We are to model the vertical load as a constant load across the length of the bridge with a total value of 30kN distributed symmetrically to either side.

These assumptions mean that I can design one side of the bridge and simulate it under half the total load and then mirror it to th other side to get a bridge capable of handling the full load.

My first instinct about this project was that developing a tool to model the bridge would make revising and optimizing the design quicker, less error prone, and more efficient when compared to doing the math by hand each time. 

I decided to use excel as the platform for the tool for a couple of reasons: First, I was planning to use matrix multiplication to model the truss and loads, and excel is essentially designed for those calculations. Second, routing the forces into an arbitrary set of secondary analysis calculations was easy to do as technical debt accumulates rather slowly in excel when compared to equally hastily developed python tools, for example.

The initial bridge design I started with was a 3m tall warren truss with 3 members along the bottom like so:

Each member was an I beam of width 10cm, depth 12cm, and flange and web thicknesses of 1cm:

I started with a warren truss as my cursory research indicated that it was the best, or at least a very good, design for dealing with distributed loads. I chose as bulky of an I-beam design as I did, as I reasoned that starting strong and then paring down would be a better strategy than starting weak and beefing up.