---
layout: project
title: Torque wrench design
description: The goal of this project was to design a non-ratcheting torque wrench, meeting several specific design conditions. I ran through multiple designs, changing the material and dimensions using matlab code. Then I used autodesk fusion to CAD a model of the best design and created a Finite Element Model (FEM) of this design in ANSYS. Finally I compared the calculated results with the FEM. 
technologies: [MATLAB, ANSYS FEM, autodesk fusion]
image: /assets/images/function-graph.png
---

[View the project]({{ '/assets/css/wrench.pdf' | relative_url }})

<div style="text-align:center; margin:1.5em 0;"><img src="/fa25-portfolio-mcharlottehuber/assets/images/wrenchfigure1.png" alt="Deflection map over handle width and thickness" style="max-width:80%; height:auto;"><p style="margin-top:6px; font-size:0.9em;">

5.1 The Baseline Design
5.1.1 Results
1. Results from hand calculation of base design showing maximum normal stress (any-where) and deflection of the load point.

Material: M42 Steel
dimensions: 
* length: 16in 
* width: 0.45 in
* thickness: 0.5 in
Load point deflection: 0.421 in
Maximum normal stress: 35.56 ksi

safety factor for strength: 10.4
safety factor for crack growth: 1.06
safety factor for fatigue: 4.22


2. Results from FEM calculation of base design. From the FEM find the maximum normal stress (anywhere) and deflection of the load point.

<img width="2752" height="1045" alt="image" src="https://github.com/user-attachments/assets/images/wrenchfigure1.png" />


Figure 1: maximum normal dress on base case torque wrench

![photo](/fa25-portfolio-mcharlottehuber/assets/images/wrenchfigure1.pgn)

Figure2: Max deflection of the point load:

5.1.2 Questions
1. How do the FEM and hand calculated maximum normal stresses compare? If they
differ significantly, why?

2. How do the FEM and hand calculated displacements compare? If they differ, why?

5.2 Your Design
5.2.1 Results
Hand calculations for our design 

Material: Aluminum 7075-T6
dimensions: 
* length: 21in 
* width: 0.4 in
* thickness: 1.15 in
Load point deflection: 1.438 in
Maximum normal stress: 19.57 ksi

safety factor for strength: 3.4
safety factor for crack growth: 3.12
safety factor for fatigue: 1.53

1. Image(s) of CAD model. Must show all key dimensions.

2. Describe material used and its relevant mechanical properties.
Mechanical Properties of Aluminum 7075-T6
* Young’s modulus (E) = 10 × 10⁶ psi
* Poisson’s ratio (ν) = 0.33
* Yield strength (Sᵧ) = 66.7 × 10³ psi
* Fracture toughness (KIC) = 24.2 × 10³ psi·√in
* Fatigue strength (Sfatigue) at 10⁵ cycles = 30 × 10³ psi

3. Diagram communicating how loads and boundary conditions were applied to your FEM Model.


figure3: load on the wrench 


Figure4: zero displacement boundary conditions applied 

4. Contour plot of maximum normal stress from FEM


Figure5: Maximum Normal Stress


Figure6: Load Point deflection


Figure7: Safety factor for crack growth 


Figure8: Safety factor for strength


Figure9: safety factor for fatigue


5. Summarize results from FEM calculation showing maximum normal stress (anywhere) and load point deflection. 

The results from the FEM calculation show that the maximum normal stress in the handle is about 9ksi (if we disregard the maximum stress in the attachment point as it is not part of our design and it was difficult to model due to restrictions in ansys). This maximum normal stress lies under the value calculated in the hand calculations (19.57ksi). 
The maximum load point deflection from the FEM calculation is 1.3465 in, which is slightly lower than the deflection value from the hand calculations but still meets the requirement of 1in deflection. 

6. Give weight in lb, cost in USD and summarize recyclability, machinability and corrosion resistance of your design.

Weight: 0.99lb
Material cost: $2.83
Aluminium 7075-T6 is recyclable, has excellent corrosion resistance and good machinability.   

5.2.2 Reflection
This design would clearly be just a first step. A lot of other factors would come into the process and a lot to know. Address the questions below with a few lines for each question.

1. What other environmental, economic, safety or aesthetic factors would you consider in a design that you were going to manufacture and sell?

In a design that would be manufactured and sold, environmental considerations that would have to be taken into account are if the material is recyclable and if manufacturing the product causes a lot of harm to the environment. Economic considerations include that the design must be cheap to design while still remaining structurally sound in order to make a profit. Safety considerations include that the wrench should have rounded edges, as sharp edges could cause users to get cut. Aesthetic considerations include the dimensions of the wrench, ensuring that it is easy to grip and easy to use. 


2. What additional information, knowledge and skills would you need to acquire to fully design, cost and manufacture such a torque wrench?

3. Beyond Google searching and AI queries, and if your job depended on it, how would you go about acquiring the requisite knowledge and skills and where might you find needed information?

4. As you consider the above questions, why do you think that lifelong learning is essential for engineers? How do you envision yourself approaching continuous learning throughout your career?


4) being exposed to many different good and especially bad designs is important. The range of designs teach you to look out for things you wouldn’t know to look for unless you have seen designs fail because of a small mistake. I envision myself continuously learning through exposing myself to many different projects and gaining hand on experience


 
￼
 
￼
 
￼
 
￼
 
￼
 
￼
 
￼
 
￼
 
￼


