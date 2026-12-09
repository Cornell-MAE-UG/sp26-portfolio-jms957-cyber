---
layout: project
title: MAE3270 Wrench Analysis
description: Redesign of a wrench
technologies: [Fusion360, ANSYS FEM]
---

**The Baseline Design:**

![Baseline wrench design]({{ '/assets/images/matlabBASELINE.png' | relative_url }})

![Wrench analysis photo 1]({{ '/assets/images/baselinestress.png' | relative_url }})

![Wrench analysis photo 2]({{ '/assets/images/baselinedeformation.png' | relative_url }})

Assumptions / methods for hand calculations: The wrench was seen as a cantilever beam model, with uniform crossection. The hook is fully clamped. The material is linear elastic and isotropic. 

Questions:

As seen above, hand calculations found a max deformation of 0.421inches. The FEM analysis came to 0.4282in. These values are pretty close, off by 0.001in. 

Additionally, the hand calculations found max stress of 35.56 ksi, whereas the FEM analysis found 76.157 ksi, which is a lot higher. This is since the max stress came from a stress concentration at the connection between the notch and the handle. Elsewhere, the stress is much lower, far closer to 35.56ksi than 76.157ksi. 

**Adjusted Design:**

The biggest design change turned out to be the length of the wrench and the switch to 17-4PH stainless steel to help with the failed crack growth criteria and increase the deflection. Additionally, this material came out to be cheaper than the baseline design.

![Baseline wrench design]({{ '/assets/images/closeupdated.png' | relative_url }})

![Wrench analysis photo 1]({{ '/assets/images/fullupdated.png' | relative_url }})

![Wrench analysis photo 2]({{ '/assets/images/updateddimensions.png' | relative_url }})

![Wrench analysis photo 2]({{ '/assets/images/bothhandcalcs.png' | relative_url }})

Material Used:

A form of stainless steel, I wanted to remain close to the typical wrench material and decided to go with 17-4HP Stainless Steel. This material is often known for its high strength, hardness, and fracture toughness, and is a common industrial material. Additionally, it is relatively cheap and recyclable.

Some of its relevant properties include:
v = 0.27

![17-4 PH steel price and physical properties]({{ '/assets/images/propertiesv2.png' | relative_url }})

![17-4 PH steel mechanical properties]({{ '/assets/images/propertiesv4.png' | relative_url }})

![17-4 PH steel impact and fracture properties]({{ '/assets/images/propertiesv5.png' | relative_url }})

Loads and Boundary Conditions (yellow and red coloring on prior photos above):

![Fixed support boundary condition]({{ '/assets/images/fixedsupport.png' | relative_url }})
Figure above: Fixed support boundary
![Applied force boundary condition]({{ '/assets/images/forceapplied.png' | relative_url }})
Figure above: Face of applied force

Maximum Normal Stress:

First photo includes close up of 0.005in mesh, and second photo was normal stress from the analysis with 0.05 mesh size. 

![Maximum normal stress close-up with 0.005-inch mesh]({{ '/assets/images/maxnormal.png' | relative_url }})

![Normal stress analysis with 0.05-inch mesh]({{ '/assets/images/normalstress.png' | relative_url }})

FEM Results:

Max deformation was 1.0548in. This aligns closely with the hand calculation value of 1.049

![FEM maximum deformation results]({{ '/assets/images/updateddeformation.png' | relative_url }})

![FEM maximum principal stress results]({{ '/assets/images/updatedstress.png' | relative_url }})

**Additional parameters:**
Weight: 1.02735lb
Cost: $3.39
Confirmed to be recyclable.

17-4PH does not need additional coatings or treatments to help with corrosion, so it already is pretty resistant. Additionally, the material is rather soft so it is able to be easily machined once treatment is finalized. 

The new design meets all SF requirements and constraints. 

**Design Reflection:**

1. What other environmental, economic, safety or aesthetic factors would you consider in
a design that you were going to manufacture and sell?

I would prioritize safety and comfort for using the drive. Right now, the design has a very long handle and would require some additional design changes to make the end holdable. Additionally, I would ensure that the wrench had undergone extensive testing such that small forces wouldn’t cause any cracking or unwanted bending. Environmentally, I would like to look into how much energy would be required to manufacture the wrench with one type of material vs. another. If some materials have health concerns, I would double check all industry standards to ensure no regulation breach. 

2. What additional information, knowledge and skills would you need to acquire to fully
design, cost and manufacture such a torque wrench?

To fully design a torque wrench, I would need to know the direct application of it and how certain it has to be. I would have to get very good at machining and heat treatments, as well as knowing how to handle certain tolerances. Knowledge of testing requirements and industry standards would also be necessary to fully understand my prototypes and help finalize a finished product.
Furthermore, I would require to know the labor rates and material quotes in order to gauge a price estimate. 

3. Beyond Google searching and AI queries, and if your job depended on it, how would
you go about acquiring the requisite knowledge and skills and where might you find
needed information?

I would first ask the higher ranked engineers in my job, to inquire about their advice or recommendations on textbooks to look into. Next, I would look into past design handbooklets the company had kept or any supplier handbooklets. For additional information, I would then reach out to the suppliers of the product and inquire with them about published data they have for others to look into.

Another great way to acquire more knowledge would be to repeatedly test the product you are inquiring about. If funds are available, I would start by building test plans to learn more about the topic. 

4. As you consider the above questions, why do you think that lifelong learning is es-
sential for engineers? How do you envision yourself approaching continuous learning
throughout your career?

Lifelong learning is quite essential as there are new, novel ideas coming out on a daily basis. In order to iterate and design a part to be up-to-date with the newest finds, engineers need to be consistently adapting and learning new methods. If not, products will fall behind. If an engineer decides to learn a new method after their current project/job, they will be far behind others who are both working and learning simultaneously. In my personal career, I see myself hearing about new ideas from coworkers, and hopefully working together to all understand the most recent updates. Hearing from multiple people with different understandings will help build my own.  


