---
layout: project
title: MAE3270 Wrench Analysis
description: Redesign of a wrench
technologies: [Fusion360, ANSYS FEM]
imagealt: Baseline wrench design
---

The Baseline Design:

![Baseline wrench design]({{ '/assets/images/matlabBASELINE.png' | relative_url }})

![Wrench analysis photo 1]({{ '/assets/images/baselinestress.png' | relative_url }})

![Wrench analysis photo 2]({{ '/assets/images/baselinedeformation.png' | relative_url }})


Questions:

As seen above, hand calculations found a max deformation of 0.421inches. The FEM analysis came to 0.4282in. These values are pretty close, off by 0.001in. 

Additionally, the hand calculations found max stress of 35.56 ksi, whereas the FEM analysis found 76.157 ksi, which is a lot higher. This is since the max stress came from a stress concentration at the connection between the notch and the handle. Elsewhere, the stress is much lower, far closer to 35.56ksi than 76.157ksi. 

Adjusted Design:


![Baseline wrench design]({{ '/assets/images/closeupdated.png' | relative_url }})

![Wrench analysis photo 1]({{ '/assets/images/fullupdated.png' | relative_url }})

![Wrench analysis photo 2]({{ '/assets/images/updateddimensions.png' | relative_url }})


![Fixed support boundary condition]({{ '/assets/images/fixedsupport.png' | relative_url }})

![Applied force boundary condition]({{ '/assets/images/forceapplied.png' | relative_url }})