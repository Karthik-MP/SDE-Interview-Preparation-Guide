# Repository Question Ingestion & Structuring Guidelines

This document defines the strict rules and standards for processing, categorizing, and appending interview questions and answers added to this repository.

---

## 1. Directory & File Mapping Rules

When questions are provided (whether mixed or topic-specific), categorize them into their respective domain directories and markdown files according to the following mapping:

| Category / Topic | Target File Path |
| :--- | :--- |
| **Java Core / OOP / Concurrency** | `language/java.md` |
| **Spring Boot / Spring Framework** | `backend/spring-boot.md` |
| **REST APIs & HTTP Standards** | `backend/rest-api.md` |
| **Microservices / High-Level System Design (HLD)** | `system-design/microservices.md` |
| **Low-Level Design (LLD) & Design Patterns** | `system-design/lld-design-patterns.md` |
| **Apache Kafka / Message Queues** | `kafka/kafka.md` |
| **SQL & Database Optimization** | `database/sql.md` |
| **Real-World Scenarios / Project Architecture** | `project-scenarios/project-scenarios.md` |
| **Coding & Data Structures / Algorithms** | `coding/coding-questions.md` |
| **Frontend - React** | `frontend/react.md` |
| **Frontend - Angular** | `frontend/angular.md` |

> **Note:** If a target folder or `.md` file does not exist when adding new questions, **automatically create the directory structure and initialize the markdown file**.

---

## 2. Sequential Question Numbering Rule

1. **New Files**: Questions must start at `1` (`### Q1: <Question Title>`).
2. **Existing Files**: Before appending new questions:
   - Check the highest existing question number (`N`).
   - Append new questions starting sequentially from `N + 1`.
3. **No Duplicate Numbers**: Never restart numbering at `1` inside an existing file. Always maintain a continuous sequential sequence across additions.

---

## 3. Duplicate Prevention Rule

- **No Repeated Questions**: Before appending a new question, always scan the target markdown file (and related files if necessary) to ensure the same question (or a highly similar variation) has not already been added.
- If a question already exists, **DO NOT append it again**. You may choose to enhance the existing answer if the new input provides better insights, but avoid creating duplicate entries.

---

## 4. Question Entry Formatting Standard

**Mandatory Parameters Rule:** You must make sure to include the `Category` and `Difficulty` parameters for **all** questions. Every question entry added to a markdown file must strictly follow this format:

```markdown
### Q{N}: {Question Text}

- **Category**: {Sub-topic / Domain} (e.g., Java Collections / Hashing)
- **Difficulty**: {Basic / Intermediate / Advanced}

#### Key Answer / Explanation
{Clear, detailed, and technically accurate explanation. Include code snippets, SQL queries, or architectural diagrams where applicable.}

```

---

## 5. Execution Protocol for Assistant / Contributors

Whenever new input containing questions is provided to this repository:
1. Parse and extract all questions from the input.
2. Group questions by their respective category.
3. For each group:
   - Locate or create the target markdown file.
   - Read existing question count `N`.
   - Append each question sequentially starting from `N + 1` with complete, production-grade answers and code examples.
4. Update or verify index tables if present.

---

## 6. Company-Specific Questions Rule

Whenever a set of interview questions is provided alongside a specific **Company Name** and **Position**:
1. Log these questions into a dedicated file named `company-specific-question.md` (create it in the repository root if it doesn't exist).
2. Append the questions to a Markdown table with the following strict column format:
   `| Company | Position | Relevant Question (No Answer) |`
3. Do **not** include the answers in this table (to keep it compact and readable as an index). 
4. The answers should still be categorized and maintained in their respective domain files (e.g., `language/java.md`) following the standard ingestion rules.

---

## 7. External Resources Rule

Whenever an external link, repository, or study material is provided:
- Append it to `resource.md` at the root of the repository.
- Include the URL and a brief description of the material (e.g., "Machine Coding Interview Questions").


