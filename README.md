# 🧠 AI-Curated Learning Library

A structured repository of concepts, technical notes, and reference guides synthesized from interactive AI sessions. 

## 🎯 Purpose
Conversations with AI often produce high-value explanations, code snippets, and mental models that get buried in chat histories. This repository serves as a permanent, version-controlled library where raw chat insights are formalized into clean, searchable Markdown documents.

## 📂 Repository Structure
```text
├── godot/               # Godot primer: core concepts, scene trees, nodes, and GDScript basics
├── programming/        # Languages, frameworks, and design patterns
├── system-design/      # Architecture, databases, and scalability
├── tools-and-workflows/# CLI tools, Git, Docker, and productivity setups
├── concepts/           # Mental models, math, and foundational theory
└── _templates/         # Standardized Markdown templates for new notes
```

## 🔄 Workflow
1. **Explore:** Discuss, debug, or brainstorm a topic in an AI chat session.
2. **Formalize:** Prompt the AI to summarize and structure the key takeaways into clean Markdown.
3. **Review & Refine:** Verify accuracy, remove conversational fluff, and ensure code examples work.
4. **Commit:** Save the file in the appropriate category folder with clear, descriptive naming.

## 📝 Note Conventions
* **File Naming:** Use `kebab-case.md` (e.g., `docker-networking-basics.md`).
* **Format:** Each note should ideally include a brief summary, core concepts, practical examples, and common pitfalls.
* **Tags/Metadata:** *(Optional)* Add a YAML frontmatter block at the top of each file for easier indexing:
  ```yaml
  ---
  topic: System Design
  tags: [caching, redis, performance]
  date: YYYY-MM-DD
  ---
  ```

## 🤖 Example Prompts Used for Formalization
> *"Summarize the key concepts from our conversation into a well-structured Markdown guide suitable for a personal knowledge base. Include a brief overview, clear headings, bullet points, practical examples, and a 'Key Takeaways' section. Omit conversational filler."*
