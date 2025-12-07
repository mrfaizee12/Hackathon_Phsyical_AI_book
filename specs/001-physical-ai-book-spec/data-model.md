# Data Model: Physical AI Book

This document defines the data model for the Physical AI Book content. The book's content is structured hierarchically, not in a traditional database schema. The core entities are the Book, Chapter, and Lesson.

## Entity Relationship Diagram

```mermaid
graph TD
    Book --> Chapter
    Chapter --> Lesson
```

## Entities

### Book

The root entity that represents the entire Physical AI book.

**Fields**:
- `title` (string): The title of the book.
- `description` (string): A brief description of the book.

### Chapter

A chapter within the book. Each chapter is a collection of lessons.

**Fields**:
- `title` (string): The title of the chapter (e.g., "Chapter 1: Getting Started with Physical AI").
- `description` (string): A brief overview of the chapter's content.
- `lessons` (array of Lesson): The lessons within this chapter.

**Relationships**:
- Belongs to one Book.
- Has many Lessons.

### Lesson

A lesson within a chapter. This is the main content unit.

**Fields**:
- `title` (string): The title of the lesson (e.g., "Lesson 1: What is Physical AI?").
- `objective` (string): The learning objective for the lesson.
- `content` (markdown): The main body of the lesson, including explanations and code examples.
- `exercises` (markdown): A set of exercises or challenges to reinforce learning.

**Relationships**:
- Belongs to one Chapter.

## Validation Rules

- **FR-001**: The book MUST have at least 1 chapter.
- **FR-001**: Each chapter MUST have exactly 3 lessons.
- **CG-001**: Each lesson MUST have an objective.
- **CG-002**: Each lesson MUST have conceptual explanations and practical examples.
- **CG-004**: Lessons MUST include exercises.
- **CG-005**: Each chapter MUST have an introduction and a summary.

## Docusaurus Mapping

- **Book**: Maps to the Docusaurus site itself.
- **Chapter**: Maps to a Docusaurus sidebar category.
- **Lesson**: Maps to a Docusaurus markdown document (`.md`) within a chapter category.