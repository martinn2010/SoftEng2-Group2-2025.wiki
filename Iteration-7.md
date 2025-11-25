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

### Server:

<img width="1322" height="539" alt="image" src="https://github.com/user-attachments/assets/4b33d0d2-de64-4e44-95eb-3523ab1d9232" />


## Use case Diagrams
### Client Use Case Diagram:



### Server Use Case Diagram:
<img width="1013" height="520" alt="image" src="https://github.com/user-attachments/assets/a775e88d-52f3-4679-999f-f3f98dfab01f" />

## Basic Workflow
### Client side:


### Server side:
<img width="1323" height="528" alt="image" src="https://github.com/user-attachments/assets/7aefc408-a57e-4f61-9a85-781cb285827a" />

## Analisys

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 24/11/2025 | 20:30 | 22:30 | 2h | Requirements |
| Martín García Nieto Rodríguez | 24/11/2025 | 20:30 | 22:30 | 2h | Requirements |

### Static View - Client Diagram

### Static View - Server Diagram
<img width="1135" height="548" alt="image" src="https://github.com/user-attachments/assets/fe4c633d-eaa3-4028-acf7-4cbbb95883b2" />


### Dynamic View - Client Communication Diagram


### Dynamic View - Server Communication Diagram

<img width="1018" height="535" alt="image" src="https://github.com/user-attachments/assets/ea8146cb-1878-4a13-802c-b60f2a5b4374" />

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


### Server Class Diagram
<img width="1685" height="660" alt="image" src="https://github.com/user-attachments/assets/5626890e-887a-46c2-9b0c-0b7addc4c1a5" />


### Client Sequence Diagram:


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



Server Application:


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




Server Application:

