# Prompt Iteration Log

## Task

**Create a College Event Management System**

This prompt engineering exercise demonstrates how a simple prompt can be improved step by step using different prompt engineering techniques. Each iteration adds one technique and analyzes how it changes the quality of the AI-generated response.

---

# Baseline (Run 1)

## Technique

**Naive Prompt**

### Prompt

```text
Create an Event Management System.
```

### Output (Representative Excerpt)

> Sure! What kind of website do you want to build?
>
> Here are some ideas:
>
> * Portfolio Website
> * College Event Management
> * E-commerce Store
> * Restaurant Website
> * Blog Website

### Notes

**What changed?**

* This is the original prompt with no prompt engineering techniques.

**What actually improved?**

* Nothing improved because this is the baseline.

**What still failed?**

* The prompt was too vague, so the AI asked for clarification instead of generating the required solution.

---

# Version 1 (Run 2)

## Technique

**Role Assignment**

### Prompt

```text
You are a senior full-stack developer.

Create an Event Management System.
```

### Output (Representative Excerpt)

> A College Event Management System is a web application that allows administrators to manage events and enables students to register for events, track attendance, and download certificates.
>
> Tech Stack:
>
> * HTML
> * CSS
> * JavaScript
> * Node.js
> * Express.js
> * MongoDB

### Notes

**What changed?**

* Assigned the AI the role of a senior full-stack developer.

**What actually improved?**

* The AI responded with a more technical and implementation-focused answer, including a suitable technology stack and project modules.

**What still failed?**

* The response remained generic and did not explain the project's purpose or intended users.

---

# Version 2 (Run 3)

## Technique

**Context & Motivation**

### Prompt

```text
You are a senior full-stack developer.

Create a College Event Management System.

The goal is to reduce manual event management and make it easier for administrators to organize events while allowing students to register online and track their attendance.
```

### Output (Representative Excerpt)

> The College Event Management System is a web-based application that automates the process of managing college events. It reduces manual work by allowing administrators to create and manage events while enabling students to register online, track attendance, and download participation certificates.

### Notes

**What changed?**

* Added the purpose and motivation behind the project.

**What actually improved?**

* The AI focused on solving the real problem instead of simply listing features. The response became more relevant and goal-oriented.

**What still failed?**

* The structure of the response was inconsistent and not easy to reuse.

---

# Version 3 (Run 4)

## Technique

**Few-Shot Examples**

### Prompt

```text
You are a senior full-stack developer.

Create a College Event Management System.

The goal is to reduce manual event management and make it easier for administrators to organize events while allowing students to register online and track their attendance.

Example:

Project: Library Management System

Output:
- Overview
- Features
- Database
- API Endpoints
- Folder Structure

Now generate the College Event Management System using the same format.
```

### Output (Representative Excerpt)

> Project: College Event Management System
>
> Overview
>
> Features
>
> Database
>
> API Endpoints
>
> Folder Structure

### Notes

**What changed?**

* Added an example showing the desired response format.

**What actually improved?**

* The AI followed the example closely and produced a consistently structured response that was easier to understand and reuse.

**What still failed?**

* Some sections became more detailed than necessary and included extra implementation details.

---

# Version 4 (Run 5)

## Technique

**Output Structure**

### Prompt

```text
Present the response using the following headings:

# Overview
# Features
# Database
# API Endpoints
# Folder Structure

Keep each section concise.
```

### Output (Representative Excerpt)

> Overview
>
> Features
>
> Database
>
> API Endpoints
>
> Folder Structure

### Notes

**What changed?**

* Specified a fixed Markdown structure for the response.

**What actually improved?**

* The response became cleaner, more organized, and easier to navigate because each section appeared in a consistent format.

**What still failed?**

* The formatting improved more than the technical quality. Some implementation details were still missing.

---

# Version 5 (Run 6)

## Technique

**Step Decomposition**

### Prompt

```text
Before generating the final answer:

1. Understand the project requirements.
2. Identify the users.
3. Design the database.
4. Define the API endpoints.
5. Organize the project structure.

Generate the final response only after completing these steps.
```

### Output (Representative Excerpt)

> The College Event Management System is a web-based application that simplifies the management of college events. It allows administrators to create and manage events while enabling students to register online, view upcoming events, and track their attendance. The response then presents the technology stack, features, database, API endpoints, and project structure in a logical order.

### Notes

**What changed?**

* Instructed the AI to think through the task in logical steps before responding.

**What actually improved?**

* The response became more organized and logical. The information flowed naturally from the project overview to the technical details.

**What still failed?**

* The AI still produced a design document rather than implementation code. Additional prompts would be needed to generate the complete application.

---

# Cross-Model Comparison

The final prompt was tested using both **ChatGPT** and **Claude**.

| Aspect         | ChatGPT                                         | Claude                                             |
| -------------- | ----------------------------------------------- | -------------------------------------------------- |
| Tone           | Conversational and beginner-friendly            | Professional and concise                           |
| Accuracy       | Covered all requested features and technologies | Followed the prompt closely with fewer assumptions |
| Structure      | Well-organized with clear explanations          | Very consistent and structured                     |
| Failure Points | Occasionally added extra details                | Slightly less descriptive than ChatGPT             |

## Summary

Both models generated useful responses. ChatGPT produced a more conversational explanation, while Claude followed the requested structure more consistently. Claude was stronger for documentation, whereas ChatGPT provided more descriptive explanations.

---

# Final Reusable Prompt Template

```text
You are a [ROLE].

Your task is to design a [PROJECT NAME].

Context:
[Describe the project and why it is needed.]

Target Users:
[List the intended users.]

Requirements:
[List the required features.]

Present the response using the following headings:

# Overview
# Features
# Database
# API Endpoints
# Folder Structure

Constraints:
- [Technology stack]
- [Design requirements]
- [Additional limitations]

Before generating the final response:

1. Understand the project requirements.
2. Identify the users.
3. Design the database.
4. Define the API endpoints.
5. Organize the project structure.

Generate a clear, concise, and practical solution.
```

---

# Key Learnings

* A vague prompt leads to vague or incomplete responses.
* Assigning a role helps the AI respond with the appropriate expertise.
* Providing context improves relevance and keeps the response focused on the real objective.
* Few-shot examples help the AI match the desired style and format.
* Defining the output structure improves readability and consistency.
* Step decomposition encourages the AI to produce more logical and organized responses.
* Combining multiple prompt engineering techniques results in higher-quality, reusable prompts.
