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

In this iteration, we develop Use Case 14 (UC14): Manage bibliographic resources and subscriptions.
This use case implements Functional Requirement 4 Faculty and Researchers (FR-FAC-04) defined in Iteration #0.

### Objective

Allow faculty and researchers to manage bibliographic resources and research project subscriptions in a centralized and organized way, supporting academic work and research continuity. This includes:

- Registering and categorizing bibliographic resources (articles, books, datasets, journals, etc.)
- Updating resource metadata (title, authors, description, keywords, publication details)
- Managing subscription status for journals, repositories, and digital libraries
- Linking resources and subscriptions to specific research projects
- Controlling access permissions (public/private within the institution)
- Archiving or reactivating outdated or unused resources

The system must ensure that all operations related to bibliographic resources (creation, updates, associations, and subscription changes) are stored consistently and are available from both the Client Application (Desktop) and the Server Application.

---

## 📝 Requirements

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 27/11/2025 | 11:00 | 12:30 | 1h 30' | Requirements |
| Inci Öcal                         | 27/11/2025 | 11:00 | 12:30 | 1h 30' | Requirements |
| Ece Mina Örenler                  | 27/11/2025 | 11:00 | 12:00 | 1h     | Requirements |

### Textual Analysis of Use Case
- Client textual analysis
<img width="1780" height="560" alt="image" src="https://github.com/user-attachments/assets/6392ff2c-91ac-4cfc-80bb-82c448864bcd" />

-Server textual analysis
<img width="1793" height="546" alt="image" src="https://github.com/user-attachments/assets/c9e700ff-bb05-4a0a-a2b3-6853a0cf62bf" />

### Use Case Diagrams

#### Client Use Case Diagram
<img width="942" height="524" alt="image" src="https://github.com/user-attachments/assets/ef0c944f-25c5-48e8-ab77-1fb390768762" />

**Description:** The client-side diagram shows the user interaction with the search interface, including input validation and result display.

#### Server Use Case Diagram
<img width="791" height="503" alt="image" src="https://github.com/user-attachments/assets/dc054e19-dbce-4875-8181-e64fb15acac4" />

**Description:** The server-side diagram illustrates database query processing and result retrieval logic.

---

### Basic Workflow

#### Client Side:
<img width="1031" height="303" alt="image" src="https://github.com/user-attachments/assets/494f89c3-4b25-488e-9de7-872618aedf9f" />

#### Server Side:
<img width="867" height="206" alt="image" src="https://github.com/user-attachments/assets/01027239-bcc0-4322-afdf-d81dcb3e6824" />

---

## 🔍 Analysis

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 27/11/2025 | 12:30 | 14:30 | 2h | Analysis |
| Inci Öcal                         | 27/11/2025 | 12:30 | 14:30 | 2h | Analysis |
| Ece Mina Örenler                  | 27/11/2025 | 12:30 | 14:30 | 2h | Analysis |

### Static View - Client Diagram
<img width="752" height="168" alt="image" src="https://github.com/user-attachments/assets/5a747dc5-24e8-4c34-963e-40d6c1b4bf96" />

---

### Static View - Server Diagram
<img width="743" height="152" alt="image" src="https://github.com/user-attachments/assets/64ee82cc-aa15-422e-838d-313a4423870d" />

---

### Dynamic View - Communication Diagrams

#### Client Application Communication Diagram
<img width="1119" height="325" alt="image" src="https://github.com/user-attachments/assets/befbad8b-89a3-4c6e-bdbb-70294859609c" />

**Description:** Shows the sequence of message exchanges between client components when performing a search operation.


---


#### Server Application Communication Diagram
<img width="1178" height="338" alt="image" src="https://github.com/user-attachments/assets/4796e3f7-63a1-4ec9-a0fb-0d4918c27582" />

**Description:** Illustrates the server-side message flow for processing search requests.


---

## 🎨 Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 28/11/2025 | 12:00 | 13:00 | 1h | Analysis |
| Inci Öcal                         | 28/11/2025 | 12:00 | 13:00 | 1h | Analysis |
| Ece Mina Örenler                  | 28/11/2025 | 12:00 | 13:00 | 1h | Analysis |

---

### Client Class Diagram
<img width="1461" height="443" alt="image" src="https://github.com/user-attachments/assets/efa99d04-b1cc-4231-a433-4c1a3d582ab8" />

---

### Server Class Diagram
<img width="1364" height="414" alt="image" src="https://github.com/user-attachments/assets/c4b621de-eb84-42fa-9b89-1940f742c3bd" />


### Client Sequence Diagram:
<img width="1525" height="551" alt="image" src="https://github.com/user-attachments/assets/2883196a-a358-42a8-b3d2-4158651698fb" />

### Server Sequence Diagram:
<img width="1548" height="543" alt="image" src="https://github.com/user-attachments/assets/01892560-ab10-43a8-9af0-4bf36952bca3" />


## 💻 Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 01/12/2025 | 10:00 | 13:30 | 3h 30' | Implementation |
| Inci Öcal                         | 01/12/2025 | 10:00 | 13:30 | 3h 30' | Implementation |
| Ece Mina Örenler                  | 01/12/2025 | 10:00 | 13:00 | 3h | Implementation |

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

- Client Application:
<img width="511" height="338" alt="image" src="https://github.com/user-attachments/assets/649db058-b92d-4c72-8808-501f682cb8cb" />

- Server Application:
<img width="346" height="331" alt="image" src="https://github.com/user-attachments/assets/59594cb5-adcc-4841-9d90-4dc00fa44466" />

---
## 🧪 Testing

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 02/12/2025 | 10:00 | 12:00 | 2h | Testing |
| Inci Öcal                         | 02/12/2025 | 10:00 | 12:00 | 2h | Testing |
| Ece Mina Örenler                  | 02/12/2025 | 10:00 | 13:00 | 3h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

- Client Application:
<img width="388" height="542" alt="image" src="https://github.com/user-attachments/assets/7570546f-67df-4d4b-8755-64a9dfb2f255" />

- Server Application:
<img width="366" height="541" alt="image" src="https://github.com/user-attachments/assets/bb4a5a13-0be1-4002-89b4-7a428aefbfb7" />
