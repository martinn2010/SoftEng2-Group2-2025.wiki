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
### Iteration 7 – UC02: Reserve Library Materials 

In this iteration, we implement the Use Case Reserve Library Materials, which corresponds to Functional Requirement FR-LIB-02(defined in Iteration #0).
 
### Objective

Enable library users to reserve materials that are currently unavailable (loaned out). The system must allow: 

###  Reservation Actions 

### Users 

Request a reservation for a material currently loaned or unavailable 

View their active reservations 

Cancel an existing reservation 

### Librarians 

Manage all reservations in the library system 

Approve or deny reservation requests (if applicable to policy) 

Notify users when a reserved item becomes available 

Enforce reservation limits and priority rules 


###  System Requirements

The system must ensure: 

All reservation operations (create, cancel, assign, notify) are synchronized between the Desktop Client and the Server Application. 

Reservations must be stored consistently in the central database. 

Multiple reservations for the same material must be handled using a queue system. 

When a material becomes available, the system must automatically update its status and notify the next user in line. 

A user cannot reserve the same material multiple times simultaneously. 

## Requierments

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 24/11/2025 | 15:30 | 17:30 | 2h | Requirements |
| Martín García Nieto Rodríguez | 24/11/2025 | 15:30 | 17:30 | 2h | Requirements |

### Textual Analysis of the Use Case:
### Client:

<img width="1088" height="660" alt="image" src="https://github.com/user-attachments/assets/7f9beeb3-5628-422f-8f53-dc7c5f95657d" />


### Server:

<img width="1322" height="539" alt="image" src="https://github.com/user-attachments/assets/4b33d0d2-de64-4e44-95eb-3523ab1d9232" />


## Use case Diagrams
### Client Use Case Diagram:

<img width="565" height="226" alt="image" src="https://github.com/user-attachments/assets/beef8913-0c5b-4884-b617-8e4ed338315f" />



### Server Use Case Diagram:
<img width="934" height="523" alt="image" src="https://github.com/user-attachments/assets/8be83561-11e2-4f17-af2e-57a044ab1e46" />

## Basic Workflow
### Client side:

<img width="802" height="190" alt="image" src="https://github.com/user-attachments/assets/ca0c2164-dfde-4101-b6b9-a121df037d07" />


### Server side:
<img width="1527" height="230" alt="image" src="https://github.com/user-attachments/assets/c817d102-8b3e-42bc-9ae0-c2755901fd88" />

## Analisys

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 24/11/2025 | 20:30 | 22:30 | 2h | Requirements |
| Martín García Nieto Rodríguez | 24/11/2025 | 20:30 | 22:30 | 2h | Requirements |

### Static View - Client Diagram

<img width="761" height="143" alt="image" src="https://github.com/user-attachments/assets/4e2cb566-3dde-410c-9942-e086056864d2" />


### Static View - Server Diagram
<img width="1135" height="548" alt="image" src="https://github.com/user-attachments/assets/fe4c633d-eaa3-4028-acf7-4cbbb95883b2" />


### Dynamic View - Client Communication Diagram

<img width="846" height="370" alt="image" src="https://github.com/user-attachments/assets/9caa3d78-cd78-4fb8-a2ed-af9d52e4447e" />


### Dynamic View - Server Communication Diagram

<img width="1003" height="278" alt="image" src="https://github.com/user-attachments/assets/2fe3ebbe-862e-4a09-9ef9-682d8b711529" />

---

## Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 26/11/2025 | 17:30 | 19:30 | 2h | Design |
| Martín García Nieto Rodríguez | 26/11/2025 | 17:30 | 19:30 | 2h | Design |
| Mohamed Amin El Harradji Aoury | 27/11/2025 | 10:30 | 12:30 | 2h | Design |
| Martín García Nieto Rodríguez | 27/11/2025 | 10:30 | 12:30 | 2h | Design |

**Total Design Hours:** 8 hours



---

### Client Class Diagram

<img width="1382" height="397" alt="image" src="https://github.com/user-attachments/assets/90403165-666f-428d-b57a-c6d12b076042" />


### Server Class Diagram
<img width="1685" height="660" alt="image" src="https://github.com/user-attachments/assets/5626890e-887a-46c2-9b0c-0b7addc4c1a5" />


### Client Sequence Diagram:

<img width="1177" height="545" alt="image" src="https://github.com/user-attachments/assets/95808fd8-aff9-4fa9-adb7-2a54c36a0444" />


### Server Sequence Diagram:
<img width="1372" height="676" alt="image" src="https://github.com/user-attachments/assets/eae6a746-0818-41a3-9c71-0065c50b8fb9" />


## Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 27/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Martín García Nieto Rodríguez | 27/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Mohamed Amin El Harradji Aoury | 28/11/2025 | 10:00 | 12:00 | 2h | Implementation|
| Martín García Nieto Rodríguez | 28/11/2025 | 10:00 | 12:00 | 2h | Implementation|

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

Client Application:

<img width="679" height="362" alt="image" src="https://github.com/user-attachments/assets/f5b93ae8-4510-4044-aac3-9e309fda31fb" />

Server Application:


<img width="392" height="284" alt="image" src="https://github.com/user-attachments/assets/f89cce1b-0a9e-4b3b-9e09-939cd2fa85ba" />


---
## Testing 

### Work Log


| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 27/11/2025 | 17:30 | 18:30 | 1h | Testing |
| Martín García Nieto Rodríguez | 27/11/2025 | 17:00 | 18:30 | 1h | Testing |
| Mohamed Amin El Harradji Aoury | 28/11/2025 | 10:00 | 12:00 | 2h | Testing |
| Martín García Nieto Rodríguez | 28/11/2025 | 10:00 | 12:00 | 2h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

Client Application:

<img width="669" height="387" alt="image" src="https://github.com/user-attachments/assets/ac29c497-a05c-4fdb-ac7d-5bb0dd030466" />



Server Application:


<img width="407" height="265" alt="image" src="https://github.com/user-attachments/assets/18ef79f4-3a51-4579-8b47-1ab24c5d8efd" />

