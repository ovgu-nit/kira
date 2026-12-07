---
layout: home
title: "KIRA – AI-based Robotic Assistance in Interventional Radiology"
description: " "
background: /assets/theme/images/title-img.png
permalink: /
---
<!-- # KIRA -->

# Home

## Vision

KIRA develops an autonomous, mobile robotic assistant designed to support interventional radiologists during routine and emergency image-guided procedures. Modeled after the role of the assisting scrub nurse, the robot takes over logistical tasks in the intervention room. It navigates safely among staff, patients, and moving imaging systems. The robot recognizes the interventionalist's needs and provides instruments, medical devices, and consumables at the right moment.

The impetus for the project came from the critical shortage of qualified medical staff, particularly in 24/7 operations and emergency care. It also came from insights into hospital workflows gained during the SARS-CoV-2 pandemic and from the acute care of victims of the December 20, 2024, Christmas market attack (mass casualty incident) at the University Hospital Magdeburg. KIRA therefore strengthens critical medical infrastructure and the resilience of regional hospitals in Saxony-Anhalt.

The project is a joint effort between the Department of Radiology and Nuclear Medicine (KRN) at University Medicine Magdeburg, the project leader, and the Neuro-Information Technology (NIT) group at Otto-von-Guericke University Magdeburg.

### Robotic Assistance for Image-Guided Interventions

Minimally invasive radiological interventions take place in an operating-room-like environment designed for humans and imaging systems, not autonomous robots. The room is highly dynamic. The interventionalist, the patient under local anesthesia, medical assistants and, if required, anesthesia staff move constantly, as do mobile systems such as the CT gantry and the angiography system. Instruments are continuously requested, handed over, held, and put back, all while maintaining sterility.

The German Society for Interventional Radiology's (DeGIR) quality registry documents approximately 200,000 interventions per year in around 300 institutions. Currently, none of these institutions use autonomous systems, and interventional care remains highly staff-intensive everywhere. KIRA aims to bridge this gap by conducting market-oriented research on integrating AI-assisted robotic systems into interventional radiology.

### Key Technologies

![KIRA key technologies]({{ '/assets/theme/images/kira-overview.png' | relative_url }})

- **Autonomous Navigation:** SLAM algorithms continuously update a semantic map of dynamic intervention rooms and adapt trajectories in real time, even when the CT or angiography system moves.
- **Object Detection and 6D Pose Estimation:** Robust recognition of medical devices, such as catheters and needles, under heavy occlusion by sterile staff and in changing lighting conditions, trained using simulated data from fast, low-cost, photorealistic 3D models of real objects.
- **Intention Recognition:** Role-based interpretation of sterile and non-sterile assistance, as well as prediction of human motion and interactions in multi-party environments, based on body pose, gaze direction, and facial expressions.
- **Task Recognition and Reasoning:** Detection and handling of relevant tasks through 3D image processing and information fusion (knowledge-based reasoning), complemented by flexible dialogue systems.
- **Safe Collaboration:** Safety features for collaborative scenarios in which the robot prioritizes people and preserves sterility, and computationally efficient AI on affordable sensors for scalable, 24-hour operation.

### From Proof of Concept to Minimum Viable Product

The developed methods are first integrated into a proof of concept, and then into a near-market demonstrator or minimum viable product (MVP). Development and evaluation occur in a real-world laboratory: the ERDF-funded "Interventional CT with Robotics" research suite at the KRN. This suite comprises two angiography systems, one of which is robot-based, as well as a sliding-gantry CT that can be moved between intervention rooms.

All work packages are accompanied by acceptance research involving interventional radiologists with varying levels of experience. The results of this research are fed back into the development process, ensuring that clinical expertise shapes the system from the beginning.

| Work Package | Content |
|---|---|
| WP 1 | Requirements analysis of the clinical interventional workflow, design of the robotic system, and setup in the real-world laboratory |
| WP 2 | Object detection and identification with 6D pose estimation under heavy occlusion, a synthetic object dataset based on real medical devices, and robust grasp trajectory planning |
| WP 3 | Real-world datasets of the environment, poses, and hand actions from clinical interventions; autonomous navigation in highly dynamic environments |
| WP 4 | Role-based intention recognition for sterile and non-sterile assistance, human-object interactions, and prediction of interactions in multi-party environments |
| WP 5 | Recognition and handling of relevant tasks through 3D image processing and information fusion (knowledge-based reasoning) |
| WP 6 | Safety features for collaborative scenarios |
| WP 7 | Integration of the developed methods into the MVP and its evaluation |

### Transfer to the Region

The MVP facilitates the direct transfer of knowledge to small and medium-sized enterprises in Saxony-Anhalt, supporting a regional innovation ecosystem for medical robotics. Where data protection permits, collected data will be made available in public databases, and results will be published in international journals and at conferences. Findings will also inform teaching, theses, and internships.

## News
