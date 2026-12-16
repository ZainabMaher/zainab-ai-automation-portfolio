<div align="center">

# 🗂️ PlanCraft AI

### Build, Connect, Automate

*Turn your ideas into actionable plans — a Lovable front end, an n8n AI workflow, and Supabase storage, connected end to end.*

**Built with Lovable + n8n + Google Gemini + Supabase** · **Unit 6 — Automation & Integration Thinking**

</div>

---

## 🎯 Problem

People often have a project idea but no structured plan. A general AI chat answer is easy to lose, hard to review, and not stored anywhere the user can return to.

PlanCraft AI solves this by turning an idea into a saved, structured plan: the user describes the project, the system generates the plan through an automation workflow, stores it in a database, and shows it back in the interface.

## 💡 Solution

1. **Describe your idea** — project title, description, main goal and additional context.
2. **Generate a plan** — the request is saved first, then sent to the n8n workflow.
3. **Review the result** — the generated plan appears in **My Plans** with a Completed status.

<p align="center">
  <img src="Screenshots/app-home.jpg" alt="PlanCraft AI home" width="900"><br>
  <sub>PlanCraft AI: create a plan form and My Plans list</sub>
</p>

## ⚙️ How It Works

```text
Lovable app (form)
  → saves request to Supabase (project_requests)
  → sends it to n8n through a Webhook
  → Edit Fields prepares the data
  → Supabase node reads the saved request
  → AI Agent (Google Gemini + Structured Output Parser) generates the plan
  → Create a row in project_plans
  → Update the request row (status)
  → Respond to Webhook
  → app shows the plan in My Plans
```

<p align="center">
  <img src="Screenshots/n8n-workflow.jpg" alt="n8n workflow" width="900"><br>
  <sub>The published n8n workflow: Webhook, Edit Fields, Supabase, AI Agent with Gemini, create and update rows</sub>
</p>

## 🗄️ Data Model

**`project_requests`** — what the user asked for: `id`, `title`, `description`, `goal`, `additional_context`, and status.

<p align="center">
  <img src="Screenshots/supabase-project-requests.jpg" alt="project_requests table" width="900"><br>
  <sub>Supabase Table Editor: project_requests</sub>
</p>

**`project_plans`** — what the AI generated: `summary`, `project_goal`, `phases` (jsonb), `recommended_actions` (jsonb) and `risks` (jsonb), linked to the request.

<p align="center">
  <img src="Screenshots/supabase-project-plans.jpg" alt="project_plans table" width="900"><br>
  <sub>Supabase Table Editor: project_plans with structured phases, actions and risks</sub>
</p>

## 🧩 Integration Decisions

- **Save first, generate second:** the request is stored before AI generation, so nothing is lost if generation fails.
- **Structured output:** the AI Agent uses a Structured Output Parser, so the plan arrives as clean fields (summary, phases, actions, risks) instead of free text that is hard to display.
- **Status tracking:** the workflow updates the request row after creating the plan, and the interface shows Completed plans.
- **Separation of concerns:** Lovable owns the interface, Supabase owns the data, n8n owns the automation, Gemini owns the generation.

## 🧪 Testing

Real plans were generated and saved end to end, visible in My Plans and in both Supabase tables, including:

- **Ai Automation** — build 8 units in this course, goal: build a full portfolio.
- **Generation verification: community seed swap** — 25 gardeners, venue, invitations, seed labeling, event day and follow-up.
- **Generation diagnosis: neighborhood book exchange** — 30 residents, collection, venue, invitations, event day.
- **perfumes** — a perfumes page to increase customers.
- **Launch a Handmade Accessories Store** — an online store plan with brand identity and product line phases.

Each generated plan contains a summary, a project goal, five phases, recommended actions and risks.

## ⚠️ Known Limitations

- No public live demo link is available for this project yet; the screenshots above show the working app, workflow and database.
- Plan quality depends on how clearly the user describes the idea, goal and context.

## 📚 What I Learned

Connecting systems is the real skill: a form alone is not a product, and a workflow alone has no users. The value appears when the interface, database, webhook, AI agent and structured output work as one system with clear responsibilities and saved state at every step.

## 🔮 Future Improvements

- Publish a public live demo.
- Add plan editing and regeneration.
- Add user accounts so each person sees only their own plans.
