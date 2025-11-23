**WORK DONE BY :** **Martin AND Amin** 💪 

---

## 📋 Index

- [Goal of the Iteration](#goal-of-the-iteration)
- [Requirements](#requirements)
- [Analysis](#analysis)
- [Design](#design)
- [Implementation](#implementation)
- [Testing](#testing)

---

## Goal of the Iteration
Iteration 4 – UC19: Create, Update, Delete Library Users & Materials

In this iteration, we implement Use Case 19 (UC19): Create, Update, Delete Library Users and Materials, which corresponds to Functional Requirement FR-LIB-19 defined in Iteration #0.

### Objective

Provide librarians with the ability to manage all library users and materials, including:

##  Library Users

Create new user accounts

Update user information (name, email, status)

Delete users (only if they have no active loans)

Manage user status (active, inactive)

### Library Materials

Add new materials (books, media, journals)

Update material details (title, author, category, status)

Delete materials from the catalog

Manage material availability (available, loaned, archived)

###  System Requirements

The system must ensure that all CRUD operations for users and materials are stored consistently and synchronized between both the Desktop Client and the Server Application.

## Requierments

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 17/11/2025 | 17:30 | 19:30 | 2h | Requirements |
| Martín García Nieto Rodríguez | 17/11/2025 | 17:30 | 19:30 | 2h | Requirements |

### Textual Analysis of the Use Case:
### Client:

<img width="837" height="580" alt="image" src="https://github.com/user-attachments/assets/0ce18293-e329-44f7-b634-7e7c05f06386" />

### Server:

<img width="1848" height="586" alt="image" src="https://github.com/user-attachments/assets/93774911-4ae5-45fb-be01-291d08f33cc1" />


## Use case Diagrams
### Client Use Case Diagram:

<img width="519" height="202" alt="image" src="https://github.com/user-attachments/assets/e9459cc5-d797-43d4-9a1f-e2d36886c5d0" />


### Server Use Case Diagram:
<img width="1014" height="368" alt="image" src="https://github.com/user-attachments/assets/71d641e0-8d99-4ef5-b9d8-949bc4230323" />


### Basic Workflow
### Client side:

<img width="1860" height="360" alt="image" src="https://github.com/user-attachments/assets/269d44fb-9647-4729-84ad-c79a58d50a9c" />

### Server side:

<img width="1888" height="373" alt="image" src="https://github.com/user-attachments/assets/5c7dffd1-e06f-42f4-a3ab-872d50c18fe6" />


## Analisys

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 13/11/2025 | 19:30 | 21:30 | 2h | Requirements |
| Martín García Nieto Rodríguez | 13/11/2025 | 19:30 | 21:30 | 2h | Requirements |

### Static View - Client Diagram
<img width="1072" height="184" alt="image" src="https://github.com/user-attachments/assets/15676be0-9636-421a-9f40-b045dc1d0ac3" />


### Static View - Server Diagram
<img width="1067" height="219" alt="image" src="https://github.com/user-attachments/assets/b6d2fd50-dece-45fb-a297-6d0e593f0a91" />


### Dynamic View - Client Communication Diagram
<img width="1091" height="349" alt="image" src="https://github.com/user-attachments/assets/c1118ff2-4917-48b1-b48e-e1447e5be89b" />


### Dynamic View - Server Communication Diagram

<img width="1181" height="375" alt="image" src="https://github.com/user-attachments/assets/54048939-f6ed-4cb6-8153-123bb22e1113" />

---

## Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 17/11/2025 | 17:30 | 19:30 | 2h | Design |
| Martín García Nieto Rodríguez | 17/11/2025 | 17:30 | 19:30 | 2h | Design |
| Mohamed Amin El Harradji Aoury | 18/11/2025 | 10:30 | 12:30 | 2h | Design |
| Martín García Nieto Rodríguez | 18/11/2025 | 10:30 | 12:30 | 2h | Design |

**Total Design Hours:** 8 hours

---

### Client Class Diagram
<img width="1495" height="426" alt="image" src="https://github.com/user-attachments/assets/a8b84769-6b9e-4880-b0f4-05d888c312e0" />



### Server Class Diagram

<
<img width="1553" height="612" alt="image" src="https://github.com/user-attachments/assets/b6cadc69-c018-4167-95fd-ca903aaa28f3" />

### Client Sequence Diagram:
<img width="1308" height="756" alt="image" src="https://github.com/user-attachments/assets/b55e2096-c806-436f-ba08-de25df4ea3ae" />


### Server Sequence Diagram:
<img width="1577" height="798" alt="image" src="https://github.com/user-attachments/assets/58360848-ddbf-426d-a442-5ae598a772ad" />


## Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 19/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Martín García Nieto Rodríguez | 19/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Mohamed Amin El Harradji Aoury | 20/11/2025 | 10:00 | 12:00 | 2h | Implementation|
| Martín García Nieto Rodríguez | 20/11/2025 | 10:00 | 12:00 | 2h | Implementation|

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

Client Application:

<img width="419" height="285" alt="image" src="https://github.com/user-attachments/assets/f7abc360-6355-43ee-862f-30a6075730cf" />


Server Application:

<img width="468" height="284" alt="image" src="https://github.com/user-attachments/assets/b2f703b8-e73f-42e1-8857-14ad96a9b86c" />


---
## Testing 

### Work Log


| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 20/11/2025 | 17:30 | 18:30 | 1h | Testing |
| Martín García Nieto Rodríguez | 20/11/2025 | 17:00 | 18:30 | 1h | Testing |
| Mohamed Amin El Harradji Aoury | 21/11/2025 | 10:00 | 12:00 | 2h | Testing |
| Martín García Nieto Rodríguez | 21/11/2025 | 10:00 | 12:00 | 2h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

Client Application:

<img width="441" height="249" alt="image" src="https://github.com/user-attachments/assets/27897c30-1677-4c1d-9da2-c50c17f22dc7" />



Server Application:

<img width="440" height="269" alt="image" src="https://github.com/user-attachments/assets/53f60862-8477-4a5f-9623-6a236b1c2a49" />
