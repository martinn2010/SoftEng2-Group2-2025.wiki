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
Iteration 10 – UC09: Request the Use of Physical Spaces

In this iteration, we implement Use Case 09 (UC09): Request the Use of Physical Spaces such as Meeting Rooms or Study Areas, which corresponds to Functional Requirement FR-EST-09 defined in Iteration #0.

### Objective

Provide students and staff with the ability to reserve and manage physical spaces within the library, including:

## Space Reservation

Request available meeting rooms or study areas

View space availability in real-time

Specify reservation date, time, and duration

Indicate number of attendees and purpose

### Space Management

View existing reservations

Modify reservation details (time, duration, attendees)

Cancel reservations

Check-in for confirmed reservations

### Space Catalog

Browse available spaces by type (meeting rooms, study areas, collaborative spaces)

View space capacity and amenities

Filter spaces by availability and features

Check reservation history

### System Requirements

The system must ensure that all space reservation operations are stored consistently and synchronized between both the Desktop Client and the Server Application. The system must prevent double-booking and manage space availability in real-time.

## Requirements

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 27/11/2025 | 16:00 | 18:00 | 2h | Requirements |
| Martín García Nieto Rodríguez | 27/11/2025 | 16:00 | 18:00 | 2h | Requirements |

### Textual Analysis of the Use Case:

### Client:

<img width="1576" height="653" alt="image" src="https://github.com/user-attachments/assets/5d68f9f3-3547-4f62-a557-6562bdd42efa" />


### Server:
<img width="1822" height="465" alt="image" src="https://github.com/user-attachments/assets/6d156689-c123-45be-8401-634b118678f9" />



## Use case Diagrams

### Client Use Case Diagram:

<img width="875" height="556" alt="image" src="https://github.com/user-attachments/assets/f10887bb-f5dd-466b-800b-84ec77d827c1" />


### Server Use Case Diagram:
<img width="802" height="515" alt="image" src="https://github.com/user-attachments/assets/75c60c63-a6a8-4bf6-8e6a-ea1b088f6224" />


### Basic Workflow

### Client side:

<img width="917" height="196" alt="image" src="https://github.com/user-attachments/assets/ff65d10a-abb2-4c63-9948-527e61b93e02" />


### Server side:
<img width="1347" height="227" alt="image" src="https://github.com/user-attachments/assets/2a945dc4-8482-464b-9b31-4a2f0b22b77f" />


## Analysis

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 27/11/2025 | 18:30 | 20:30 | 2h | Analysis |
| Martín García Nieto Rodríguez | 27/11/2025 | 18:30 | 20:30 | 2h | Analysis |

### Static View - Client Diagram

<img width="1177" height="252" alt="image" src="https://github.com/user-attachments/assets/2f1f3803-01e3-48bf-8939-7019b7d7eb68" />


### Static View - Server Diagram

![WhatsApp Image 2025-11-26 at 10 22 16_b87d6825](https://github.com/user-attachments/assets/47715643-03e4-4927-ba3c-1319d6ea8e53)

### Dynamic View - Client Communication Diagram

<img width="1049" height="428" alt="image" src="https://github.com/user-attachments/assets/276f9fc9-ece0-440d-b8c7-5d26b5327a16" />


### Dynamic View - Server Communication Diagram

<img width="1019" height="303" alt="image" src="https://github.com/user-attachments/assets/fb854237-a1e1-473d-ad04-9d81fa02f545" />

---

## Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 28/11/2025 | 16:00 | 18:00 | 2h | Design |
| Martín García Nieto Rodríguez | 28/11/2025 | 16:00 | 18:00 | 2h | Design |
| Mohamed Amin El Harradji Aoury | 29/11/2025 | 10:00 | 12:00 | 2h | Design |
| Martín García Nieto Rodríguez | 29/11/2025 | 10:00 | 12:00 | 2h | Design |

**Total Design Hours:** 8 hours

---

### Client Class Diagram

<img width="1556" height="526" alt="image" src="https://github.com/user-attachments/assets/7c1d48f8-6ea2-479a-b13f-c78bb60bae3b" />


### Server Class Diagram
![WhatsApp Image 2025-11-26 at 10 33 49_c4f9282f](https://github.com/user-attachments/assets/13df92c1-4aae-47cc-b951-083768a017a8)


### Client Sequence Diagram:

<img width="1057" height="614" alt="image" src="https://github.com/user-attachments/assets/e2cce1dc-628c-44f6-bffa-1143bede6eb8" />


### Server Sequence Diagram:
![WhatsApp Image 2025-11-26 at 10 55 56_3ec036ef](https://github.com/user-attachments/assets/0acd748d-3c35-4acb-94c2-33f2ed26ec21)

---

## Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 29/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Martín García Nieto Rodríguez | 29/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Mohamed Amin El Harradji Aoury | 30/11/2025 | 10:00 | 12:00 | 2h | Implementation|
| Martín García Nieto Rodríguez | 30/11/2025 | 10:00 | 12:00 | 2h | Implementation|

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

### Client Application:

<img width="694" height="447" alt="image" src="https://github.com/user-attachments/assets/a0425da9-1d20-420b-93e6-71bf3a388578" />


### Server Application:


![WhatsApp Image 2025-11-28 at 14 36 17_b0f3736e](https://github.com/user-attachments/assets/e7eacfae-71f8-4cbe-9b66-63299161d143)


---
## Testing 

### Work Log


| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 30/11/2025 | 17:30 | 18:30 | 1h | Testing |
| Martín García Nieto Rodríguez | 30/11/2025 | 17:00 | 18:30 | 1h | Testing |
| Mohamed Amin El Harradji Aoury | 01/12/2025 | 10:00 | 12:00 | 2h | Testing |
| Martín García Nieto Rodríguez | 01/12/2025 | 10:00 | 12:00 | 2h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

### Client Application:

<img width="670" height="446" alt="image" src="https://github.com/user-attachments/assets/c771ac79-66f0-4394-9f1b-a6c3e92afcf4" />


### Server Application:


![WhatsApp Image 2025-11-28 at 14 38 03_c616bf81](https://github.com/user-attachments/assets/cce44ad3-b9ff-4847-9056-e43f70a142cb)


