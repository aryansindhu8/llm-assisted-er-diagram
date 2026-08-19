# 🗄️ LLM-Assisted ER Diagram Design

An **LLM-assisted database design project** that uses locally running language models to generate and refine an Entity-Relationship (ER) diagram for a **Small College Database System**.

The project combines **Ollama, Llama 3, Gemma, Streamlit, LiteLLM, and Mermaid** to explore how large language models can assist with conceptual database design.

## 📌 Project Overview

The goal of this project was to use LLMs to transform a detailed description of a college's operations into a structured **15-entity ER diagram**.

The workflow involved:

1. Running local LLMs using Ollama
2. Building a Streamlit interface for multi-LLM prompting
3. Sending the same database-design prompt to multiple models
4. Comparing their generated responses
5. Selecting and refining the better design
6. Generating the final ER diagram in Mermaid `erDiagram` format
7. Rendering the Mermaid diagram as a visual ER diagram

The project demonstrates how generative AI can be incorporated into database design and modeling workflows.

---

## 🧠 Problem

The database represents the core academic and operational activities of a **small college**.

The original academic model contains 9 core entities covering areas such as:

* Professors
* Schools
* Departments
* Students
* Classes
* Courses
* Rooms
* Buildings
* Enrollment

The project extends this academic model with six additional operational entities:

* Libraries
* Library schedules
* Collaboration rooms
* Books
* Cafeterias
* Cafeteria employees

This results in a total of **15 entities**.

The assignment specifically required the AI-generated model to include six additional entities beyond the original nine.

---

## ✨ Key Features

* 🤖 Local LLM execution using Ollama
* 🦙 Llama 3 integration
* 💎 Gemma 2:2b integration
* 🖥️ Streamlit-based multi-LLM interface
* 🔌 LiteLLM integration
* 🗄️ Database schema modeling
* 🔗 Entity and relationship generation
* 🧾 Mermaid ER diagram generation
* 📊 Visual ER diagram rendering
* 🧠 LLM-assisted design comparison
* 📝 Design rationale documentation

---

## 🛠️ Technologies Used

* **Python**
* **Ollama**
* **Llama 3**
* **Gemma 2:2b**
* **Streamlit**
* **LiteLLM**
* **Mermaid**
* **Mermaid Live / MermaidFlow**
* **Entity-Relationship Modeling**
* **Database Design**

The assignment uses Ollama for local model execution and specifies installing `streamlit`, `ollama`, and `litellm`.

---

## 🏗️ Architecture

```text
                  ┌──────────────────────┐
                  │      User Prompt     │
                  │  College DB Design   │
                  └──────────┬───────────┘
                             │
                             ▼
                  ┌──────────────────────┐
                  │      Streamlit       │
                  │   Multi-LLM App      │
                  └──────────┬───────────┘
                             │
                ┌────────────┴────────────┐
                ▼                         ▼
       ┌─────────────────┐       ┌─────────────────┐
       │     Llama 3     │       │   Gemma 2:2b    │
       │    via Ollama   │       │    via Ollama   │
       └────────┬────────┘       └────────┬────────┘
                │                         │
                └────────────┬────────────┘
                             ▼
                   ┌─────────────────────┐
                   │ Compare LLM Outputs │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │   Selected / Refined│
                   │       ER Design     │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │ Mermaid erDiagram   │
                   │       Output        │
                   └──────────┬──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │    Visual ERD       │
                   └─────────────────────┘
```

---

# 🤖 Local Multi-LLM Workflow

The assignment uses Ollama to run language models locally on the user's computer.

The two models used for the multi-LLM experiment were:

```text
Llama 3
Gemma 2:2b
```

The application sends the same prompt to both models and displays their responses side by side.

The provided Streamlit implementation uses:

```python
from litellm import completion
```

and calls:

```python
completion(model="ollama/llama3", messages=messages)
```

and:

```python
completion(model="ollama/gemma2:2b", messages=messages)
```

The Streamlit interface is designed to compare the responses from both models.

---

## 🖥️ Streamlit Application

The application provides:

* A text input for the user's prompt
* A **Send** button
* Two side-by-side model outputs
* Separate sections for Llama 3 and Gemma 2:2b
* Error handling for individual model calls

The application can be started with:

```bash
streamlit run invokeMultipleLLMs.py
```

This launches the browser-based Streamlit interface.

---

# 🗃️ Database Design

The final ER diagram contains **15 entities** representing both academic and operational areas of a small college.

## Academic Entities

### PROFESSOR

Stores faculty information.

Key attributes include:

```text
PROF_NUM
DEPT_CODE
PROF_SPECIALTY
PROF_RANK
PROF_LNAME
PROF_FNAME
PROF_INITIAL
PROF_EMAIL
```

### SCHOOL

Stores school-level information:

```text
SCHOOL_CODE
SCHOOL_NAME
PROF_NUM
```

### DEPARTMENT

Stores academic department information:

```text
DEPT_CODE
DEPT_NAME
SCHOOL_CODE
PROF_NUM
```

### STUDENT

Stores student information:

```text
STU_NUM
DEPT_CODE
STU_LNAME
STU_FNAME
STU_INITIAL
STU_EMAIL
PROF_NUM
```

### CLASS

Stores scheduled class information:

```text
CLASS_CODE
CLASS_SECTION
CLASS_TIME
CRS_CODE
PROF_NUM
ROOM_CODE
```

### COURSE

Stores course information:

```text
CRS_CODE
DEPT_CODE
CRS_TITLE
CRS_DESCRIPTION
CRS_CREDIT
```

### ROOM

Stores classroom and room information:

```text
ROOM_CODE
ROOM_TYPE
BLDG_CODE
```

### BUILDING

Stores building information:

```text
BLDG_CODE
BLDG_NAME
BLDG_LOCATION
```

### ENROLL

Associates students with classes:

```text
CLASS_CODE
STU_NUM
ENROLL_DATE
ENROLL_GRADE
```

---

# 🏫 Additional Entities

The six additional entities were selected to represent operational areas beyond the academic core.

## LIBRARY

```text
LIBRARY_ID
BLDG_CODE
NO_OF_FLOORS
NO_OF_COLLAB_ROOMS
NO_OF_BOOKS
NO_OF_ROOMS
NO_OF_PRINTERS
OPERATIONAL_DAYS
```

The library is connected to the college's building infrastructure and provides access to schedules, books, and collaboration rooms.

## LIBRARY_SCHEDULE

```text
SCHEDULE_ID
LIBRARY_ID
OPENING_HOURS
CLOSING_HOURS
DAY_OF_WEEK
```

Represents library operating schedules.

## COLLAB_ROOM

```text
COLLAB_ROOM_ID
LIBRARY_ID
FLOOR_NO
COLLAB_ROOM_NO
STATUS
CAPACITY
HAS_ZOOM_SCREEN
```

Represents collaborative study rooms available inside libraries.

## BOOK

```text
BOOK_ID
LIBRARY_ID
FLOOR_NO
SHELF_NO
SHELF_ROW
PAGES
BOOK_TITLE
GENRE
AUTHOR
ISBN
AVAILABLE_COPIES
```

Represents books maintained by the library.

## CAFETERIA

```text
CAFETERIA_ID
CAFETERIA_NAME
CAFETERIA_LOCATION
NO_OF_SEATS
CAFETERIA_MANAGER
NO_OF_EMPLOYEES
BLDG_CODE
```

Represents cafeteria facilities operating within college buildings.

## CAFETERIA_EMPLOYEE

```text
EMP_ID
CAFETERIA_ID
EMP_NAME
EMP_EMAIL
WORKER_TYPE
NO_OF_HOURS_ALLOWED
SALARY
```

Represents employees working for cafeterias.

---

# 🔗 Relationships

The final ERD contains relationships between the academic entities and the six newly introduced operational entities.

Major relationships include:

```text
PROFESSOR → SCHOOL
PROFESSOR → DEPARTMENT
PROFESSOR → CLASS
PROFESSOR → STUDENT

SCHOOL → DEPARTMENT

DEPARTMENT → COURSE
DEPARTMENT → STUDENT
DEPARTMENT → PROFESSOR

STUDENT → ENROLL
CLASS → ENROLL

ROOM → CLASS
COURSE → CLASS

BUILDING → ROOM
BUILDING → LIBRARY
BUILDING → CAFETERIA

LIBRARY → LIBRARY_SCHEDULE
LIBRARY → COLLAB_ROOM
LIBRARY → BOOK

CAFETERIA → CAFETERIA_EMPLOYEE
```

These relationships capture academic administration as well as campus facilities and services.

---

# 📊 Final ER Diagram

The final diagram was generated in **Mermaid `erDiagram` format** and rendered into a visual ER diagram.

The assignment specifically requires the LLM to output the ER diagram using Mermaid syntax before rendering it as a visual diagram.

### Mermaid Source

The final Mermaid source is stored in:

```text
diagrams/ER_Diagram.svg
```

The visual ER diagram is stored in:

```text
diagrams/ER_Diagram.png
```

### ER Diagram

![Final ER Diagram](diagrams/ER_Diagram.png)

---

# 🧪 LLM Experiment

The project also documents the process used to obtain the ER design from the LLMs.

### Prompt

The prompt explicitly defines:

* The 15 required entities
* Primary keys
* Foreign keys
* Entity attributes
* Relationship descriptions
* Cardinalities
* Mermaid output requirements

The complete prompt is available in:

```text
Prompt/Prompt.txt
```

### LLM Output

The generated Mermaid response is stored in:

```text
LLM_Output/LLM_Output.txt
```

This makes the project reproducible and allows the generated schema to be reviewed independently of the final diagram.

---

# 🧠 Design Decisions

Six additional entities were selected to extend the academic model into broader college operations:

### 1. Library

Represents the college's library infrastructure and connects to a building.

### 2. Library Schedule

Stores opening and closing information across different days.

### 3. Collaboration Room

Represents reservable/shared spaces within the library.

### 4. Book

Represents library inventory and availability.

### 5. Cafeteria

Represents dining facilities within college buildings.

### 6. Cafeteria Employee

Represents employees associated with each cafeteria.

These choices were made to extend the original academic schema into campus services and facilities while keeping the number of newly introduced entities at the required six.

---

# 📝 LLM-Assisted Design Process

The project demonstrates an iterative approach to database design using LLMs:

```text
Problem Description
        ↓
Detailed Prompt
        ↓
Multiple LLM Responses
        ↓
Compare Candidate Designs
        ↓
Select Better Design
        ↓
Validate Mermaid Syntax
        ↓
Render ER Diagram
        ↓
Document Design Decisions
```

The assignment explicitly asks the student to examine the outputs from the two LLMs and choose the better ER design rather than submitting both diagrams.

---

# 📸 Screenshots

## Multi-LLM Prompt Generator

![Multi-LLM Prompt Generator](screenshots/multi-llm-prompt.png)

## Multi-LLM Output

![Multi-LLM Output](screenshots/multi-llm-output.png)

## Prompt Used for ER Design

![ER Diagram Prompt](screenshots/Prompt_Screenshot.png)

## LLM Output

![LLM Output](screenshots/LLM_Output_Screenshot_Part-1.png)
![LLM Output](screenshots/LLM_Output_Screenshot_Part-2.png)

## Final ER Diagram

![Final ER Diagram](diagrams/ER_Diagram.png)

---

# 💡 What I Learned

Through this project, I gained hands-on experience with:

* Entity-Relationship modeling
* Database schema design
* Identifying entities and relationships from requirements
* Primary-key and foreign-key design
* Relationship cardinality
* Designing normalized relational structures
* Using LLMs for database modeling
* Running LLMs locally with Ollama
* Comparing outputs from multiple language models
* Building a Streamlit AI application
* Using LiteLLM to abstract model calls
* Generating Mermaid ER diagrams
* Validating and rendering Mermaid syntax
* Documenting database design decisions
* Understanding the strengths and limitations of locally hosted LLMs

---

# ⚠️ LLM Limitations Observed

One important observation from the project was that small locally hosted models can produce inconsistent or incomplete database-design responses.

The multi-LLM experiment was useful for comparing different model outputs and understanding where human review remains important.

For database schema design, the final result should therefore be reviewed for:

* Missing entities
* Incorrect relationships
* Incorrect cardinalities
* Poor attribute placement
* Invalid Mermaid syntax
* Inconsistent primary/foreign-key definitions

This human-in-the-loop review was an important part of the workflow.

---

# 📁 Repository Structure

```text
llm-assisted-er-diagram/
│
├── README.md
├── HW1_Reasoning.txt
│
├── Prompt/
│   ├── Prompt.txt
│   ├── Prompt_Screenshot.png
│   └── Prompt_Output_Screenshot.png
│
├── LLM_Output/
│   ├── LLM_Output.txt
│   ├── LLM_Output_Screenshot_Part-1.png
│   └── LLM_Output_Screenshot_Part-2.png
│
├── diagrams/
│   ├── ER_Diagram.png
│   └── ER_Diagram.svg
│
└── screenshots/
    ├── multi-llm-prompt.png
    └── multi-llm-output.png
```

---

# 👤 Author

**YOUR NAME**

* **LinkedIn:** [LinkedIn Profile](https://www.linkedin.com/in/aryansindhu/)
* **GitHub:** [GitHub Profile](https://github.com/aryansindhu8/)

---

⭐ If you found this project interesting, feel free to star the repository.
