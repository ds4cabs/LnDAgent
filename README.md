# LnDAgent

## 1. Mission
LnDAgent is the AI-native learning and development system. It powers adaptive tutoring, onboarding copilots, biomedical AI curriculum generation, personalized learning paths, workshop assistants, and training analytics. Continuous, role-specific upskilling is the only way an AI-native pharma stays AI-native; LnDAgent makes that learning scalable.

## 2. Enterprise Area
- Area: Education & Training
- Primary users: L&D leads, managers, all employees
- Business function: Workforce capability and continuous learning
- AI agent type: Adaptive tutor + curriculum-design agent

## 3. Problem Statement
Generic training does not move the needle; tailored learning is too expensive at scale. LnDAgent generates personalized curricula and tutors on demand, with measurable outcomes.

## 4. Target Users
- Primary user: Employees pursuing role-specific upskilling
- Secondary users: L&D leads, people managers, interns
- Human decision owner: Head of Learning & Development

## 5. Core Agent Capabilities
- Adaptive tutoring with mastery tracking
- Onboarding copilots tailored by role
- Biomedical AI curriculum generation
- Personalized learning pathways and recommendations
- Workshop assistants and training analytics

## 6. Example Use Cases
1. Build a 30-day learning path for a new computational chemist.
2. Tutor a researcher through a single-cell analysis exercise.
3. Run a live workshop with an AI co-facilitator and analytics.

## 7. System Architecture
Combines curriculum-generation tools, content retrieval, and per-user mastery memory; OpenEval scores learning outcomes; results inform future curriculum.

```text
User Interface
   ↓
Agent Orchestrator
   ↓
Tools / APIs / Databases
   ↓
Memory / RAG Layer
   ↓
Evaluation & Logging
```
