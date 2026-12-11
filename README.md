# Edu Tale: Learning Through Stories 📖

Edu Tale is the design for an educational app that turns school lessons into **interactive stories**. Students follow a narrative made of short scenes, answer a quiz after each scene, and choose how deep the story goes.

Team project for the **Software Fundamentals** course at Umm Al-Qura University (Fall 2026). This repository covers the **software design stage**: requirements, UML diagrams and architecture.

## The problem

Many students find it hard to understand and remember material taught through passive reading and memorization, which leads to low engagement and poor retention. Edu Tale makes studying more engaging by combining lessons with storytelling, aimed first at high school students.

## Scope

**In scope (first version)**
- Lessons turned into story chapters that form one continuous narrative
- Key concepts explained through short, interactive scenes
- A short quiz after each chapter
- Progress tracking
- One school subject, to keep the content deep and high quality

**Out of scope:** the full curriculum, live classes, and social features such as chats or forums.

## Requirements

**Functional requirements (main ones)**
1. Log in with email or mobile number using a password or a one-time code (OTP), with password recovery
2. Log out securely
3. Browse school subjects and open a subject
4. Browse the lessons in a subject and open any chapter directly
5. Choose the story depth: **Simple, Medium or Deep**
6. Move through the story scenes with **Next** and **Back**
7. Answer questions after each scene and get instant feedback
8. Save progress automatically and continue from the last chapter

**Non-functional requirements (examples)**

| Type | Requirement |
|---|---|
| Usability | Reach any story from the home screen in **3 clicks or fewer**; text contrast of at least **4.5:1** (WCAG 2.1) |
| Performance | Pages load in **under 3 seconds**; a concept becomes a story in **under 5 seconds** |
| Reliability | **99% uptime** during school hours; progress is auto-saved every time |
| Security | User data encrypted with **AES-256** |
| Scalability | **500 students at once** with no slowdown; modular design so new subjects can be added |

## Design

### Class diagram

![Class diagram](docs/class-diagram.png)

Main classes: `User`, `Progress`, `Subject`, `Lesson`, `Chapter`, `StoryScene`, `Question` and `AIEngine`, which generates the story scenes and questions and adjusts the difficulty.

### Sequence diagrams

| Browsing subjects and chapters | Answering questions |
|---|---|
| ![](docs/sequence-subjects.png) | ![](docs/sequence-assessment.png) |

### Architecture: Model-View-Controller (MVC)

<img src="docs/mvc-architecture.png" width="380" alt="MVC architecture">

We chose MVC because it:
- **separates concerns:** the AI story generation is kept apart from the user interface
- **keeps data consistent:** the Model always holds the latest progress and quiz scores
- **makes the AI part easy to change:** the story logic can be updated without touching the View
- **lets parts be built independently**, like the progress dashboard and the story engine

## What I learned

Writing clear, testable functional and non-functional requirements; modelling a system with use case, class and sequence diagrams; and choosing an architecture and explaining why it fits.

## Tools

UML diagrams · Canva (presentation)

> This project is at the design stage. There is no code yet.
