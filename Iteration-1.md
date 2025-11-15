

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

## 🎯 Goal of the Iteration

In this iteration, we develop **Use Case 1 (UC1): Search Bibliographic Catalog**. This use case implements **Functional Requirement 1 (FR1)** defined in Iteration #0.

### Objective

Allow users to search the library's bibliographic catalog efficiently based on various criteria:
- Title
- Author
- Subject
- Publication date

The system must ensure accurate and relevant search results are retrieved from both the **Client Application** (Desktop) and **Server Application**.

---

##  Requirements 

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 13/11/2025 | 17:30 | 19:30 | 2h | Requirements |
| Martín García Nieto Rodríguez | 13/11/2025 | 17:30 | 19:30 | 2h | Requirements |

### Textual Analysis of Use Case

**Note:** The textual analysis is identical for both client and server applications.
<img width="899" height="198" alt="image" src="https://github.com/user-attachments/assets/2e1b43b4-ba11-4de5-bb2c-c43a04f0dde6" />




### Use Case Diagrams

#### Client Use Case Diagram

<img width="852" height="405" alt="image" src="https://github.com/user-attachments/assets/b0bc76a9-081a-4dd3-adf0-e0d2741607fa" />

**Description:** The client-side diagram shows the user interaction with the search interface, including input validation and result display.

#### Server Use Case Diagram

<img width="827" height="460" alt="image" src="https://github.com/user-attachments/assets/2101ba9b-70e5-4bb9-91b2-fa6799269ffb" />


**Description:** The server-side diagram illustrates database query processing and result retrieval logic.

---

### Basic Workflow

#### Client Side:
<img width="905" height="155" alt="image" src="https://github.com/user-attachments/assets/9abfc224-4f4d-434f-831f-ab5381ee9581" />


#### Server Side:
<img width="896" height="171" alt="image" src="https://github.com/user-attachments/assets/20316233-5b22-4d30-aec0-9ca123975ad1" />


---

## Analysis

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 13/11/2025 | 17:30 | 19:30 | 2h | Analysis |
| Martín García Nieto Rodríguez | 13/11/2025 | 17:30 | 19:30 | 2h | Analysis |

### Static View - Client Diagram

<img width="974" height="185" alt="image" src="https://github.com/user-attachments/assets/ff7b3338-89cb-4001-b216-0d5138812bb7" />



---

### Static View - Server Diagram

<img width="952" height="196" alt="image" src="https://github.com/user-attachments/assets/6f3446db-6e6d-4500-a502-9ad118d9bf79" />
---

### Dynamic View - Communication Diagrams

#### Client Application Communication Diagram

<img width="939" height="260" alt="image" src="https://github.com/user-attachments/assets/99231d78-a794-43c3-9228-8734ced7c7d5" />

**Description:** Shows the sequence of message exchanges between client components when performing a search operation.


---


#### Server Application Communication Diagram
<img width="1386" height="360" alt="image" src="https://github.com/user-attachments/assets/c506d234-be78-4592-b9ef-19d3a5997630" />

**Description:** Illustrates the server-side message flow for processing search requests.


---

## Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 13/11/2025 | 17:30 | 19:30 | 2h | Design |
| Martín García Nieto Rodríguez | 13/11/2025 | 17:30 | 19:30 | 2h | Design |
| Mohamed Amin El Harradji Aoury | 14/11/2025 | 10:30 | 12:30 | 2h | Design |
| Martín García Nieto Rodríguez | 14/11/2025 | 10:30 | 12:30 | 2h | Design |

**Total Design Hours:** 8 hours

---

### Client Class Diagram

<img width="959" height="359" alt="image" src="https://github.com/user-attachments/assets/ea96e116-383d-4d1f-8d13-f16b6d8dd880" />


---

### Server Class Diagram

<img width="931" height="387" alt="image" src="https://github.com/user-attachments/assets/6888a129-9e10-47d0-9ae0-02f88143c765" />


### Client Sequence Diagram:

<img width="908" height="331" alt="image" src="https://github.com/user-attachments/assets/00bd5289-b8cf-49c1-b154-d8eaa8773513" />

### Server Sequence Diagram:
<img width="1489" height="702" alt="image" src="https://github.com/user-attachments/assets/a8463794-8112-42da-967c-ea8225d562e1" />


## Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 13/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Martín García Nieto Rodríguez | 13/11/2025 | 14:30 | 16:30 | 2h | Implementation|
| Mohamed Amin El Harradji Aoury | 14/11/2025 | 10:00 | 12:00 | 2h | Implementation|
| Martín García Nieto Rodríguez | 14/11/2025 | 10:00 | 12:00 | 2h | Implementation|

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

Client Application:

<img width="436" height="257" alt="image" src="https://github.com/user-attachments/assets/0d7e5346-a6c4-4ddf-a290-450fea0e0fd0" />


Server Application:

<img width="448" height="274" alt="image" src="https://github.com/user-attachments/assets/16d616f5-371c-49fd-890c-c8db795db0c5" />



---
## Testing 

### Work Log


| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Mohamed Amin El Harradji Aoury | 14/11/2025 | 17:30 | 18:30 | 1h | Testing |
| Martín García Nieto Rodríguez | 14/11/2025 | 17:00 | 18:30 | 1h | Testing |
| Mohamed Amin El Harradji Aoury | 15/11/2025 | 10:00 | 12:00 | 2h | Testing |
| Martín García Nieto Rodríguez | 15/11/2025 | 10:00 | 12:00 | 2h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

Client Application:

<img width="421" height="221" alt="image" src="https://github.com/user-attachments/assets/b0787cb1-a89f-412b-b795-9693d95cebb3" />


Server Application:

<img width="456" height="318" alt="image" src="https://github.com/user-attachments/assets/567845f6-67bc-4627-9dcc-875c5c84883c" />
