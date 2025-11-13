# Exercice 1

## 1-Requirements

### Functional Requirements – Students

| ID | Description |
|---|---|
| FR-EST-01 | Search and browse the bibliographic catalog (books, journals, theses, digital resources) in general |
| FR-EST-02 | Reserve library materials |
| FR-EST-03 | Renew loans of library materials |
| FR-EST-04 | Access general and specialized reading clubs |
| FR-EST-05 | Access electronic resources (databases, e-books, etc.) with appropriate rights management |
| FR-EST-06 | View and manage loan history |
| FR-EST-07 | Request the use and loan of specific hardware (e.g., laptops, desktop computers, tablets) |
| FR-EST-08 | Search and browse bibliographic materials relevant to each enrolled course |
| FR-EST-09 | Request the use of physical spaces such as meeting rooms or study areas |
| FR-EST-10 | Access study groups organized by course or topic |

### Functional Requirements – Faculty and Researchers

| ID | Description |
|---|---|
| FR-FAC-01 | Extended access to restricted resources funded by research projects |
| FR-FAC-02 | Request bibliometric studies of R&D activity for specific calls |
| FR-FAC-03 | Manage recommended reading lists for courses |
| FR-FAC-04 | Manage bibliographic resources and subscriptions for research projects |
| FR-FAC-05 | Create and manage study groups |
| FR-FAC-06 | Access usage statistics for student resources or research group members |

### Functional Requirements – Library Staff

| ID | Description |
|---|---|
| FR-LIB-01 | Control reservations and renewals |
| FR-LIB-02 | Generate operational reports on hardware and electronic resources usage |
| FR-LIB-03 | Create, update, and delete library user accounts |
| FR-LIB-04 | Create, update, and delete bibliographic records |
| FR-LIB-05 | Manage loans and returns |
| FR-LIB-06 | Maintain inventory and track physical materials |

### Functional Requirements – System Administrators

| ID | Description |
|---|---|
| FR-ADM-01 | Generate global statistics and usage reports |
| FR-ADM-02 | Manage system updates |
| FR-ADM-03 | Configure system parameters (loan policies, schedules, etc.) |
| FR-ADM-04 | Manage roles and permissions |
| FR-ADM-05 | Integrate with other university systems |

---

## 2-Non-Functional Requirements – Library System

| ID | Description |
|---|---|
| NFR-01 | Multi-platform access (web, desktop, mobile) |
| NFR-02 | Client-server architecture |
| NFR-03 | Centralized database |
| NFR-04 | Role-based access control |
| NFR-05 | Secure integration with university systems |
| NFR-06 | Fast performance under normal conditions |
| NFR-07 | Notifications for loans, reservations, and availability |

---

## Mapping Functional Requirements to Use Cases

Each functional requirement has a corresponding use case. Since the system includes both a client application and a server application, each use case is implemented on both sides.

Use cases were also assigned a priority level (1 = High, 2 = Medium, 3 = Low). Priority decisions followed a CRUD-based logic, giving higher importance to operations necessary for creation or modification of data.

---

## Estimation Table – Client Application

| REQ | UC | Priority | R | A | D | I | T |
|-----|-----|----------|---|---|---|---|---|
| FR1 | CUC1 | 1 | 4 | 4 | 3 | 5 | 5 |
| FR2 | CUC2 | 2 | 3 | 4 | 3 | 7 | 5 |
| FR3 | CUC3 | 2 | 2 | 4 | 5 | 6 | 6 |
| FR4 | CUC4 | 3 | 3 | 4 | 2 | 6 | 5 |
| FR5 | CUC5 | 2 | 3 | 3 | 4 | 7 | 5 |
| FR6 | CUC6 | 3 | 4 | 4 | 4 | 6 | 6 |
| FR7 | CUC7 | 3 | 2 | 1 | 4 | 7 | 7 |
| FR8 | CUC8 | 1 | 2 | 4 | 3 | 9 | 4 |
| FR9 | CUC9 | 2 | 3 | 6 | 2 | 6 | 3 |
| FR10 | CUC10 | 2 | 4 | 3 | 2 | 6 | 5 |
| FR11 | CUC11 | 3 | 2 | 4 | 3 | 9 | 7 |
| FR12 | CUC12 | 3 | 4 | 7 | 3 | 9 | 5 |
| FR13 | CUC13 | 2 | 3 | 6 | 4 | 6 | 8 |
| FR14 | CUC14 | 2 | 4 | 6 | 3 | 10 | 7 |
| FR15 | CUC15 | 1 | 5 | 5 | 4 | 7 | 4 |
| FR16 | CUC16 | 3 | 4 | 4 | 3 | 9 | 5 |
| FR17 | CUC17 | 2 | 3 | 8 | 4 | 7 | 6 |
| FR18 | CUC18 | 3 | 4 | 5 | 3 | 7 | 4 |
| FR19 | CUC19 | 1 | 2 | 4 | 5 | 10 | 9 |
| FR20 | CUC20 | 1 | 3 | 2 | 5 | 10 | 9 |
| FR21 | CUC21 | 2 | 4 | 5 | 3 | 9 | 6 |
| FR22 | CUC22 | 2 | 3 | 5 | 3 | 9 | 3 |
| FR23 | UC23 | 2 | 4 | 5 | 5 | 9 | 4 |
| FR24 | CUC24 | 2 | 4 | 4 | 4 | 6 | 4 |
| FR25 | CUC25 | 2 | 2 | 4 | 4 | 6 | 6 |
| FR26 | CUC26 | 2 | 3 | 3 | 4 | 9 | 7 |
| FR27 | CUC27 | 1 | 2 | 3 | 5 | 10 | 7 |

## Estimation Table – Server Application

| REQ | UC | Priority | R | A | D | I | T |
|-----|-----|----------|---|---|---|---|---|
| FR1 | SUC1 | 1 | 4 | 4 | 3 | 5 | 5 |
| FR2 | SUC2 | 2 | 3 | 4 | 3 | 7 | 5 |
| FR3 | SUC3 | 2 | 2 | 4 | 5 | 6 | 6 |
| FR4 | SUC4 | 3 | 3 | 4 | 2 | 6 | 5 |
| FR5 | SUC5 | 2 | 3 | 3 | 4 | 7 | 5 |
| FR6 | SUC6 | 3 | 4 | 4 | 4 | 6 | 6 |
| FR7 | SUC7 | 3 | 2 | 1 | 4 | 7 | 7 |
| FR8 | SUC8 | 1 | 2 | 4 | 3 | 9 | 4 |
| FR9 | SUC9 | 2 | 3 | 6 | 2 | 6 | 3 |
| FR10 | SUC10 | 2 | 4 | 3 | 2 | 6 | 5 |
| FR11 | SUC11 | 3 | 2 | 4 | 3 | 9 | 7 |
| FR12 | SUC12 | 3 | 4 | 7 | 3 | 9 | 5 |
| FR13 | SUC13 | 2 | 3 | 6 | 4 | 6 | 8 |
| FR14 | SUC14 | 2 | 4 | 6 | 3 | 10 | 7 |
| FR15 | SUC15 | 1 | 5 | 5 | 4 | 7 | 4 |
| FR16 | SUC16 | 3 | 4 | 4 | 3 | 9 | 5 |
| FR17 | SUC17 | 2 | 3 | 8 | 4 | 7 | 6 |
| FR18 | SUC18 | 3 | 4 | 5 | 3 | 7 | 4 |
| FR19 | SUC19 | 1 | 2 | 4 | 5 | 10 | 9 |
| FR20 | SUC20 | 1 | 3 | 2 | 5 | 10 | 9 |
| FR21 | SUC21 | 2 | 4 | 5 | 3 | 9 | 6 |
| FR22 | SUC22 | 2 | 3 | 5 | 3 | 9 | 3 |
| FR23 | SUC23 | 2 | 4 | 5 | 5 | 9 | 4 |
| FR24 | SUC24 | 2 | 4 | 4 | 4 | 6 | 4 |
| FR25 | SUC25 | 2 | 2 | 4 | 4 | 6 | 6 |
| FR26 | SUC26 | 2 | 3 | 3 | 4 | 9 | 7 |
| FR27 | SUC27 | 1 | 2 | 3 | 5 | 10 | 7 |

Those tables can be seen on Excel: 
<img width="1444" height="222" alt="image" src="https://github.com/user-attachments/assets/4ac37b14-54cf-4348-9922-4357174b5fed" />

**Complete estimation tables:** [__View File__](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx&fromShare=true&action=default&mobileredirect=true&refreshcount=3)

---

## Summary

### Client Use Case Diagram

![client_usecase_diagram](https://github.com/user-attachments/assets/4fc71fb8-5624-48fb-a5ad-b2d2e8f340fa)

### Server Use Case Diagram

<img width="892" height="877" alt="Server Use Case Diagram" src="https://github.com/user-attachments/assets/6d4d53a1-9c37-4351-810a-cd974c2307ac" />

---

## Mapping to Iterations
We are mapping both Client System Use Case (CUC#) and Server System Use Case (SUC#) of the FR# into one iteration

| Iteration | Use Case |
|-----------|----------|
| it1 | CUC1, SUC1 |
| it2 | CUC8, SUC8 |
| it3 | CUC15, SUC15 |
| it4 | CUC19, SUC19 |
| it5 | CUC20, SUC20 |
| it6 | CUC27, SUC27 |
| it7 | CUC2, SUC2 |
| it8 | CUC3, SUC3 |
| it9 | CUC5, SUC5 |
| it10 | CUC9, SUC9 |
| it11 | CUC10, SUC10 |
| it12 | CUC13, SUC14 |
| it13 | CUC17, SUC17 |
| it14 | CUC21, SUC21 |
| it15 | CUC21, SUC21 |
| it16 | CUC22, SUC22 |
| it17 | CUC23, SUC23 |
| it18 | CUC24, SUC24 |
| it19 | CUC25, SUC25 |
| it20 | CUC26, SUC26 |
| it21 | CUC4, SUC4 |
| it22 | CUC6, SUC6 |
| it23 | CUC7, SUC7 |
| it24 | CUC11, SUC11 |
| it25 | CUC12, SUC12 |
| it26 | CUC16, SUC16 |
| it27 | CUC18, SUC18 |

---

## Project Agenda

**The first part, Inception, was named as it0, which is done in the Wiki Page**

### Elaboration Phase

**After the Elaboration part, the objective is having the System Architecture. In our problem, this is having all Use Cases with Priority 1. This will last 6 iterations (it1 - it6)**

| It1 | It2 | It3 | It4 | It5 | It6 |
|-----|-----|-----|-----|-----|-----|
| CUC1 | CUC8 | CUC15 | CUC19 | CUC20 | CUC27 |
| SUC1 | SUC8 | SUC15 | SUC19 | SUC20 | SUC27 |

### Construction Phase

**Then, in Construction phase, all the rest of use cases can be found. This will be the longest phase including 21 iterations (it7- it27)**

| It7 | It8 | It9 | It10 | It11 | It12 | It13 | It14 |
|-----|-----|-----|------|------|------|------|------|
| CUC2 | CUC3 | CUC5 | CUC9 | CUC10 | CUC13 | CUC14 | CUC17 |
| SUC2 | SUC3 | SUC5 | SUC9 | SUC10 | SUC13 | SUC14 | SUC17 |

| It15 | It16 | It17 | It18 | It19 | It20 | It21 |
|------|------|------|------|------|------|------|
| CUC21 | CUC22 | CUC23 | CUC24 | CUC25 | CUC26 | CUC4 |
| SUC21 | SUC22 | SUC23 | SUC24 | SUC25 | SUC26 | SUC4 |

| It22 | It23 | It24 | It25 | It26 | It27 |
|------|------|------|------|------|------|
| CUC6 | CUC7 | CUC11 | CUC12 | CUC16 | CUC18 |
| SUC6 | SUC7 | SUC11 | SUC12 | SUC16 | SUC18 |

### Transition Phase

**Finally, in the Transition part, final version and deployment can be found.**

---

## PUD Strategy

During each iteration, one use case will be done: including both server and client side. Those will be done by the same person to increase the communication protocol design.

<img width="804" height="575" alt="Development Strategy Diagram" src="https://github.com/user-attachments/assets/c5f7a433-81c1-4b1c-b305-110faa0ede3e" />

**Complete UDP strategy:** [__View File__](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx&fromShare=true&action=default&mobileredirect=true&refreshcount=3)

---

## Cost Analysis

Taking into account the different cost per hour of each type of employee, Excel calculates the price of each iteration. It is also detailed how much hours are dedicated for each RADIT phase.

<img width="643" height="279" alt="Cost Analysis" src="https://github.com/user-attachments/assets/8581c963-29bc-4822-a793-ce4e576467a1" />

Taking into account a week has 40 workable hours, number of weeks can also be computed (for 1 worker).

### Summary

- **Total Hours:** 1318 h
- **Total Budget:** 60.870,00 €

<img width="486" height="194" alt="Budget Summary" src="https://github.com/user-attachments/assets/b8a739be-fea5-423e-a4ed-d0ce69327b83" />

**Complete project documentation (PUD strategy, price table, effort estimation and schedule):** [__View File__](https://pruebasaluuclm-my.sharepoint.com/:x:/r/personal/javier_sobrino1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B3032A006-440F-4FD0-8991-71460745BDC4%7D&file=IterationsExcel.xlsx&fromShare=true&action=default&mobileredirect=true&refreshcount=3)

### Project calendar
![WhatsApp Image 2025-11-13 at 17 50 49_e85ac2ed](https://github.com/user-attachments/assets/a7fa050f-9107-4d9b-8039-558683ff17f8)
![WhatsApp Image 2025-11-13 at 17 51 16_d0ee1343](https://github.com/user-attachments/assets/fde830b6-e70c-4ac6-8479-03c186418492)


###  Configuration Management 

For Configuration Management click here to see the file 


[__View File__][(https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/mohamedamin_elharradji_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B48C4ABB7-0CDD-4980-8756-8D31A8C1E73E%7D&file=ConfigurationManagment.docx&action=default&mobileredirect=true&wdOrigin=APPHOME-WEB.DIRECT%2CAPPHOME-WEB.BANNER.UPLOAD&wdPreviousSession=f6208450-b532-49d9-a746-304b1d0d4860&wdPreviousSessionSrc=AppHomeWeb&refreshcount=3)](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/fcojavier_yebenes1_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7BE0E29CFB-D952-47B9-B3DE-AA11117A438C%7D&file=ConfigurationManagment.docx&action=default&mobileredirect=true&DefaultItemOpen=1&wdOrigin=APPHOME-WEB.DIRECT%2CAPPHOME-WEB.FILEBROWSER.RECENT&wdPreviousSession=dd351271-df01-40b2-b224-1eb88d739510&wdPreviousSessionSrc=AppHomeWeb&refreshcount=3)

### Quality Management 

For Quality Management click here to see the file :

[__View File__][(https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/mohamedamin_elharradji_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B8510C447-3974-4BC3-BE41-A2CBCB7FD7C4%7D&file=Quality%20Management.docx&action=default&mobileredirect=true&DefaultItemOpen=1&wdOrigin=APPHOME-WEB.DIRECT%2CAPPHOME-WEB.FILEBROWSER.RECENT&wdPreviousSession=a355b83e-6325-4edc-88e0-20aceca6cfac&wdPreviousSessionSrc=AppHomeWeb&refreshcount=3)](https://pruebasaluuclm-my.sharepoint.com/:w:/r/personal/mohamedamin_elharradji_alu_uclm_es/_layouts/15/Doc.aspx?sourcedoc=%7B8510C447-3974-4BC3-BE41-A2CBCB7FD7C4%7D&file=Quality%20Management.docx&action=default&mobileredirect=true&DefaultItemOpen=1&wdOrigin=APPHOME-WEB.DIRECT%2CAPPHOME-WEB.FILEBROWSER.RECENT&wdPreviousSession=dd351271-df01-40b2-b224-1eb88d739510&wdPreviousSessionSrc=AppHomeWeb&refreshcount=3)