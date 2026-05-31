# ER Diagrams — Topic Overview

## Database Design Steps

1. Requirements Gathering
2. Create a Conceptual Model (e.g., ER model)
3. Choose the appropriate DBMS
4. Map the Conceptual Model into an Implementation Model (Schema)
5. Refine and Implement the Schema using the DBMS language

---

## Requirements

**What they are:** Specifications stating what a database should do and how.

**Types:**
- **Functional** — what the product should do
- **User** — characteristics of the intended user group
- **Usability** — ease of use considerations
- **Environmental** — context of deployment
- **Data** — type, size, volatility, accuracy, and persistence of data

**Data Gathering Techniques:** questionnaires, interviews (structured/unstructured), and observation. A combination is recommended.

---

## Conceptual Design

The main methodology covered is **Entity Relationship (ER) Diagrams**. Others include Enhanced ER (EER) and UML Class Diagrams.

**Step 1:** Analyze requirements to identify entities, attributes, and relationships.

---

## ER Model Core Concepts

### Entities
- Represent real-world objects or things in the mini-world (e.g., EMPLOYEE, PROJECT)
- Described by their attributes
- Typically nouns
- Entities with the same attributes are grouped into an **entity type**

### Attributes
- Properties that describe an entity (e.g., Name, SSN, Salary)
- Each attribute has a **value set (domain)** — e.g., string, integer, date
- **Types of attributes:**
  - **Simple** — single atomic value (e.g., SSN, Sex)
  - **Multi-valued** — multiple values allowed (e.g., Locations); denoted as `{Locations}`
  - **Composite** — made up of sub-components (e.g., Address → Street, City, State, Zip)
  - **Key attribute** — uniquely identifies each entity; underlined in diagrams

### Relationships
- Connect two or more distinct entities with a specific meaning (e.g., EMPLOYEE *manages* DEPARTMENT)
- Typically verbs
- Grouped into **relationship types**; instances form a **relationship set**
- Attributes can belong to a relationship when they don't uniquely describe either entity alone (e.g., `Start_date` on MANAGES)

---

## Key Attribute Rules

- Each entity type should have at least one key attribute — a field with a unique value per entity instance
- An entity may have more than one key (e.g., a CAR has both VIN and VehicleTagNumber)
- Composite keys are allowed (e.g., VehicleTagNumber = Number + State)

---

## Entity Sets vs. Entity Types

| Term | Meaning |
|---|---|
| Entity Type | The schema/template describing a category of entities |
| Entity Set | The current collection of entity instances stored in the database |

---

## Placing Attributes Correctly

Ask: *which entity does this attribute uniquely describe?*

- If it belongs clearly to one entity → place it on that entity
- If it's ambiguous (associated with two entities) → place it on the **relationship** between them
- Example: `Start_date` of a department manager belongs to the MANAGES relationship, not to EMPLOYEE or DEPARTMENT alone

---

## COMPANY Database Example Summary

| Entity | Key Attribute | Notable Attributes |
|---|---|---|
| EMPLOYEE | SSN | Name (FName, MInitial, LName), Address, Sex, Salary, BirthDate |
| DEPARTMENT | Number | Name, Locations (multi-valued) |
| PROJECT | Number | Name, Location |
| DEPENDENT | (none standalone) | Name, Sex, BirthDate, Relationship |

**Relationships identified:**
- EMPLOYEE **manages** DEPARTMENT *(with Start_date)*
- DEPARTMENT **controls** PROJECT
- EMPLOYEE **works_for** DEPARTMENT
- EMPLOYEE **works_on** PROJECT *(with Hours)*
- EMPLOYEE **supervises** EMPLOYEE *(recursive)*
- EMPLOYEE **has** DEPENDENT


==========================================================================================================================


# ER Diagrams — Concise Overview

## Database Design Steps

1. Requirements gathering
2. Create a conceptual model (ER model)
3. Choose a DBMS
4. Map the conceptual model to an implementation schema
5. Refine and implement using the DBMS language

---

## Relationship Constraints

### Cardinality Ratios (maximum participation)

| Type | Notation | Example |
|------|----------|---------|
| One-to-One | 1:1 | One capital governs one country |
| Many-to-One | N:1 | Many cities belong to one country |
| Many-to-Many | M:N | A person can travel to many countries; a country can be visited by many people |

### Participation Constraints (minimum participation)

- **Total** (double line) — every entity must participate in the relationship (existence-dependent)
- **Partial** (single line) — some entities may not participate

---

## Role Names

- Each entity type plays a **role** in a relationship.
- Role names clarify meaning, especially in recursive relationships.
- If the role name matches the entity name (e.g. EMPLOYEE in WORKS_FOR), it can be omitted from the diagram.

---

## Recursive Relationships

- Used when an entity type relates to **itself**.
- Example: an EMPLOYEE can also be a SUPERVISOR.
- **Wrong approach:** creating a duplicate SUPERVISOR entity (causes data conflicts).
- **Correct approach:** a recursive SUPERVISION relationship on EMPLOYEE, with two role labels — *Supervisor* and *Supervisee*.
- Cardinality: one employee can supervise N employees, but is supervised by only 1.

---

## Weak Entities

- A **weak entity** has no unique key of its own.
- It is identified by combining its **partial key** (dashed underline) with the primary key of its **owner entity**.
- Represented with a **double rectangle**; its identifying relationship uses a **double diamond**.
- Must have **total participation** in the identifying relationship.
- Must be in a **1:N** relationship with its owner (one owner, many weak entities).

**Example:** DEPENDENT is a weak entity owned by EMPLOYEE.

---

## Derived Attributes

- An attribute whose value can be **computed** from another stored attribute.
- Shown with a **dashed ellipse**.
- Example: `Age` can be derived from `Birthdate`; `Number_of_employees` can be derived by counting employees in a department.

---

## Complex Attributes

- Composite and multivalued attributes can be **nested arbitrarily**.
- Notation:
  - Composite attributes → grouped in `( )`
  - Multivalued attributes → enclosed in `{ }`
- Example:
  ```
  {Address_phone(
    {Phone(Area_code, Phone_number)},
    Address(Street_address(Number, Street, Apt_number), City, State, Zip)
  )}
  ```

---

## Company ERD — Summary of Relationships

| Relationship | Cardinality | Participation |
|---|---|---|
| EMPLOYEE – WORKS_FOR – DEPARTMENT | N:1 | Total (employee), Partial (department) |
| EMPLOYEE – MANAGES – DEPARTMENT | 1:1 | Total (department), Partial (employee) |
| DEPARTMENT – CONTROLS – PROJECT | 1:N | — |
| EMPLOYEE – WORKS_ON – PROJECT | M:N | Partial (employee), Total (project) |
| EMPLOYEE – SUPERVISION – EMPLOYEE | 1:N (recursive) | — |
| EMPLOYEE – DEPENDENT_OF – DEPENDENT | 1:N | Partial (employee), Total (dependent) |


=======================================================================================================



# ER Diagrams — Concise Overview
*Database Fundamentals | Dr. Sergio Pisano*

---

## Database Design Steps
1. Requirements Gathering
2. Create a Conceptual (ER) Model
3. Choose a DBMS
4. Map the Conceptual Model to an Implementation Schema
5. Refine and Implement using DBMS Languages

---

## (Min, Max) Notation for Structural Constraints
Placed on each entity's participation in a relationship. Specifies that each entity participates in **at least min** and **at most max** relationship instances.

- Default (no constraint): `min=0, max=N`
- Rules: `min ≤ max`, `min ≥ 0`, `max ≥ 1`

**Company ERD Examples:**
| Relationship | Constraint | Meaning |
|---|---|---|
| EMPLOYEE – MANAGES – DEPARTMENT | Employee: (0,1) / Dept: (1,1) | Employee may manage at most one dept; every dept must have exactly one manager |
| EMPLOYEE – WORKS_FOR – DEPARTMENT | Employee: (1,1) / Dept: (4,N) | Employee works for exactly one dept; dept must have at least 4 employees |
| EMPLOYEE – WORKS_ON – PROJECT | Both: (1,N) | Each employee works on ≥1 project; each project has ≥1 employee |
| EMPLOYEE – DEPENDENT_OF – DEPENDENT | Employee: (0,N) / Dependent: (1,1) | Employee may have no dependents; each dependent belongs to exactly one employee |
| EMPLOYEE – SUPERVISION – EMPLOYEE | Supervisor: (0,N) / Supervisee: (0,1) | An employee may supervise many or none; an employee is supervised by at most one |

---

## Relationships of Higher Degree

- **Binary** = degree 2, **Ternary** = degree 3, **n-ary** = degree n
- An n-ary relationship is **not** equivalent to n binary relationships — the meaning may differ
- Constraints are harder to specify as degree increases

### Reading Ternary Relationships
Isolate two entities and ask: *for one instance of each, how many instances of the third entity correspond?* Repeat for all three pairs.

---

## Ternary Relationship: SUPPLIER – SUPPLY – PROJECT – PART
- SUPPLIER + PART → many PROJECTS
- SUPPLIER + PROJECT → many PARTS
- PROJECT + PART → many SUPPLIERS

### Three Representation Options

**(a) Ternary Relationship** — directly relates all three entities as a single instance `(s, j, p)`.

**(b) Three Binary Relationships** — CAN_SUPPLY, USES, SUPPLIES. The existence of pairs `(s,p)`, `(j,p)`, `(s,j)` does **not** imply the triple `(s,j,p)` exists. The meaning changes.

**(c) Ternary to Entity (Best Option)** — Convert the ternary relationship into a weak entity (or regular entity with a surrogate key like `supply_id`) with three binary identifying relationships. Preferred when tools only support binary relationships.

---

## ER Diagram Notation Summary

| Symbol | Meaning |
|---|---|
| Rectangle | Entity |
| Double Rectangle | Weak Entity |
| Diamond | Relationship |
| Double Diamond | Identifying Relationship |
| Oval | Attribute |
| Underlined Oval | Key Attribute |
| Double Oval | Multivalued Attribute |
| Nested Ovals | Composite Attribute |
| Dashed Oval | Derived Attribute |
| Double line to entity | Total Participation |
| `1` / `N` on line | Cardinality Ratio |
| `(min, max)` on line | Structural Constraint |

---

## Database Design Principles

1. **Accuracy** — Represent all entities, attributes, relationships, keys, and constraints correctly. Use appropriate names. Avoid adding implied/redundant relationships.

2. **Avoid Redundancy** — Don't represent the same fact in two or more ways. Redundancy wastes space and causes inconsistency.

3. **Don't Overuse Entity Types** — An entity type should either have a non-key attribute, or be the "many" side of a relationship. If neither applies, use a simple attribute instead.

4. **Don't Overuse Weak Entity Types** — Prefer assigning unique IDs (SSN, VIN, etc.). Use weak entities only when no global authority can create unique IDs (e.g., player numbers across all football teams worldwide).

---

## Other ER Notations

| Notation | Origin | Notes |
|---|---|---|
| **Peter Chen** | 1976 | Standard notation used in this course |
| **Barker's Notation** | ~1981, adopted by Oracle | Uses crow's-foot symbols for cardinality |
| **Arrow's Notation** | Various | Less common; uses arrows for direction |

---

## UML Class Diagrams (1990s)

Used for both database design and object-oriented software design. Each class is represented as a three-section box:
1. **Class name** (top)
2. **Attributes** (middle)
3. **Operations/methods** (bottom — not present in basic ER)

Relationships are called **associations** and are drawn as lines between classes. Multiplicity notation (e.g., `1..1`, `0..*`) replaces (min, max) notation.
