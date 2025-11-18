
**WORK DONE BY :** **Fran, Inci AND Ece** 💪 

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

In this iteration, we develop **Use Case 15 (UC15): Create and manage study groups**. This use case implements **Functional Requirement 5 Faculty and Researchers (FR-FAC-05)** defined in Iteration #0.

### Objective

Allow faculty and researchers to create and manage study groups that support collaborative learning and research activities, including:

- Creating new study groups by specifying name, description, topic and visibility (public/private)
- Adding and removing members from a study group
- Assigning roles within the group (owner, moderator, member)
- Updating group information (title, description, status)
- Managing group availability (active/inactive or archived)

The system must ensure that all operations related to study groups (creation, updates and membership changes) are stored consistently and are available from both the **Client Application** (Desktop) and the **Server Application**.

---

## 📝 Requirements

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 13/11/2025 | 16:00 | 18:00 | 2h | Requirements |
| Inci Öcal                         | 13/11/2025 | 16:00 | 18:00 | 2h | Requirements |
| Ece Mina Örenler                  | 13/11/2025 | 16:00 | 18:00 | 2h | Requirements |

### Textual Analysis of Use Case

**Note:** The textual analysis is identical for both client and server applications.
<img width="1633" height="500" alt="Captura de pantalla 2025-11-14 195833" src="https://github.com/user-attachments/assets/f4d8fa39-88f3-4270-b814-b783a76fcc60" />




### Use Case Diagrams

#### Client Use Case Diagram

<img width="908" height="506" alt="Captura de pantalla 2025-11-14 195956" src="https://github.com/user-attachments/assets/f96f144b-4539-431c-ae71-30b3ee70542d" />

**Description:** The client-side diagram shows the user interaction with the search interface, including input validation and result display.

#### Server Use Case Diagram

<img width="894" height="508" alt="Captura de pantalla 2025-11-14 195942" src="https://github.com/user-attachments/assets/aab1f837-99c1-492b-91d6-75b6bc2bd196" />

**Description:** The server-side diagram illustrates database query processing and result retrieval logic.

---

### Basic Workflow

#### Client Side:
<img width="800" height="300" alt="Captura de pantalla 2025-11-14 200008" src="https://github.com/user-attachments/assets/e5734c00-1aaa-4c3f-9c8d-7e03efa702ef" />


#### Server Side:
<img width="1376" height="353" alt="Captura de pantalla 2025-11-14 195922" src="https://github.com/user-attachments/assets/54d48b9b-3031-42e4-a691-99fde5d99eff" />


---

## 🔍 Analysis

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 13/11/2025 | 18:00 | 20:00 | 2h | Analysis |
| Inci Öcal                         | 13/11/2025 | 18:00 | 20:00 | 2h | Analysis |
| Ece Mina Örenler                  | 13/11/2025 | 18:00 | 20:00 | 2h | Analysis |

### Static View - Client Diagram

<img width="748" height="163" alt="image" src="https://github.com/user-attachments/assets/184e89e0-fbd8-4ab4-bd62-18d00797156c" />


---

### Static View - Server Diagram

<img width="754" height="186" alt="Captura de pantalla 2025-11-14 200040" src="https://github.com/user-attachments/assets/0eab5997-512b-4441-99ca-ff9b6d5bc415" />
---

### Dynamic View - Communication Diagrams

#### Client Application Communication Diagram

<img width="1017" height="325" alt="image" src="https://github.com/user-attachments/assets/77eca309-d0f8-4727-a369-1aa7d41f4711" />

**Description:** Shows the sequence of message exchanges between client components when performing a search operation.


---


#### Server Application Communication Diagram
<img width="972" height="350" alt="Captura de pantalla 2025-11-14 200046" src="https://github.com/user-attachments/assets/2994f331-d412-4d56-a74f-e9c23a44195b" />
**Description:** Illustrates the server-side message flow for processing search requests.


---

## 🎨 Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 14/11/2025 | 9:00 | 10:00 | 1h | Analysis |
| Inci Öcal                         | 14/11/2025 | 9:00 | 10:00 | 1h | Analysis |
| Ece Mina Örenler                  | 14/11/2025 | 9:00 | 10:00 | 1h | Analysis |

**Total Design Hours:** 8 hours

---

### Client Class Diagram

<img width="1376" height="506" alt="image" src="https://github.com/user-attachments/assets/e4d6d59b-4474-42f8-8de4-e9c3651b1f4e" />


---

### Server Class Diagram

<img width="1476" height="480" alt="image" src="https://github.com/user-attachments/assets/0a52469f-856a-42d9-802b-18f07a1061ac" />


### Client Sequence Diagram:

<img width="1224" height="455" alt="image" src="https://github.com/user-attachments/assets/ffc851a2-8677-4f29-ae71-714f7b26d644" />

### Server Sequence Diagram:
<img width="1175" height="383" alt="image" src="https://github.com/user-attachments/assets/49a1c41c-bf38-40a3-af00-8577866ae029" />


## 💻 Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 15/11/2025 | 10:00 | 12:00 | 2h     | Implementation |
| Inci Öcal                         | 15/11/2025 | 10:00 | 12:30 | 2h 30' | Implementation |
| Ece Mina Örenler                  | 15/11/2025 | 10:00 | 12:30 | 2h 30' | Implementation |

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

- Client Application:
<img width="370" height="269" alt="image" src="https://github.com/user-attachments/assets/48e35d1e-f1a7-421e-91eb-eb5ac2a67597" />

- Server Application:
<img width="358" height="279" alt="image" src="https://github.com/user-attachments/assets/0f5a8811-0621-4cb5-988c-f49ed29f4800" />

---
## 🧪 Testing

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 15/11/2025 | 16:00 | 18:00 | 2h | Testing |
| Inci Öcal                         | 15/11/2025 | 16:00 | 17:00 | 1h | Testing |
| Ece Mina Örenler                  | 15/11/2025 | 16:00 | 17:00 | 1h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

- Client Application:
<img width="353" height="437" alt="image" src="https://github.com/user-attachments/assets/666d7ccf-72e9-4957-8453-8d26be87c63a" />

- Server Application:
<img width="358" height="531" alt="image" src="https://github.com/user-attachments/assets/877b2a2e-8d94-4ff9-8285-6a1d7c71644c" />
