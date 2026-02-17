# OpenClaw Swarm Architecture: Implementing the TAP Agentic Team

**Vision**: Using OpenClaw as the *Orchestration Layer* for a Multi-Agent Personalized Learning System.

## 1. The Core Concept: Skills as Agents
In OpenClaw, an "Agent" is effectively a specialized **Skill**. A Skill is a Python module that encapsulates logic, data access, and model inference.

Instead of deploying separate microservices for each agent, we deploy them as **OpenClaw Skills**. The main OpenClaw instance acts as the **Conductor**, routing events to the appropriate Skill.

## 2. The Agent Swarm (Mapped to Skills)

### 🕵️ The Analyst (Skill: `skills/analyst`)
- **Role**: Diagnostic Engine.
- **Input**: `submission_id`.
- **Logic**:
  1. Fetch `Submission` from Frappe (SQL).
  2. Call fine-tuned SLM (Llama 3) to classify error type.
  3. Return `diagnosis_tag` (e.g., `ERR_FRACTION_ADDITION`).
- **Tool**: `analyst_diagnose(submission_id)`

### 🗺️ The Navigator (Skill: `skills/navigator`)
- **Role**: Path Strategist.
- **Input**: `student_id`, `diagnosis_tag`.
- **Logic**:
  1. Fetch `StudentStageProgress`.
  2. Query `Learning Objective` graph for prerequisites.
  3. Update `StudentStageProgress` with next 3 recommended items.
- **Tool**: `navigator_update_path(student_id, diagnosis)`

### 📚 The Librarian (Skill: `skills/librarian`)
- **Role**: Content Retriever.
- **Input**: `learning_objective_id`, `student_profile`.
- **Logic**:
  1. Vector Search (Pinecone/FAISS) for best video/quiz.
  2. Filter by Language/Grade.
  3. Return `content_id`.
- **Tool**: `librarian_find_content(objective, language)`

### 👩‍🏫 The Mentor (Skill: `skills/mentor`)
- **Role**: Conversational Tutor.
- **Input**: `student_query`, `context`.
- **Logic**:
  1. Retrieve relevant concepts (Librarian).
  2. Generate Socratic explanation (SLM).
  3. Send response via SwiftChat.
- **Tool**: `mentor_reply(user_id, message)`

## 3. The Orchestration Flow (The "Main Loop")

OpenClaw runs a **Cron Job** or listens to a **Webhook** (SwiftChat/RabbitMQ).

**Scenario: Student Fails a Quiz**
1.  **Trigger**: `tap_lms` pushes "Quiz Failed" event to OpenClaw.
2.  **OpenClaw**: 
    *   Calls `analyst_diagnose(submission_id)`.
    *   *Result*: "Conceptual Error: Denominators".
3.  **OpenClaw**:
    *   Calls `navigator_update_path(student_id, "ERR_DENOMINATOR")`.
    *   *Result*: Path updated with Remedial Video.
4.  **OpenClaw**:
    *   Calls `librarian_find_content("remedial_denominator", "Hindi")`.
    *   *Result*: Video URL `v123.mp4`.
5.  **OpenClaw**:
    *   Calls `mentor_reply(student_id, "Hey Raju, I noticed you struggled with denominators. Watch this video first!")`.

## 4. Implementation Steps

1.  **Define Skills**: Create folders in `skills/` for each agent.
2.  **Write Logic**: Implement the Python code for each (Analyst, Navigator, Librarian).
3.  **Connect Models**: 
    *   **Analyst**: Load Llama 3 (via Ollama/API).
    *   **Librarian**: Connect to Pinecone/Weaviate.
    *   **Mentor**: Connect to SwiftChat API.
4.  **Test**: Run the flow manually with a dummy student ID.

## 5. Why This is Powerful
- **Modularity**: You can upgrade "The Analyst" (better model) without breaking "The Mentor".
- **Observability**: OpenClaw logs every tool call ("Analyst said X", "Navigator said Y").
- **Speed**: Skills run locally/fast. No heavy HTTP overhead between microservices.
