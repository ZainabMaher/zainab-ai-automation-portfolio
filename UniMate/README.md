<p align="center">
  <img src="images/logo-light.png" alt="UniMate" width="440">
</p>

<h1 align="center">UniMate</h1>

<p align="center">
  <b>A smart platform for organising university life and tracking tasks with AI</b>
</p>

<p align="center">
  By <b>Zainab Alsersawi</b> · 4 November 2026
</p>

---

## Overview

| | |
|---|---|
| **Project** | UniMate |
| **Idea** | A university app that brings courses, tasks, announcements and deadlines into one place, with an AI assistant that answers from the student's own data |
| **Data source** | Google Classroom |
| **Stack** | React · TanStack Start · TypeScript · Tailwind CSS · Supabase · Google Classroom API · n8n · Google Gemini |
| **Language** | Fully Arabic interface with right-to-left (RTL) support |

UniMate helps students organise their tasks and follow their courses, announcements and deadlines from one place, with an AI assistant that answers their questions based on their university data.

## The Problem

Students struggle to keep up with their university life because:

- Information is scattered across courses and platforms.
- Assignments and submission deadlines are hard to track.
- Tasks get forgotten or submitted late.
- Finding what is required means checking several pages.
- There is no quick way to ask about tasks, announcements and deadlines.

> The information often exists, but reaching it and following it takes time and effort.

## The Solution

UniMate brings the student's essential information into one interface:

| | Feature |
|:-:|---|
| 🔗 | Connects to Google Classroom |
| 📚 | Shows courses, tasks and announcements |
| ✅ | Organises tasks with their status and deadlines |
| 📅 | Provides a calendar for university commitments |
| 🤖 | Offers an AI assistant that answers from the student's data |

<p align="center">
  <img src="images/design-home.jpg" alt="Main dashboard design" width="760"><br>
  <sub>Main dashboard design</sub>
</p>

## Audience and Goals

**Audience:** university and college students who use Google Classroom and need a clearer way to follow their tasks and deadlines.

**Goals:**

1. Bring university information into one place.
2. Reduce the time spent following tasks and announcements.
3. Help students see their priorities and commitments.
4. Make information easy to reach through the AI assistant.
5. Provide an Arabic, RTL user experience.

## Design and User Experience

| Page | Description |
|---|---|
| **Home** | Main dashboard |
| **My Courses** | University courses |
| **Course Details** | Details for each course |
| **Tasks** | Task management and status |
| **Calendar** | Deadlines and commitments |
| **Assistant** | The AI assistant |
| **Settings** | Account, connection and sync settings |

The visual direction is a simple, organised Arabic RTL interface using the **Cairo** font, a consistent colour identity, and dark-mode support.

<p align="center">
  <img src="images/palette.jpg" alt="UniMate colour palette" width="760"><br>
  <sub>UniMate colour palette</sub>
</p>

| Colour | Base code |
|---|---|
| Indigo | `#4F46E5` |
| Mint | `#A7F3D0` |
| Off-White | `#F8FAFC` |
| Navy | `#0F172A` |
| Slate | `#64748B` |

### Interface designs

<table>
  <tr>
    <td align="center"><img src="images/design-home.jpg" alt="Home" width="420"><br><sub>Home</sub></td>
    <td align="center"><img src="images/design-courses.jpg" alt="My Courses" width="420"><br><sub>My Courses</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="images/design-course-details.jpg" alt="Course Details" width="420"><br><sub>Course Details</sub></td>
    <td align="center"><img src="images/design-assistant.jpg" alt="AI Assistant" width="420"><br><sub>AI Assistant</sub></td>
  </tr>
</table>

### App screenshots

<p align="center">
  <img src="images/app-tasks.jpg" alt="Tasks page" width="860"><br>
  <sub>Tasks and deadlines imported from Google Classroom, with their status</sub>
</p>

<p align="center">
  <img src="attachments/tasks.png" alt="Tasks attachment" width="860"><br>
  <sub>Tasks view</sub>
</p>

<p align="center">
  <img src="images/app-calendar.jpg" alt="Academic calendar" width="860"><br>
  <sub>Academic calendar</sub>
</p>

<p align="center">
  <img src="attachments/calendar.png" alt="Calendar attachment" width="860"><br>
  <sub>Calendar view</sub>
</p>

<p align="center">
  <img src="images/app-settings.jpg" alt="Settings and connection" width="860"><br>
  <sub>Settings, connection and sync</sub>
</p>

<p align="center">
  <img src="attachments/settings.png" alt="Settings attachment" width="860"><br>
  <sub>Settings view</sub>
</p>

## Technical Architecture

- **Frontend:** React with TanStack Start and TypeScript, styled with Tailwind CSS.
- **Database and auth:** Supabase.
- **Course data:** Google Classroom API.
- **AI workflow:** n8n orchestrates the assistant; Google Gemini generates answers.

Data flows from Google Classroom into Supabase, the app reads it for the interface, and the assistant workflow reads the same stored data to answer questions.

## Google Classroom Integration

UniMate connects to the student's Google Classroom account and syncs courses, tasks and announcements, so the student no longer checks each course page separately.

<p align="center">
  <img src="images/classroom-connected.png" alt="Google Classroom connected" width="760"><br>
  <sub>Google Classroom connected</sub>
</p>

<p align="center">
  <img src="attachments/google-classroom-link.png" alt="Linking Google Classroom" width="760"><br>
  <sub>Linking the Google Classroom account</sub>
</p>

<p align="center">
  <img src="images/sync-status.png" alt="Connection and sync status" width="420"><br>
  <sub>Connection and sync status</sub>
</p>

<p align="center">
  <img src="attachments/last-sync.png" alt="Last sync time" width="420"><br>
  <sub>Last sync time</sub>
</p>

## Database and Data Management

Supabase stores users, courses, tasks and assistant conversations, keeping each student's data organised and queryable by both the app and the AI workflow.

<p align="center">
  <img src="images/supabase-tables.png" alt="Supabase Table Editor" width="760"><br>
  <sub>Supabase Table Editor</sub>
</p>

<p align="center">
  <img src="attachments/supabase-tables-attachment.png" alt="Supabase tables" width="760"><br>
  <sub>Database tables</sub>
</p>

### Privacy

Row Level Security policies ensure no user can reach another user's data, and Google tokens stay on the server.

<p align="center">
  <img src="images/supabase-rls.png" alt="Row Level Security policies" width="860"><br>
  <sub>Row Level Security policies</sub>
</p>

<p align="center">
  <img src="attachments/supabase-rls-attachment.png" alt="RLS attachment" width="860"><br>
  <sub>RLS policies</sub>
</p>

## The AI Assistant

The student asks in ordinary language, for example "What tasks do I have tomorrow?", and the assistant answers from their actual stored data instead of guessing.

<p align="center">
  <img src="images/assistant-chat.png" alt="Conversation with the AI assistant" width="760"><br>
  <sub>Conversation with the AI assistant</sub>
</p>

<p align="center">
  <img src="attachments/assistant-task-question.png" alt="Asking the assistant about a task" width="760"><br>
  <sub>Asking the assistant about a task</sub>
</p>

<p align="center">
  <img src="attachments/assistant-workflow-reply.png" alt="Assistant workflow reply" width="760"><br>
  <sub>The workflow reply inside the UniMate assistant</sub>
</p>

## How the Assistant Works (n8n + Gemini)

The request is received, validated, and enriched with the student's context; Gemini generates the answer; the reply is formatted and returned. Every error has its own response path.

<p align="center">
  <img src="images/n8n-workflow.png" alt="n8n workflow" width="900"><br>
  <sub>The n8n workflow</sub>
</p>

<p align="center">
  <img src="attachments/n8n-workflow-attachment.png" alt="n8n workflow attachment" width="900"><br>
  <sub>Workflow overview</sub>
</p>

## Prompt Engineering

The instructions require the assistant to answer in Arabic and only from the available data, so it never invents tasks or deadlines.

<p align="center">
  <img src="images/n8n-generate-answer.png" alt="Generate Answer node" width="900"><br>
  <sub>The Generate Answer node</sub>
</p>

<p align="center">
  <img src="attachments/generate-answer-prompt.png" alt="Generate Answer prompt" width="900"><br>
  <sub>The prompt inside Generate Answer</sub>
</p>

## AI Output

When there were no tasks, the assistant clearly answered that no tasks were listed instead of inventing an answer.

<p align="center">
  <img src="images/n8n-output-no-tasks.png" alt="Generate Answer output" width="560"><br>
  <sub>Generate Answer output</sub>
</p>

## Testing and Verification

The interfaces and sync were tested, and a test request was sent from Hoppscotch. It returned a successful response containing `ok`, `reply`, `request_id` and `conversation_id`.

<table>
  <tr>
    <td align="center"><img src="images/hoppscotch-request.png" alt="Hoppscotch request" width="520"><br><sub>Test request sent through Hoppscotch</sub></td>
    <td align="center"><img src="images/n8n-workflow-output.png" alt="n8n workflow output" width="320"><br><sub>n8n workflow output</sub></td>
  </tr>
</table>

<p align="center">
  <img src="attachments/hoppscotch.png" alt="Hoppscotch attachment" width="760"><br>
  <sub>Hoppscotch test</sub>
</p>

<p align="center">
  <img src="attachments/task-1.png" alt="Task 1" width="760"><br>
  <sub>Task 1</sub>
</p>

## Responsible AI and Privacy

Passwords and session tokens are never sent to the AI, identity is verified on the server, and Row Level Security keeps every student's data private.

## Challenges and Solutions

The hardest challenge was connecting four services together. The solution was to split the work into parts and test each part before moving to the next.

## Conclusion and Future Work

UniMate delivers a complete Arabic platform that unifies courses, tasks, deadlines and an AI assistant. Planned future work includes a conversation history, notifications, and achievement analytics.

## Attachments

All project attachments are shown in their relevant sections above and stored in the [attachments folder](attachments).
