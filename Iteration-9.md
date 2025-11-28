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

In this iteration, we develop Use Case 5 (UC05): Access electronic resources (databases, e-books, etc) with appropriate rights management 
This use case implements Functional Requirement FR-EST-05 Students (FR-EST-05) defined in Iteration #0.

### Objective

Allow students to access electronic academic resources—such as databases, e-books, journals, and digital collections—while ensuring proper rights management and secure authentication. This includes:
- Retrieving the list of electronic resources available to the student based on their institutional permissions
- Requesting access to a specific resource (database, e-book, journal, etc.)
- Validating access rights and licenses according to user role, agreements, and availability
- Initiating access sessions or redirecting the student to the provider with the correct authorization tokens
- Handling access denials and providing clear feedback to the student
- Ensuring secure communication and consistent rights enforcement

The system must ensure that all operations related to electronic resource access (resource listing, rights validation, authorization responses) are performed securely and consistently, and are available from both the Client Application (Desktop) and the Server Application.

---

## 📝 Requirements

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 24/11/2025 | 11:00 | 12:00 | 1h | Requirements |
| Inci Öcal                         | 24/11/2025 | 11:00 | 12:00 | 1h | Requirements |
| Ece Mina Örenler                  | 24/11/2025 | 11:00 | 12:00 | 1h | Requirements |

### Textual Analysis of Use Case
- Client textual analysis
<img width="1830" height="525" alt="image" src="https://github.com/user-attachments/assets/50f997a9-6226-4ac4-bbf0-a15bebdb8292" />

-Server textual analysis
<img width="1820" height="511" alt="image" src="https://github.com/user-attachments/assets/5b118d4f-f82a-4b64-85b8-3e7c3239a7ba" />


### Use Case Diagrams

#### Client Use Case Diagram
<img width="680" height="471" alt="image" src="https://github.com/user-attachments/assets/c5efb0bf-ca78-4189-983c-94ea14881aa3" />


**Description:** The client-side diagram shows the user interaction with the search interface, including input validation and result display.

#### Server Use Case Diagram
<img width="694" height="537" alt="image" src="https://github.com/user-attachments/assets/4daebc95-4476-4b3e-96b5-de533bef26af" />


**Description:** The server-side diagram illustrates database query processing and result retrieval logic.

---

### Basic Workflow

#### Client Side:
<img width="994" height="273" alt="image" src="https://github.com/user-attachments/assets/916ef7ad-cfcb-411f-8e72-e9491704ac21" />


#### Server Side:
<img width="1106" height="294" alt="image" src="https://github.com/user-attachments/assets/ac549a43-2b02-4127-a965-a1a52b3e9591" />


---

## 🔍 Analysis

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 24/11/2025 | 12:00 | 13:00 | 1h | Analysis |
| Inci Öcal                         | 24/11/2025 | 12:00 | 13:00 | 1h | Analysis |
| Ece Mina Örenler                  | 24/11/2025 | 12:00 | 13:00 | 1h | Analysis |

### Static View - Client Diagram
<img width="856" height="158" alt="image" src="https://github.com/user-attachments/assets/ef7e6c00-2586-43ef-aa74-01bfad8f751c" />

---

### Static View - Server Diagram
<img width="738" height="158" alt="image" src="https://github.com/user-attachments/assets/51bd3a87-1f04-42a9-a20b-2c2154398651" />

---

### Dynamic View - Communication Diagrams

#### Client Application Communication Diagram
<img width="1095" height="306" alt="image" src="https://github.com/user-attachments/assets/3bb3d0e5-558c-4069-af79-580c7982891e" />


**Description:** Shows the sequence of message exchanges between client components when performing a search operation.


---


#### Server Application Communication Diagram
<img width="1116" height="288" alt="image" src="https://github.com/user-attachments/assets/41a46d8c-129a-42de-8785-16c574fda6f6" />

**Description:** Illustrates the server-side message flow for processing search requests.


---

## 🎨 Design

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 25/11/2025 | 11:00 | 12:15 | 1h 15' | Analysis |
| Inci Öcal                         | 25/11/2025 | 11:00 | 12:15 | 1h 15' | Analysis |
| Ece Mina Örenler                  | 25/11/2025 | 11:00 | 12:15 | 1h 30' | Analysis |

---

### Client Class Diagram
<img width="1629" height="628" alt="image" src="https://github.com/user-attachments/assets/2c361d20-4bc8-423c-8bfe-69963b1b67d6" />


---

### Server Class Diagram
<img width="1407" height="436" alt="image" src="https://github.com/user-attachments/assets/5e3a9672-b0b1-474e-a63d-73f1adf7f20a" />


### Client Sequence Diagram:
<img width="1342" height="378" alt="image" src="https://github.com/user-attachments/assets/1c0af8fd-321b-46e4-b5fa-da2d7cbfff0a" />

### Server Sequence Diagram:
<img width="1592" height="551" alt="image" src="https://github.com/user-attachments/assets/b2d92872-21ad-4fd6-9b24-66994fad943e" />


## 💻 Implementation

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 27/11/2025 | 8:00 | 11:00 | 3h | Implementation |
| Inci Öcal                         | 27/11/2025 | 8:00 | 10:00 | 2h | Implementation |
| Ece Mina Örenler                  | 27/11/2025 | 8:00 | 10:00 | 2h | Implementation |

On this phase the diagram's methods and classes will be generated in Eclipse by applying Forwarding Engineering:

- Client Application:
<img width="340" height="272" alt="image" src="https://github.com/user-attachments/assets/21d6591d-249f-4262-a6ba-0772cd43c91c" />

- Server Application:
<img width="312" height="274" alt="image" src="https://github.com/user-attachments/assets/0daa7c35-e793-411d-b1cb-f47cd95c53a7" />

---
## 🧪 Testing

### Work Log

| Name | Date | Start Time | End Time | Duration | Phase |
|------|------|------------|----------|----------|-------|
| Francisco Javier Yébenes Cazallas | 28/11/2025 | 10:00 | 11:00 | 1h | Testing |
| Inci Öcal                         | 28/11/2025 | 10:00 | 12:00 | 2h | Testing |
| Ece Mina Örenler                  | 28/11/2025 | 10:00 | 12:00 | 2h | Testing |

On this phase the implemented code will be tested making use of unitary tests:

- Client Application:
<img width="359" height="487" alt="image" src="https://github.com/user-attachments/assets/a386ed5f-c31f-4775-a833-a39955861b68" />

- Server Application:
<img width="348" height="484" alt="image" src="https://github.com/user-attachments/assets/3a138984-5eef-4a02-aa6a-f165e1b57358" />
