<div align="center">

# 🚑 LifeSaver: VR-Based BLS Training System



### Learn. Practise. Evaluate. Immersive Basic Life Support training in Virtual Reality.

![Unity](https://img.shields.io/badge/Unity-2022.3.62f2_LTS-000000?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Scripting-512BD4?style=for-the-badge)
![XR Interaction Toolkit](https://img.shields.io/badge/XR_Interaction_Toolkit-VR-0A7EA4?style=for-the-badge)
![OpenXR](https://img.shields.io/badge/OpenXR-Runtime-A41E22?style=for-the-badge)

![URP](https://img.shields.io/badge/Render_Pipeline-URP-5C6BC0?style=flat-square)
![Meta Quest 3](https://img.shields.io/badge/Target-Meta_Quest_3-0467DF?style=flat-square&logo=meta&logoColor=white)
![Blender](https://img.shields.io/badge/3D-Blender-E87D0D?style=flat-square&logo=blender&logoColor=white)
![Build](https://img.shields.io/badge/Build-Windows_Executable-0078D4?style=flat-square)

**Special Recognition, IET × Nokia Hackathon 2026**

## 🎬 Prototype / Demo Video

Experience LifeSaver VR in action — immersive BLS training, CPR simulation, gamified learning and performance analysis.

[![Watch Demo](https://img.shields.io/badge/Watch_Prototype_Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://drive.google.com/file/d/1XHB2pQlPBfCDGCuYrTGbsFFGin9-HctB/view?usp=sharing)

[Getting Started](#getting-started) · [My Contributions](#my-contributions)

</div>
---

## Table of Contents

- [Overview](#overview)
- [Problem and Solution](#problem-and-solution)
- [Key Features](#key-features)
- [Training Modules](#training-modules)
- [Core Systems](#core-systems)
- [System Architecture](#system-architecture)
- [Application Workflow](#application-workflow)
- [Technology Stack](#technology-stack)
- [Technical Implementation](#technical-implementation)
- [Unity Scene Structure](#unity-scene-structure)
- [Getting Started](#getting-started)
- [My Contributions](#my-contributions)
- [Internship and Recognition](#internship-and-recognition)
- [Real-World Applications](#real-world-applications)
- [Limitations](#limitations)
- [Future Enhancements](#future-enhancements)
- [Medical Disclaimer](#medical-disclaimer)
- [Developer](#developer)
- [Acknowledgements](#acknowledgements)
- [Usage Rights](#usage-rights)

## Overview

**LifeSaver VR** is a Virtual Reality Basic Life Support (BLS) training simulator. It places learners in a simulated medical emergency where they can assess a virtual patient, simulate calling an ambulance, practise CPR-related actions and review their performance.

The application combines XR interaction, custom hand models, animation, gamification and post-session analysis. It was developed by a **four-member team** during an AR/VR development internship at **Fusion VR**.

## Problem and Solution

In emergencies such as sudden cardiac arrest, timely action matters. Yet BLS learning is often limited by:

- A heavy reliance on theory and demonstrations
- Practical sessions that depend on mannequins, equipment and instructors
- Few chances to practise independently
- Difficulty recreating emergency situations safely

**LifeSaver VR** offers a repeatable, interactive environment that complements instructor-led training. Learners take part in the response instead of only watching it, with no risk to real patients.

## Key Features

| Feature | What it does |
|---|---|
| **Two learning modules** | Separates guided Awareness from scored Practice |
| **Immersive environment** | Presents a 3D medical emergency scenario |
| **Map selection** | Provides the entry point and navigation into training |
| **Virtual patient** | Supports responsiveness assessment and interaction |
| **Emergency call** | Simulates calling an ambulance |
| **CPR interaction** | Simulates chest compression-related actions |
| **Custom hands** | Blender-modelled hands with Unity animations |
| **Scoring and timer** | Tracks successful events and time |
| **Module Analysis** | Summarises performance after training |

## Training Modules

### Awareness Module

A guided introduction for beginners. The focus is learning rather than competition.

| Activity | Learning goal |
|---|---|
| Emergency awareness | Recognise the simulated situation |
| Responsiveness check | Understand why the patient is assessed |
| Calling for help | Simulate contacting emergency medical services |
| CPR awareness | Become familiar with CPR-related steps |
| Patient interaction | Learn how to interact with the virtual patient |

### Practice Module

A gamified session where learners apply what they have learned.

1. Assess the virtual patient's responsiveness.
2. Simulate an ambulance call.
3. Perform CPR-related interactions.
4. Earn points for designated successful events.
5. Review the results in Module Analysis.

## Core Systems

### CPR Interaction

Virtual hand models, XR input, patient interaction areas, animation states and C# logic work together to simulate CPR-related actions and connect them to training progress.

> **Note:** The simulator responds to virtual interactions. It does not claim to measure physical compression force, compression depth or clinical CPR proficiency.

### Gamification and Scoring

Designated successful events award **+20 points**, giving learners immediate, measurable progress and a reason to try again.

### Timer

The timer records training-related time, including **CPR time**, which appears in the final analysis.

### Module Analysis Dashboard

| Metric | Description |
|---|---|
| **Accuracy (%)** | Application-defined measure of training performance |
| **CPR Time** | Time recorded during CPR-related activity |
| **Score** | Points earned from successful events |
| **Grade** | Classification based on application logic |
| **Expertise Level** | Application-defined performance category |

These are simulation metrics, not a certification of medical competency.

## System Architecture

A logical view of the application, not a script-level dependency diagram.

```mermaid
graph TD
    A[Meta Quest 3] --> B[XR Interaction Toolkit]
    B --> C[C Sharp Application Logic]
    C --> D[Virtual Environment]
    C --> E[Hand Animation System]
    C --> F[Score and Timer]
    C --> G[VR User Interface]
    F --> H[Module Analysis Dashboard]
```

## Application Workflow

The learning path follows **Learn → Interact → Practise → Evaluate**.

```mermaid
graph TD
    A[Launch LifeSaver VR] --> B[Map Selection]
    B --> C{Select Module}
    C --> D[Awareness Module]
    C --> E[Practice Module]
    D --> F[Guided Learning]
    F --> E
    E --> G[Patient Assessment]
    G --> H[Ambulance Calling]
    H --> I[CPR Interaction]
    I --> J[Score and Timer]
    J --> K[Module Analysis]
    K --> L[Performance Feedback]
```

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Engine | Unity 2022.3.62f2 LTS | Simulation development |
| Language | C# | Interactions, scoring, timers and navigation |
| Rendering | Universal Render Pipeline | Lighting and visual presentation |
| XR | XR Interaction Toolkit | VR interaction and XR UI |
| XR runtime | OpenXR | Headset runtime integration |
| 3D modelling | Blender | Custom hand models |
| Animation | Unity Animator | Animation states and transitions |
| Interface | Unity UI and Event System | Menus, buttons and results |
| Target device | Meta Quest 3 | VR hardware |
| Distribution | Windows standalone build | Executable delivery |

## Technical Implementation

| Concept | Application in LifeSaver VR |
|---|---|
| **Component-based design** | Behaviour attached to Unity GameObjects |
| **Event-driven programming** | VR interactions trigger C# logic |
| **State management** | Controls training progress and animation states |
| **Scene management** | Moves users between parts of the application |
| **3D asset pipeline** | Hands modelled in Blender and integrated into Unity |
| **Spatial UI/UX** | Menus and buttons designed for use in VR |
| **Performance tracking** | Training events feed score, time and analysis |

```mermaid
sequenceDiagram
    participant U as Learner
    participant X as XR System
    participant L as Application Logic
    participant S as Score and Timer
    participant I as VR Interface

    U->>X: Perform VR interaction
    X->>L: Trigger interaction event
    L->>S: Update performance metrics
    L->>I: Display training feedback
```

## Unity Scene Structure

| Scene | Role |
|---|---|
| `Map` | Initial scene for map selection and navigation |
| `FirstModule` | Training scene |
| `SampleScene` | Additional simulation scene |

## Getting Started

### Run the Windows Build

**Requirements:** a Windows PC and a compatible VR headset with its OpenXR runtime. For Meta Quest 3, this is typically a PC connection through Meta Quest Link.

1. Extract the complete build.
2. Keep the executable and its supporting folders together.

```text
BLS_VR/
├── Bismillah.exe
├── Bismillah_Data/
├── MonoBleedingEdge/
└── other Unity runtime files
```

3. Connect the headset and make sure the OpenXR runtime is active.
4. Run `Bismillah.exe`.
5. Use Map Selection to enter training.

## My Contributions

**Shamira Shaheen S, AR/VR Developer Intern, Fusion VR**

I worked as part of a four-member team. My contributions centred on the interface, hands, interaction and navigation:

| Area | My contribution |
|---|---|
| **VR UI** | Designed and implemented interactive interfaces in Unity |
| **3D hands** | Modelled custom hands in Blender and integrated them into Unity |
| **Animation** | Configured animation controllers, states and transitions |
| **CPR interaction** | Contributed to the simulated CPR functionality |
| **XR interaction** | Integrated interaction behaviour in the VR environment |
| **Navigation** | Implemented buttons, their actions and scene navigation |
| **Delivery** | Helped integrate team components, produce the build and demonstrate the project |

## Internship and Recognition

**Fusion VR, AR/VR Developer Intern** (June 2–30, 2026)
Hands-on experience in XR interaction design, 3D asset integration, healthcare simulation and collaborative development.

**IET × Nokia Hackathon 2026, Special Recognition** (October 4, 2026, Chennai)
LifeSaver VR received special recognition at the hackathon.

## Real-World Applications

These are potential uses, not existing deployments.

- Supplementary awareness training for medical and nursing students
- BLS awareness programmes in schools and colleges
- Workplace safety and emergency preparedness sessions
- Orientation before hands-on training with an instructor and mannequin

## Limitations

- Requires compatible VR hardware
- Cannot reproduce the physical resistance of a patient or CPR mannequin
- Does not measure verified compression force or depth
- Performance results are simulation-based, not certified assessments
- Training effectiveness has not been clinically validated

## Future Enhancements

The following are **not yet implemented**.

- [ ] AED training simulation
- [ ] Haptic feedback
- [ ] Advanced CPR analytics with suitable hardware
- [ ] AI-assisted virtual instructor and adaptive difficulty
- [ ] Voice interaction and multilingual support
- [ ] Multiplayer emergency response training
- [ ] Additional emergency scenarios
- [ ] Progress history and instructor dashboard
- [ ] Standalone headset deployment
- [ ] Validation with qualified medical professionals

## Medical Disclaimer

> **LifeSaver VR is an educational prototype.** It is not a medical device and does not replace certified BLS or CPR training, professional instruction or current official resuscitation guidelines. Do not rely on its scores as proof of competency. In a real emergency, contact your local emergency services immediately and follow the dispatcher's instructions.

## Developer

**Shamira Shaheen S**
B.E. Computer Science and Design, Sona College of Technology

[![GitHub](https://img.shields.io/badge/GitHub-Shamira2102-181717?style=for-the-badge&logo=github)](https://github.com/Shamira2102)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Shamira_Shaheen-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/shamirashaheen/)
[![Email](https://img.shields.io/badge/Email-Contact_Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:shamirarahim05@gmail.com)

## Acknowledgements

- **Fusion VR**, for the internship during which this project was developed
- **My project teammates**, for their collaboration
- **IET and Nokia**, for the hackathon platform and recognition
- The **Unity**, **OpenXR** and **Blender** communities for their tools and documentation

## Usage Rights

No open-source license is granted. Project code and assets may be subject to the rights of Fusion VR and the contributors. Please obtain permission before reusing or redistributing them.
