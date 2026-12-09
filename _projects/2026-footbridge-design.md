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

The finished spreadsheet takes in an arbitrary set of joints at arbitrary coordinates and an arbitrary set of members with arbitrary start and end joints and cross sectional geometry and yields each member's force, stress, compressive factor of safety and buckling factor of safety, each node's vertical dispacement, and the total weight of the bridge. 

As mentioned previously, the force in each member was calculated using the matrix multiplication:

$$
{M^{-1}} \cdot ({F_{applied}} + {F_{weight}}) = F_{members}
$$

Where $$M$$ is the matrix defining the x and y directions of the forces between nodes, $$F_{applied}$$ is the matrix representing the load applied to the base of the structure, calculated using the tributary length approximation, $$F_{weight}$$ is the matrix representing the weight force on each joint approximated as half the weight of each member attached to that joint, and $$F_{members}$$ is the signed force value in each member. The last three columns of $$M$$ define where the pin and roller reactions act and last three rows of $$F_{members}$$ are the reaction magnitudes.


The initial bridge design I started with was a 3m tall warren truss with 3 members along the bottom like so:

![Drawing of initial bridge design.]({{ "/assets/images/Bridge1-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$


Each member was an I beam of width 10cm, depth 12cm, and flange and web thicknesses of 1cm:

![Drawing of initial I-beam design.]({{ "/assets/images/I-1-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$


I started with a warren truss as my cursory research indicated that it was the best, or at least a very good, design for dealing with distributed loads. I chose as bulky of an I-beam design as I did, as I reasoned that starting strong and then paring down would be a better strategy than starting weak and beefing up. 

This is a generic drawing of the bridge to make discussing the design process clearer. Joints are labeled as shown and members are named after their consitiuent joints (e.g. 1-5 is the member connecting joints 1 and 5).

![Labeled drawing of bridge design.]({{ "/assets/images/Bridge0-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$


The initial bridge design was, predictably, much stronger than necessary, with the factor of safety on all being ~70 or higher. This was expected and easily remedied by adjusting the I-beam geometry. Notably, though, members 2-6 and 3-6 weren't under very much stress at all. This was more worrisome than the high FOS, as it indicated the truss design wasn't well adapted for the load it was being subjected to. As such, my first modifications were entirely to the joint placement with the goal to make all four of the inner vertical members carry the same force.

I first tried lowering joints 5, 6, and 7 down by a meter. While this did lower FOS for all members, 2-6 and 3-6 still did not carry much load. I then tried lowering only the outer two upper joints by another meter, which did end up distributing the forces more equitably between 2-5, 2-6, 3-6, and 3-7. In this configuration, though, the 2-6 and 3-6 were actually carrying more load than 2-5 and 3-7. After a little bit of trial and error, the closest point to equilibrium I could find was with 5 and 7 1.075m above the base of the bridge. I ended up keeping  this configuration as my final design:

![Drawing of final bridge design.]({{ "/assets/images/Bridge2-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$

With the joint layout settled, I moved onto refining the materials and cross sectional geometries of the members. The bridge was originally made entirely of structural steel, but when I adjusted the dimensions of the I-beams to match the factor of safety, they ended up 1-2mm thick. This led me to using aluminum for all members except 2-5, 2-6, 3-6, and 3-7. 

1-2, 2-3, and 3-4 use aluminum I-beam with the following dimensions:

![Drawing of final I-beam design.]({{ "/assets/images/I-2-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$

2-5, 2-6, 3-6, and 3-7 use 5mm diameter steel wire.

1-5 and 4-7 use aluminum pipe with the following dimensions:

![Drawing of the first pipe final design.]({{ "/assets/images/P-1-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$

For 5-6 and 6-7 use aluminum pipe with the following dimensions:

![Drawing of the first pipe final design.]({{ "/assets/images/P-2-Model.png" | relative_url }}){: style="float: left; clear: left;"}

$$\text{________________________________________}$$



[Link to download the excel spreadsheet used in this project]({% link assets/resources/Portfolio-workbook.xlsx %})

This project was put together 100% by hand. No GenAI was used throughout the process of finishing this project.