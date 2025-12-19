**Project Meeting History - UCLM Library Management System**

This document tracks all team meetings for the ISO24-ISO2-C01 project, documenting decisions, deliverables, and progress throughout the development lifecycle.

---

## Meeting 1: Project Kickoff & Requirements Review
***


**Date:** October 21, 2025  
**Time:** 19:00 - 19:30  
**Location:** Online (Microsoft Teams) 

**Attendees:**
- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 

**Objectives:**
- Review project statement and initial requirements
- Establish team roles and responsibilities
- Define communication and meeting schedule

**Meeting Summary:**

This was our inaugural meeting where we established the foundation for the project. The team conducted a comprehensive review of the project statement for the UCLM Library Management System. We examined both functional and non-functional requirements that had been prepared beforehand, and the consensus was that they were well-structured and complete.

The discussion focused on organizing our workflow and distributing responsibilities based on each member's technical expertise. We agreed on a structured approach with clearly defined roles to ensure efficient collaboration.

**Key Decisions:**
- Approved initial requirements document pending minor refinements
- Established weekly meeting schedule for continuous progress tracking
- Assigned specialized roles based on team members' skills

**Role Distribution:**
- **Coordinator:** Francisco Javier Yébenes Cazallas
- **Secretary:** Mohamed Amin El Harradji Aoury
- **GitHub Experts:** Alejandro Ortega Moreno, Ece Mina Örenler
- **Maven Experts:** Martín García Nieto Rodríguez, Javier Sobrino Ocaña, Inci Öcal

**Next Meeting:** October 27, 2025  
**Next Phase:** Requirements finalization and GitHub setup

---

## Meeting 2: Requirements Documentation & GitHub Configuration

**Date:** October 27, 2025  
**Time:** 11:00 - 12:00  
**Location:** Online (Microsoft Teams)

**Attendees:** 
- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 


**Objectives:**
- Finalize requirements documentation
- Resolve GitHub connectivity issues
- Begin use case analysis

**Review of Previous Commitments:**
- ✅ GitHub connection explained and configured (led by Alejandro Ortega Moreno)
- ✅ Requirements document created and uploaded

**Deliverables:**
- **Requirements Document:** [View File](https://github.com/user-attachments/files/23373886/Requirements.docx)

**Meeting Summary:**

This session focused on two critical areas: technical infrastructure and requirements analysis. Alejandro led a comprehensive walkthrough of GitHub setup, ensuring all team members could successfully connect to the repository and understand the version control workflow.

We then transitioned to analyzing the requirements document in detail, discussing how each requirement would translate into specific use cases. This groundwork was essential for beginning the use case diagram development.

**Key Decisions:**
- All GitHub access issues resolved
- Requirements approved for use case development
- Agreed on deadline for use case diagram completion

**New Commitments:**
- Complete use case diagram before October 30, 2025
- Begin initial scheduling and planning activities

**Next Meeting:** October 30, 2025  
**Next Phase:** Use case diagram validation and functional mapping

---

## Meeting 3: Use Case Diagram Review & Priority Assignment

**Date:** October 30, 2025  
**Time:** 10:00 - 12:00  
**Location:** Online

**Attendees:**
- Francisco Javier Yébenes Cazallas
- Mohamed Amin El Harradji Aoury
- Martín García Nieto Rodríguez
- Alejandro Ortega Moreno
- Javier Sobrino Ocaña

**Objectives:**
- Validate use case diagram
- Create mapping between functional requirements and use cases
- Establish priority levels for use cases

**Review of Previous Commitments:**
- ✅ Use Case Diagram completed: [View File]
- ✅ Updated Requirements Document: [View File](https://github.com/user-attachments/files/23401665/Requirements.2.docx)

**Meeting Summary:**

This was a pivotal meeting where we established the relationship between requirements and use cases. We conducted a thorough review of the use case diagram to ensure it accurately represented all system functionalities and validated its consistency with our requirements.

A significant outcome was the creation of the Functional Requirements to Use Cases mapping. Since our system architecture includes both client and server applications, we determined that each functional requirement corresponds to two use cases—one for each side of the system.

We implemented a priority-based approach using a 1-3 scale (1 = High, 2 = Medium, 3 = Low). Priority assignments followed CRUD logic, with higher priority given to operations essential for data creation and modification, as these form the foundation for all other system operations.

**Key Decisions:**
- Use case diagram validated and approved
- Dual use case mapping established (client + server for each requirement)
- Priority levels assigned using CRUD-based methodology
- Higher priority given to create/modify operations over read/delete operations

**Mapping Examples:**

![Functional Requirements Mapping](https://github.com/user-attachments/assets/1d3f1b2f-ded1-4360-aae1-59a40f4bf5d4)

![Priority Assignment Matrix](https://github.com/user-attachments/assets/1567dca8-281f-4e14-bde5-24ce076775a9)

**Next Meeting:** November 6, 2025  
**Next Phase:** Client-Server architecture refinement and effort estimation

---

## Meeting 4: Architecture Definition & Effort Estimation

**Date:** November 6, 2025  
**Time:** 17:00 - 19:30  
**Location:** Online

**Attendees:** 

- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 


**Objectives:**
- Formalize client-server architecture
- Reorganize requirements with proper numbering
- Complete effort estimation for all use cases

**Meeting Summary:**

This extended session addressed three critical aspects of our project planning. First, we identified that our functional requirements lacked systematic numbering, making them difficult to reference in discussions and documentation. We resolved this by reorganizing requirements and assigning clear numerical identifiers grouped by actor.

**1. Requirements Reorganization**

The team implemented a structured numbering system for all functional requirements, organizing them by actor type to improve clarity and traceability. This reorganization made it significantly easier to reference specific requirements in our use case mappings and future documentation.

**2. Client-Server Architecture Formalization**

We confirmed and documented our commitment to a **Client-Server architecture**, which provides several key advantages:
- Multi-device support
- Enhanced maintainability
- Better scalability
- Clear separation of concerns

This architectural decision reinforced our approach of creating dual use cases (client and server) for each functional requirement. We developed two separate, detailed use case diagrams:

**Deliverables:**
- **Client Use Case Diagram:** [Open Client Use Case Diagram (VPP)]
- **Server Use Case Diagram:** [Open Server Use Case Diagram (VPP)]

**3. Priority and Effort Estimation**

The entire team participated in a collaborative review of all functional requirements. For each use case (both client and server versions), we:
- Assigned priority levels (1 = High, 2 = Medium, 3 = Low)
- Estimated development effort in hours
- Documented assumptions and dependencies

**Complete Documentation:**
- **Mapping Tables:** [THEORETICAL-WORK → Exercise 1](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/THEORITICAL-WORK#exercice-1)
- **Estimation Tables:** [View Excel File](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx)

**Visual Reference:**

![Estimation Overview](https://github.com/user-attachments/assets/4ac37b14-54cf-4348-9922-4357174b5fed)

**Client Application Effort Estimation:**
![Client Estimation](https://github.com/user-attachments/assets/7fd3b997-76c3-4526-a8ad-bfbecd80dccd)

**Server Application Effort Estimation:**
![Server Estimation](https://github.com/user-attachments/assets/9547d81c-f5eb-40c6-a614-734e907ca2d6)

**Key Decisions:**
- Requirements renumbered and organized by actor
- Client-Server architecture formally documented
- Complete effort estimation for all 27 iterations
- Priority levels validated by entire team

**Next Meeting:** November 12, 2025  
**Next Phase:** Finalize theoretical work and plan iteration schedule

---

## Meeting 5: Theoretical Work Completion & Iteration Planning (In-Person)

**Date:** November 11, 2025  
**Time:** 17:00 - 20:00 (3-hour intensive session)  
**Location:** In-Person Meeting

**Attendees:** 

- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 


**Objectives:**
- Complete all remaining theoretical work components
- Finalize iteration mapping and project schedule
- Develop PUD strategy and cost analysis
- Prepare Configuration and Quality Management documents

**Meeting Summary:**

Recognizing we were behind schedule, the team committed to an intensive 3-hour in-person session to complete all theoretical work deliverables. This extended meeting proved highly productive, allowing us to finalize multiple critical project components through focused collaboration.

**1. Mapping to Iterations**

We created a comprehensive mapping of use cases to iterations, establishing the development sequence for the entire project.

**2. Project Agenda & Phase Structure**

We organized the project following the Unified Process methodology:

**Inception Phase (it0):**
- Completed and documented in Wiki
- Established project vision, requirements, and initial planning

**Elaboration Phase (it1 - it6):**
- **Objective:** Complete system architecture
- **Focus:** All Priority 1 use cases
- **Duration:** 6 iterations
- **Outcome:** Stable architectural baseline

**Construction Phase (it7 - it27):**
- **Objective:** Implement all remaining functionality
- **Focus:** Priority 2 and 3 use cases
- **Duration:** 21 iterations
- **Outcome:** Feature-complete system

**Transition Phase:**
- **Objective:** Final testing, deployment, and user acceptance
- **Focus:** System refinement and production readiness

**3. PUD (Project Unified Development) Strategy**

We established a development strategy where each iteration addresses one complete use case, including both server and client implementations. To maximize efficiency and ensure consistent communication protocols, the same developer handles both sides of each use case.


**Complete PUD Strategy:** [View File](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx)

**4. Cost Analysis & Budget**

We conducted a comprehensive cost analysis considering different hourly rates for various employee types and calculating effort distribution across RADIT phases (Requirements, Analysis, Design, Implementation, Testing).

Cost of Labor:

Each phase has an associated hourly cost depending on the complexity and specialization required: 

Requirements work: 100 € per hour 

Analysis work: 60 € per hour 

Design work: 50 € per hour 

Implementation work: 25 € per hour 

Testing work: 20 € per hour 

The total cost for each phase was calculated by multiplying the estimated hours by the hourly cost and the number of workers assigned to that phase. 


**Project Budget Summary:**
- **Total Hours:** 1,318 hours
- **Total Budget:** €60,870.00
- **Timeline:** 33 weeks (based on 40-hour work weeks for 1 worker)


**Complete Documentation:** [View File](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx)

**5. Configuration Management**

Completed comprehensive configuration management documentation covering:
- Version control procedures
- Branch management strategy
- Build and release processes
- Change management protocols

**Document:** [View Configuration Management](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/mohamedamin_elharradji_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B48C4ABB7-0CDD-4980-8756-8D31A8C1E73E%7D&file=ConfigurationManagment.docx)

**6. Quality Management**

Developed quality management framework including:
- Quality assurance processes
- Testing strategies
- Code review procedures
- Quality metrics and standards

**Document:** [View Quality Management](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/mohamedamin_elharradji_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B8510C447-3974-4BC3-BE41-A2CBCB7FD7C4%7D&file=Quality%20Management.docx&refreshcount=3)

**7. Development Team Assignments (Elaboration Phase)**

To begin the practical implementation work, we organized the team into pairs for the first three iterations:

- **Iteration 1:** **Amin & Martín**
- **Iteration 2:** **Javier & Alejandro**  
- **Iteration 3:** **Francisco, Ece & Inci**

**Key Decisions:**
- All theoretical work components completed
- 27 iterations mapped and scheduled
- Budget approved: €60,870.00 for 1,318 hours
- Configuration and Quality Management frameworks established
- Team pairs assigned for Elaboration phase
- Same developer handles client + server for each use case to ensure protocol consistency

**Next Meeting:** November 13, 2025 at 16:00  
**Next Phase:** 
- Review theoretical work deliverable
- Begin Elaboration Phase (Iteration 1)
- Start practical implementation with assigned pairs
- Focus on Priority 1 use cases to establish system architecture

---

## Meeting 6: Theoretical Work Delivery & Implementation Start

**Date:** November 13, 2025  
**Time:** 16:00 - 19:30  
**Location:** In-Person

**Attendees:** 
- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 

---

### Objectives
- Finalize theoretical work for delivery
- Assign teams for Elaboration Phase
- Create component branches for iterations
- Begin RADIT implementation

---

### Meeting Summary

Completed all theoretical work and prepared files for delivery on November 15, 2025. The team organized into three pairs to begin parallel development of the first three iterations (Elaboration Phase).

---

### Team Assignments

| Team | Members | Iteration | Use Case | Documentation |
|------|---------|-----------|----------|---------------|
| **Team 1** | Amin & Martín | Iteration 1 | UC1 (CUC1 + SUC1) | [View Iteration 1](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Iteration-1) |
| **Team 2** | Javier & Alejandro | Iteration 2 | UC8 (CUC8 + SUC8) | [View Iteration 2](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Iteration-2) |
| **Team 3** | Fran, Ece & Inci | Iteration 3 | UC15 (CUC15 + SUC15) | [View Iteration 3](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Iteration-3) |

---

### RADIT Phases for Each Team

All teams follow the same workflow:

1. **Requirements (R):** Review and detail use case specifications
2. **Analysis (A):** Create textual analysis, static and dynamic diagrams
3. **Design (D):** Develop detailed class diagrams for client and server
4. **Implementation (I):** Code client and server components
5. **Testing (T):** Unit tests, integration tests, bug fixes

---

### Component Branches Created

Each team created their component branches for version control:

**Team 1**
- `feature/iteration1/Component1_Client`
- `feature/iteration1/Component1_Server`

**Team 2** 
- `feature/iteration2/Component2_Client`
- `feature/iteration2/Component2_Server`

**Team 3**
- `feature/iteration3/Component3_Client`
- `feature/iteration3/Component3_Server`

---

### Iteration Documentation

For detailed documentation of each iteration's RADIT phases, diagrams, and implementation:

- 📋 [**Iteration 1**](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Iteration-1) - Amin & Martín
- 📋 [**Iteration 2**](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Iteration-2) - Javier & Alejandro
- 📋 [**Iteration 3**](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Iteration-3) - Fran, Ece & Inci

---

### Key Decisions

✅ All theoretical work completed and ready for delivery  
✅ Three teams working in parallel on iterations 1, 2, and 3  
✅ Each team handles both client and server for their use case  
✅ Component branches created following naming convention  
✅ Iteration documentation pages created in GitHub Wiki

---

### Next Meeting

**Date:** November 20, 2025 at 17:00  
**Purpose:** Mid-iteration review and progress check for iteration 4, 5 and 6.

## Meeting 7: Iteration Review & Start of Theoretical Work II

## Date
November 20, 2025

## Time
17:00 – 20:00

## Location
In-Person

**Location:** In-Person

**Attendees:** 
- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 



---

## Objectives
- Review and update **Iterations 4, 5, and 6**  
- Begin work on the **Second Theoretical Work**  
- Continue collaboration in the previously formed pairs  
- Create repositories for each pair to manage the theoretical work

---

## Meeting Summary
The team completed a thorough revision of **Iteration 4**, **Iteration 5**, and **Iteration 6**, correcting documentation inconsistencies and noting improvements. After the review, the group started the **Second Theoretical Work**, working in the same pairs as before. Each pair created a dedicated repository to organise their progress and allow parallel development of written sections and diagrams.


---

## Completed Activities
- Reviewed and updated iterations **4**, **5**, and **6**.  
- Identified missing details and updated documentation.  
- Started drafting the **Second Theoretical Work**.  
- Confirmed pair assignments and created per-pair repositories.  
- Agreed on a parallel workflow to speed up delivery.

## Work Organization for Theoretical Work II

## Ecercise 2 Work Distribution – Groups

|     | **Step1**                | **Step2**                | **Step3**                |
|-----|---------------------------|---------------------------|---------------------------|
| **P1** | Alejandro, Ece, Inci           | Amin, Fran               | Javier, Martin            |
| **P2** | Amin, Fran               | Javier, Martin           | Alejandro, Ece, Inci            |
| **P3** | Javier, Martin           | Alejandro, Ece, Inci           | Amin, Fran                |

---

## Testing Repositories

| Repository P1 | Repository P2 | Repository P3 |
|:-------------:|:-------------:|:-------------:|
| [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P1.git) | [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P2.git) | [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P3.git) |

---
### Next Meeting

**Date:** November 27, 2025 at 17:00  
**Purpose:** Mid-iteration review and progress check for iteration 7, 8 and 9 and also for Second Theoretical Work.


## Meeting 8: Progress Review & Theoretical Work II Continuation

## Date
November 27, 2025

## Time
16:00 – 20:00

## Location
Presential (Alu of ESI)

**Attendees:** 
- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Alejandro Ortega Moreno 
- Inci Öcal 
- Ece Mina Örenler 
- Martín García Nieto Rodríguez 

---

## Objectives
- Review completion of **Iterations 7, 8, and 9**
- Begin work on **Iterations 10, 11, and 12**
- Continue progress on **Second Theoretical Work**

---

## Meeting Summary
The team reviewed the successful completion of **Iterations 7, 8, and 9**. Following this review, work commenced on **Iterations 10, 11, and 12**. The pairs continued making progress on the **Second Theoretical Work**, maintaining the collaborative workflow established in previous meetings.

---

## Completed Activities
- Completed **Iterations 7, 8, and 9**
- Started **Iterations 10, 11, and 12**
- Made progress on **Second Theoretical Work**

---

### Next Meeting
**Date:** December 4, 2025 at 17:00  
**Purpose:** Review iterations 10, 11, and 12, discuss iterations 13 and 14, and continue Step 2 of Second Theoretical Work.

---

## Meeting 9: Iterations Completion & Step 2 Theoretical Work

## Date
December 4, 2025

## Time
16:30 – 20:00


**Attendees:** 
- Francisco Javier Yébenes Cazallas 
- Mohamed Amin El Harradji Aoury 
- Martín García Nieto Rodríguez 
- Javier Sobrino Ocaña 
- Inci Öcal 


---

## Objectives
- Review completion of **Iterations 10, 11, and 12**
- Discuss final **Iterations 13 and 14**
- Progress on **Step 2 of Second Theoretical Work**
- Create wikis in repositories for documentation

---

## Meeting Summary
The team completed **Iterations 10, 11, and 12** and discussed the approach for the final **Iterations 13 and 14**. Each pair worked on **Step 2 of the Second Theoretical Work**, following the assigned distribution. All pairs created comprehensive wikis in their respective repositories to document their work and progress.

---

## Completed Activities
- Completed **Iterations 10, 11, and 12**
- Discussed **Iterations 13 and 14**
- Each pair worked on **Step 2 of Second Theoretical Work**
- Created wikis in all testing repositories

---

## Testing Repositories
| Repository P1 | Repository P2 | Repository P3 |
|:-------------:|:-------------:|:-------------:|
| [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P1.git) | [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P2.git) | [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P3.git) |

---

### Next Meeting
**Date:** December 18, 2025 at 17:00  
**Purpose:** Discuss final steps for Second Theoretical Work, close lab parts, and conduct self-evaluation.

## Meeting 10: Theoretical Work Revision & PDF Implementation

## Date
December 18, 2025

## Time
11:30 – 12:30


**Attendees:** 
- Francisco Javier Yébenes Cazallas  
- Martín García Nieto Rodríguez 
- Mohamed Amin El Harradji Aoury 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 

---

## Objectives
- Revise **Second Theoretical Work**
- Implement PDF documentation for each problem
- Create comprehensive wikis for each problem repository
- Final review of all deliverables

---

## Meeting Summary
The team conducted a thorough revision of the **Second Theoretical Work** and successfully implemented PDF documentation for all three problems. Comprehensive wikis were created in each problem repository to document all work completed throughout the project. All testing repositories were updated with complete documentation.

---

## Completed Activities
- Revised **Second Theoretical Work**
- Created **3 PDF documents** (one for each problem)
- Developed comprehensive wikis in all problem repositories
- Updated all testing repositories with final documentation

---

## Testing Repositories
| Repository P1 | Repository P2 | Repository P3 |
|:-------------:|:-------------:|:-------------:|
| [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P1.git) | [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P2.git) | [![GitHub](https://img.icons8.com/ios-filled/100/github.png)](https://github.com/martinn2010/ISO2_2025-Group1.2-Testing-P3.git) |

---

### Next Meeting
**Date:** December 19, 2025 at 17:00  
**Purpose:** Final meeting to verify delivery readiness and conduct self-evaluation.

---

## Meeting 11: Final Review & Self-Evaluation

## Date
December 19, 2025

## Time
12:00 – 13:00



**Attendees:** 
- Francisco Javier Yébenes Cazallas 
- Martín García Nieto Rodríguez 
- Alejandro Ortega Moreno 
- Javier Sobrino Ocaña 
- Inci Öcal 
- Ece Mina Örenler 

---

## Objectives
- Verify all deliverables are complete and ready for submission
- Conduct individual and group self-evaluation
- Share recommendations for future students
- Create final pull request

---

## Meeting Summary
The team held a quick final meeting to verify that all project deliverables were complete and ready for submission. Each team member conducted their self-evaluation, sharing personal points of view and general opinions about the project experience. The team also compiled recommendations for future students undertaking similar projects. A final pull request was created to consolidate all self-evaluation documentation.

---

## Completed Activities
- Verified all deliverables are complete for submission
- Conducted individual **self-evaluations**
- Shared **general opinions** and project reflections
- Compiled **recommendations for future students**
- Created final pull request with self-evaluation documentation

---

## Self-Evaluation Documentation
For detailed self-evaluation and personal opinions from each team member, visit:  
**[Self-Evaluation Personal Opinion Wiki Page](https://github.com/martinn2010/SoftEng2-Group2-2025/wiki/Self-Evaluation-Personal-Opinion)**

---

### Project Completion
**All deliverables completed and ready for submission on December 19, 2025**

## Final Thoughts

Here we are on the last day of our project journey! A huge thank you to all team members for your dedication, collaboration, and hard work throughout this entire experience. We hope you enjoyed following our journey through all the meetings, challenges, and achievements. It has been an incredible learning experience working together as a team. Thank you for being part of this adventure! 🎉

---