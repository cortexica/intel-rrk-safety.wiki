# Real-time PPE Monitoring on the Edge
powered by the latest ultra-low-power high-performance [Intel Myriad X VPU](https://www.movidius.com/myriadx)

[Martin Peniak, PhD](http://www.martinpeniak.com) — [Innovation Department](https://www.cortexica.com/research-innovation/)  
martin@cortexica.com

## Abstract
Personal Protective Equipment (PPE) is the equipment that protects the user against health or safety risks. Not wearing PPE dramatically increases the chances of injuries and in many situations also of financial losses due to fines for injuries and death of workers as well as contamination caused by not wearing gloves, hairnets, shoe covers, etc. Recent advancements in edge computing hardware coupled with ever more efficient software have enabled novel solutions with the potential to prevent injuries, save lives as well as money and time. This document describes the world’s first edge compute solution for PPE ingress and real- time PPE compliance monitoring.

<p align="center">
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/stats.png"/> 
</p>

## Introduction
Cortexica has been at the forefront of the machine vision revolution. We have reverse-engineered parts of the human visual cortex, which allowed us to develop a powerful image search engine nowadays widely used to solve many real-world problems. Partnering with various world-leading businesses allows us to identify numerous real-world problems that can be addressed by applying machine vision methods. Some of the solutions to these problems are often very specific while others are widely applicable and have the potential to save lives. Probably the best example of this is our family of solutions designed for PPE ingress and real-time PPE compliance monitoring (see Figures 1 and 2).

PPE is designed to protect users from serious injuries or illnesses resulting from a physical, mechanical, electrical, chemical or radiological contact. The importance of PPE is paramount because it serves as the last line of defence against an injury or death. Unfortunately, studies have demonstrated that 98% of workers said they have seen others not wearing PPE when they should have been and 30% of those said this happens regularly. Head injuries, constituting 9% of all injuries, can be fatal and yet 84% of these were caused by not wearing a helmet [1]. Most of these injuries could have been prevented had there been a system in place that would continuously monitor for PPE compliance.

Recent advancements in edge computing gave raise to novel applications designed to process data right at its source effectively minimising latency and allowing real-time processing. This paper presents a solution for PPE ingress and compliance monitoring that runs in real-time and entirely on the edge.

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/access_control.jpg"/> 
</figure>

*Fig.1 - Cortexica PPE ingress solution installed at Axis Experience Centre, Madrid. This solution detects if a person is wearing a helmet and a high visibility jacket. A person is only allowed to enter a workplace once all the PPE checks have been approved.*

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/continuous_monitoring.png"/> 
</figure>

*Fig.2 - Cortexica real-time PPE compliance monitoring solution installed at Axis Experience Centre, Madrid. This solution is continuously scanning workplace and raises an alarm if a person is not wearing a helmet and a high visibility jacket. The scanning is done using Axis pan/tilt/zoom (PTZ) camera and Axis radar capable of detecting motion within 50 meters range. The radar detects motion and then automatically moves the camera to the point of interest.*

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/pharma-ppe.jpg"/> 
</figure>

*Fig.3 - Cortexica PPE ingress solution designed for a pharmaceutical company. This solution detects if an employee is wearing boots, overall, gloves, hairnet, beardnet, head cover and transparent glasses. An employee is only allowed to enter a workplace once all the PPE checks have been approved.*

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/iotswc.JPG"/> 
</figure>

*Fig.4 - Cortexica was the first and only company to present a working demonstration utilising the latest Intel Myriad X VPU. This image shows one of our AI Safety (PPE) demos at the Intel booth. The second demo was installed at AAEON (Asus asoc.) stand.*

## Development Kit Overview
It takes more than algorithms to deliver an AI driven product that solves a real-life problem. Working in partnership with UP we have developed UP Squared AI Edge-PPE monitoring, a development kit (see Figure 5) for health and safety professionals to create proof of concepts (POC) to full blown AI applications ready for live deployment. The development kit offers the following:

* Real-time video analysis with advanced algorithms and machine learning to ensure employees are wearing the correct PPE for their working environment
* Parallel detection of PPE, Face, Person, and Body parts leveraging CPU, GPU and VPU processors
* Powered by the latest ultra-low-power high-performance Intel Myriad X VPU (see Figures 6 and 7)
* Single image mode
* Real-time mode
* Made for POCs

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/ppe-rrk.jpg"/> 
</figure>

*Fig.5 - The PPE monitoring development kit is available to purchase as an off-the-shelf solution, complete with hardware and software configuration, and detailed step-by-step guides to help you start prototyping your next AI monitoring or video surveillance project. For health and safety professions, this development kit assists the creation of a PPE monitoring system, and for industries at large, an AI driven surveillance application.*

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/myriad-x.jpg"/> 
</figure>

*Fig.6 - The AI CORE X is powered by the recently released Intel® Movidius Myriad X, a third-generation vision processing unit (VPU) that is the first in its class to include a Neural Compute Engine – a dedicated hardware accelerator for deep neural networks, trainable with industry-standard tools.*

<figure>
<img src="https://raw.githubusercontent.com/cortexica/intel-rrk-safety/master/whitepaper/images/myriad-x.png"/> 
</figure>

*Fig.7 - Myriad™X features the all-new Neural Compute Engine - a purpose-built hardware accelerator designed to dramatically increase performance of deep neural networks without compromising the low power characteristics of the Myriad VPU product line. Featuring an array of MAC blocks and directly interfacing with the intelligent memory fabric, the Neural Compute Engine is able to rapidly perform the calculations necessary for deep inference without hitting the so-called "data wall" bottleneck encountered by other processor designs. Combining the neural network performance of the 16 proprietary SHAVE cores with the neural compute engine, Myriad X delivers 10X the performance compared to previous generations.*

## Software
This section provides a detailed description of the software architecture, its components and their integration through the REST API.

<figure>
<img src="https://github.com/cortexica/intel-rrk-safety/blob/master/whitepaper/images/arch.jpg"/> 
</figure>

*Fig.8 - Software architecture diagram showing the PPE service and the demo sample. The PPE service receives an image and a JSON specifying simple options and returns a JSON with detection results containing bounding boxes, corresponding object classes and the time in milliseconds that it took to run a single inference.*

## References
[1] U.S. Department of Labor, Bureau of Labor Statistics, Accidents Involving Head Injuries, Report 605, (Washington, D.C., Government Printing Office, July 1980) p. 1