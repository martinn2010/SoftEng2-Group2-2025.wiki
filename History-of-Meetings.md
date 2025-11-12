**Project Meeting History - UCLM Library Management System**

This document tracks all team meetings for the ISO24-ISO2-C01 project, documenting decisions, deliverables, and progress throughout the development lifecycle.

---

## Meeting 1: Project Kickoff & Requirements Review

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
- ✅ Use Case Diagram completed: [View File](https://github.com/martinn2010/SoftEng2-Group2-2025/blob/Feature/UseCaseDiagrams%20(UCD)/ISO2_use_case_diagram_v1.1.0.vpp)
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
- **Client Use Case Diagram:** [Open Client Use Case Diagram (VPP)](https://github.com/martinn2010/SoftEng2-Group2-2025/blob/main/UseCaseDiagrams%20(UCD)/client_usacase_diagram.vpp)
- **Server Use Case Diagram:** [Open Server Use Case Diagram (VPP)](https://github.com/martinn2010/SoftEng2-Group2-2025/blob/main/UseCaseDiagrams%20(UCD)/server_usecase_diagram.vpp)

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

**Date:** November 12, 2025  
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

We created a comprehensive mapping of use cases to iterations, establishing the development sequence for the entire project:

| Iteration | Use Cases | Phase |
|-----------|-----------|-------|
| it0 | Inception | Inception |
| it1 | CUC1, SUC1 | Elaboration |
| it2 | CUC8, SUC8 | Elaboration |
| it3 | CUC15, SUC15 | Elaboration |
| it4 | CUC19, SUC19 | Elaboration |
| it5 | CUC20, SUC20 | Elaboration |
| it6 | CUC27, SUC27 | Elaboration |
| it7 | CUC2, SUC2 | Construction |
| it8 | CUC3, SUC3 | Construction |
| it9 | CUC5, SUC5 | Construction |
| it10 | CUC9, SUC9 | Construction |
| it11 | CUC10, SUC10 | Construction |
| it12 | CUC13, SUC14 | Construction |
| it13 | CUC17, SUC17 | Construction |
| it14 | CUC21, SUC21 | Construction |
| it15 | CUC21, SUC21 | Construction |
| it16 | CUC22, SUC22 | Construction |
| it17 | CUC23, SUC23 | Construction |
| it18 | CUC24, SUC24 | Construction |
| it19 | CUC25, SUC25 | Construction |
| it20 | CUC26, SUC26 | Construction |
| it21 | CUC4, SUC4 | Construction |
| it22 | CUC6, SUC6 | Construction |
| it23 | CUC7, SUC7 | Construction |
| it24 | CUC11, SUC11 | Construction |
| it25 | CUC12, SUC12 | Construction |
| it26 | CUC16, SUC16 | Construction |
| it27 | CUC18, SUC18 | Construction |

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

![Development Strategy Diagram](https://github.com/user-attachments/assets/c5f7a433-81c1-4b1c-b305-110faa0ede3e)

**Complete PUD Strategy:** [View File](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx)

**4. Cost Analysis & Budget**

We conducted a comprehensive cost analysis considering different hourly rates for various employee types and calculating effort distribution across RADIT phases (Requirements, Analysis, Design, Implementation, Testing).

![Cost Analysis](https://github.com/user-attachments/assets/8581c963-29bc-4822-a793-ce6e576467a1)

**Project Budget Summary:**
- **Total Hours:** 1,318 hours
- **Total Budget:** €60,870.00
- **Timeline:** 33 weeks (based on 40-hour work weeks for 1 worker)

![Budget Summary](https://github.com/user-attachments/assets/b8a739be-fea5-423e-a4ed-d0ce69327b83)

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

**Document:** [View Quality Management](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/mohamedamin_elharradji_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7BC39175CE-0DFA-403E-B4EA-C691D11AC04B%7D&file=Document%208.docx)

**7. Development Team Assignments (Elaboration Phase)**

To begin the practical implementation work, we organized the team into pairs for the first three iterations:

- **Iteration 1:** Amin & Martín
- **Iteration 2:** Javier & Alejandro  
- **Iteration 3:** Francisco, Ece & Inci

**Key Decisions:**
- All theoretical work components completed
- 27 iterations mapped and scheduled
- Budget approved: €60,870.00 for 1,318 hours
- Configuration and Quality Management frameworks established
- Team pairs assigned for Elaboration phase
- Same developer handles client + server for each use case to ensure protocol consistency

**Next Meeting:** November 12, 2025 at 16:00  
**Next Phase:** 
- Review final theoretical work deliverables
- Begin Elaboration Phase (Iteration 1)
- Start practical implementation with assigned pairs
- Focus on Priority 1 use cases to establish system architecture

---

## Summary Statistics

**Total Meetings:** 5  
**Total Meeting Hours:** 10 hours  
**Project Timeline:** 33 weeks (estimated)  
**Total Iterations:** 28 (including it0)  
**Team Members:** 7  
**Total Budget:** €60,870.00  
**Total Development Hours:** 1,318 hours

**Key Milestones Achieved:**
- ✅ Requirements documentation complete
- ✅ Use case diagrams created (main, client, server)
- ✅ Effort estimation complete
- ✅ Iteration mapping finalized
- ✅ Budget analysis complete
- ✅ Configuration Management established
- ✅ Quality Management framework created
- ✅ Team assignments for Elaboration phase

**Current Status:** Theoretical work complete, ready to begin Elaboration Phase implementation