## **WORK DONE BY :** ***Martin AND Amin*** 💪  

---

## **📋 Index**

- [Goal of the Iteration](#goal-of-the-iteration)
- [Requirements](#requirements)
- [Analysis](#analysis)
- [Design](#design)
- [Implementation](#implementation)
- [Testing](#testing)

---

## **Goal of the Iteration**

### **Iteration 13 – UC17: Control Reservations and Renewals**

In this iteration, we implement the Use Case **Control Reservations and Renewals**, which corresponds to the functional requirement **FR-LIB-01:**, defined in Iteration #0.

### **Objective**

Provide library users and the library system with the ability to:

### **Reservation Control**
- Request a reservation for unavailable or loaned-out materials  
- Check reservation status  
- Cancel existing reservations  
- Prevent duplicate reservations  
- Manage reservation queues

### **Renewal Control**
- Request the renewal of borrowed materials  
- Validate user eligibility (no unpaid fines, not inactive)  
- Deny renewal when active reservations exist  
- Automatically update due dates upon renewal approval  

### **System Requirements**

The system must ensure:

- All reservation and renewal operations remain synchronized across the **Desktop Client** and the **Server Application**  
- Reservation queues are managed in a consistent and centralized database  
- Renewal requests are denied if pending reservations exist  
- Duplicate reservations for the same material by the same user are prevented  
- Status updates (reserved, available, renewed) are reflected in real time  
- Users receive confirmation or error feedback instantly  

---


## Requirements

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 30/11/2025 | 16:00 | 18:00 | 2h | Requirements |
| Martín García Nieto Rodríguez | 30/11/2025 | 16:00 | 18:00 | 2h | Requirements |

### Textual Analysis of the Use Case:

### Client:

<img width="1533" height="791" alt="image" src="https://github.com/user-attachments/assets/1576b8c6-bdbf-4f13-b752-c812fa8fc8b2" />


### Server:

![WhatsApp Image 2025-11-30 at 18 01 35_8d458ebf](https://github.com/user-attachments/assets/4fa74ae0-f5e1-487a-861b-b914babfb169)


## Use case Diagrams

### Client Use Case Diagram:

<img width="924" height="515" alt="image" src="https://github.com/user-attachments/assets/3d477cd7-bb57-4074-9606-c0b7fc605bad" />


### Server Use Case Diagram:
![WhatsApp Image 2025-11-30 at 18 07 24_c768fd4c](https://github.com/user-attachments/assets/07f298cd-d07d-4ae2-a19c-e8e275cc1381)


### Basic Workflow

### Client side:

<img width="926" height="238" alt="image" src="https://github.com/user-attachments/assets/d6a321a8-d8b8-43e5-b3f1-dc253b901bb9" />


### Server side:

![WhatsApp Image 2025-11-30 at 18 13 45_af401930](https://github.com/user-attachments/assets/97a60061-2db8-47f6-9b6d-5679f273e573)

## Analysis

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 01/12/2025 | 18:30 | 20:30 | 2h | Analysis |
| Martín García Nieto Rodríguez | 01/12/2025 | 18:30 | 20:30 | 2h | Analysis |

### Static View - Client Diagram

<img width="1062" height="437" alt="image" src="https://github.com/user-attachments/assets/26d1e9dd-3dd3-4d9d-8070-df134c73c771" />


### Static View - Server Diagram
![WhatsApp Image 2025-11-30 at 18 16 38_841c43c0](https://github.com/user-attachments/assets/a2f13c51-d880-43ed-80b7-db39fef24ef3)


### Dynamic View - Client Communication Diagram

<img width="1139" height="547" alt="image" src="https://github.com/user-attachments/assets/9737dfee-5526-4d64-b50c-f048d829fc8c" />


### Dynamic View - Server Communication Diagram

![WhatsApp Image 2025-11-30 at 18 17 29_74405643](https://github.com/user-attachments/assets/829ce3cc-1773-4752-98e6-5d3634900b28)

---

## Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 02/12/2025 | 16:00 | 18:00 | 2h | Design |
| Martín García Nieto Rodríguez | 02/12/2025 | 16:00 | 18:00 | 2h | Design |
| Mohamed Amin El Harradji Aoury | 03/12/2025 | 10:00 | 12:00 | 2h | Design |
| Martín García Nieto Rodríguez | 03/12/2025 | 10:00 | 12:00 | 2h | Design |

**Total Design Hours:** 8 hours

---

### Client Class Diagram:

<img width="1598" height="501" alt="image" src="https://github.com/user-attachments/assets/0e30641b-87e1-4779-86a6-86976f036c45" />


### Server Class Diagram:
![WhatsApp Image 2025-11-30 at 23 43 05_30b14124](https://github.com/user-attachments/assets/4f18e1f8-4498-459f-a0eb-fd61a3a1a5c0)


### Client Sequence Diagram:

<img width="1292" height="652" alt="image" src="https://github.com/user-attachments/assets/539035cc-b131-4b2f-8915-7ad56a812569" />


### Server Sequence Diagram:
![WhatsApp Image 2025-11-30 at 23 50 32_d3c053c9](https://github.com/user-attachments/assets/c1693d4a-559f-41bc-9c3e-1218b9ae6bce)

---

## Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 03/12/2025 | 14:30 | 16:30 | 2h | Implementation|
| Martín García Nieto Rodríguez | 03/12/2025 | 14:30 | 16:30 | 2h | Implementation|
| Mohamed Amin El Harradji Aoury | 04/12/2025 | 10:00 | 12:00 | 2h | Implementation|
| Martín García Nieto Rodríguez | 04/12/2025 | 10:00 | 12:00 | 2h | Implementation|

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

### Client Application:

<img width="457" height="470" alt="image" src="https://github.com/user-attachments/assets/4eda40d4-dc42-4b1e-85ed-89ff8424ae4b" />


### Server Application:

<img width="506" height="290" alt="image" src="https://github.com/user-attachments/assets/2fd86adc-2aef-46c9-9c6c-2dfc07711a90" />


---
## Testing 

### Work Log


| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 04/11/2025 | 17:30 | 18:30 | 1h | Testing |
| Martín García Nieto Rodríguez | 04/11/2025 | 17:00 | 18:30 | 1h | Testing |
| Mohamed Amin El Harradji Aoury | 05/12/2025 | 10:00 | 12:00 | 2h | Testing |
| Martín García Nieto Rodríguez | 05/12/2025 | 10:00 | 12:00 | 2h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

### Client Application:

<img width="483" height="470" alt="image" src="https://github.com/user-attachments/assets/ff4e54ee-05b6-4c26-a8e2-7533d84148bd" />


### Server Application:
<img width="503" height="259" alt="image" src="https://github.com/user-attachments/assets/b2274117-4f0d-4758-8fc8-9a6f9f5a47f3" />






