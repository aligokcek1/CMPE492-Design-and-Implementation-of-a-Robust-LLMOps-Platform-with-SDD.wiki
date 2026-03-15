# Spec-Kit Report

---

### **Executive Summary**

This report outlines the technical framework of **Spec-kit**, a technology-independent toolkit designed to implement **Spec-Driven Development (SDD)**. It moves away from "vibe coding" (unstructured AI generation) toward a disciplined, artifact-based engineering process.

---

### **Q&A Technical Breakdown**

#### **1. Are the steps of Spec-kit mandatory? Can we add or remove steps optionally?**

The workflow is designed with a **Core vs. Optional** structure to balance discipline with flexibility.

* **Core (Mandatory) Pipeline:** To maintain the "power inversion" (where specs drive code), the following sequence is mandatory unless scripts are customized:
`Constitution` $\rightarrow$ `Specify` $\rightarrow$ `Plan` $\rightarrow$ `Tasks` $\rightarrow$ `Implement`.
* **Optional Steps:** You can insert specialized commands based on project complexity:
* `/speckit.clarify`: Used upfront to resolve requirement ambiguities.
* `/speckit.analyze`: A post-task consistency check.
* `/speckit.checklist`: Generates quality validation markers.


* **Customization:** You can add custom "gates." For example, modifying the `tasks.md` template by adding an appropriate constitution to include a mandatory **Test step** (per Article III of the Constitution) ensures TDD is enforced before any implementation code is written.

Article III: Test-First Imperative
The most transformative article—no code before tests:

``` 
This is NON-NEGOTIABLE: All implementation MUST follow strict Test-Driven Development.
No implementation code shall be written before:
1. Unit tests are written
2. Tests are validated and approved by the user
3. Tests are confirmed to FAIL (Red phase)
```

#### **2. Does it work on an agentic basis? Does it create sub-agents?**

Yes, Spec-kit is inherently agentic. It orchestrates AI models through structured artifacts rather than simple chat prompts.

* **Main Agent:** This is your primary coding assistant (e.g., Claude Code, Gemini CLI, or Cursor).
* **Sub-agents:** The methodology anticipates and triggers specialized agents. For instance, the `/speckit.plan` command can trigger research agents for library audits.

#### **3. What does "Spec-kit minus Cursor" mean? What does it actually do without an IDE?**

Spec-kit is **not** an IDE plugin; it is a technology-independent methodology. "Minus Cursor" means it functions perfectly as a CLI-based system.

* **Core Function:** It provides the "linguistic structure" and "guardrails" for AI.
* **Components:** It includes the `specify` CLI tool, directory structures, and shell/PowerShell scripts (`.sh`/`.ps1`) that enforce the SDD process.
* **Compatibility:** It natively supports Claude Code, Gemini CLI, GitHub Copilot, Windsurf, and Kiro CLI.

#### **4. What configurations does it have and allow us to change?**

Configuration is handled through two primary layers:

* **The Project Constitution (`memory/constitution.md`):** This defines the "Architectural DNA." You can configure "Phase Gates" (e.g., Article VII: Simplicity Gate) to prevent over-engineering or enforce specific logic like the "Library-First Principle."
* **Templates (`.specify/templates/`):** You can customize the AI’s output format. This includes modifying [NEEDS CLARIFICATION] markers or changing command formats between **Markdown** (for Claude/Cursor) and **TOML** (for Gemini/Qwen).

#### **5. What is the relationship between the input and output?**

The relationship is **hierarchical and decoupled**.

* **Input:** Natural language requirements and the Project Constitution.
* **Intermediate Output:** Structured Markdown artifacts (`spec.md`, `plan.md`).
* **Final Output:** Implementation code validated against the `tasks.md`.
The system ensures that the "What" (Spec) and "How" (Plan) are separated, so the output (Code) is a direct result of the architectural decisions made in the planning phase.

#### **6. Does it have an agent context file (like AGENTS.md)?**

Yes. Spec-kit automatically manages "Long-term Memory" files to keep agents aligned.

* **Files:** `CLAUDE.md`, `GEMINI.md`, `AGENTS.md`, and `.cursor/rules/specify-rules.mdc`.
* **Content:** These files contain "Active Technologies," "Project Structure," and the "Last 3 Features." This ensures the agent doesn't lose context as the project scales.

#### **7. What happens when we change the model in the middle of the flow?**

Spec-kit is highly resilient to model switching because the **state is stored in the repository**, not the model's memory.

* **Artifact Persistence:** Since specs and plans are Markdown files, a new model (e.g., switching from Claude to Gemini) can simply read the existing `plan.md` to pick up where the last one left off.
* **Synchronization:** Running `update-agent-context.sh` refreshes the new agent's specific instructions with the latest project state.

---

### **Additional Notes**

#### **Token Optimization Strategies**

To reduce costs and latency, Spec-kit employs several optimization techniques:

* **Summarized Context:** Agent files only store high-density data (Current Tech + Recent Changes), preventing the AI from re-reading the entire project history.
* **Phased Refinement:** By resolving ambiguities via `/speckit.clarify` early, you avoid expensive, token-heavy debugging cycles caused by faulty assumptions.
* **Atomic Task Execution:** The `/speckit.implement` phase only feeds the agent the context for a **single user story** rather than the whole feature, keeping the context window lean.

#### **Constitutional Constraints**

The Nine Articles of Development act as a natural governor for code volume:

* **Article VII (Simplicity):** Limits initial implementation to 3 projects, forbidding "future-proofing."
* **Article VIII (Anti-Abstraction):** Forces the use of framework features directly, resulting in a smaller, more token-efficient codebase.

---