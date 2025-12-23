# Mental Model Prerequisites

Before starting this course, ensure you have these foundational mental models.

---

## The Four Primitives (Intuition Level)

You don't need deep expertise. You need intuition.

### Compute

**Intuition check**: Can you answer these?
- What's the difference between "fast" and "parallel"?
- Why did Moore's Law matter? Why did it slow down?
- What does a GPU do differently than a CPU?

**If not**: Read the first 3 chapters of *Computer Systems: A Programmer's Perspective* (Bryant & O'Hallaron).

### Memory

**Intuition check**: Can you answer these?
- Why is RAM faster than disk?
- What happens when you run out of RAM?
- Why do databases care about "indexes"?

**If not**: Read *Operating Systems: Three Easy Pieces*, Part II (Virtualization).

### Networking

**Intuition check**: Can you answer these?
- How does data get from your computer to a server?
- What's the difference between TCP and UDP?
- What is an API?

**If not**: Read chapters 1-3 of *Computer Networking: A Top-Down Approach* (Kurose & Ross).

### Operating System

**Intuition check**: Can you answer these?
- What does an OS actually do?
- What's a process? What's a thread?
- How does the OS decide who runs next?

**If not**: Read *Operating Systems: Three Easy Pieces*, Part I (Introduction).

---

## Systems Thinking (Conceptual Level)

You need to think in systems, not just components.

### Feedback Loops

**Intuition check**:
- What's a positive feedback loop? A negative one?
- Why do systems overshoot or oscillate?
- What's a "leverage point"?

**If not**: Read *Thinking in Systems* (Donella Meadows), chapters 1-3.

### Layered Abstraction

**Intuition check**:
- Why do we have "layers" in systems?
- What does "abstraction" mean in practice?
- Why is the internet built in layers (application, transport, network, link)?

**If not**: Read the first 2 chapters of *Computer Networking: A Top-Down Approach*.

### Distributed Systems Intuition

**Intuition check**:
- What happens when two computers disagree about state?
- Why is "consistency" hard?
- What's a "network partition"?

**If not**: Read chapters 1-2 of *Designing Data-Intensive Applications* (Kleppmann).

---

## AI/ML Familiarity (Basic Level)

You need to know what an LLM is, not how to train one.

### Large Language Models

**Intuition check**:
- What does "next token prediction" mean?
- What is a "context window"?
- Why do LLMs hallucinate?

**If not**: Read *What Is ChatGPT Doing … and Why Does It Work?* (Stephen Wolfram, free online).

### Inference vs Training

**Intuition check**:
- What's the difference between training and inference?
- Why is inference cheaper than training?
- What's an "API call" to a model?

**If not**: Watch Andrej Karpathy's "Intro to LLMs" YouTube video (1 hour).

---

## The Teaching Philosophy

This course uses specific pedagogical techniques. Understanding them helps you learn faster.

### The Feynman Technique

**How it works**:
1. Pick a concept
2. Teach it to a child (or pretend to)
3. Identify gaps in your explanation
4. Go back to the source material
5. Simplify and teach again

**In this course**: Every module asks "Can we explain this simply?"

### Recursive Decomposition

**How it works**:
1. Start with a complex question
2. Break it into atomic sub-questions
3. Answer each sub-question with simple words
4. Bubble answers back up to the original question
5. Add feedback and refinements at each level

**In this course**: The metacognitive exercises use this structure.

### Socratic Method

**How it works**:
1. Start with a question, not an answer
2. Each answer generates new questions
3. Pursue the chain until bedrock is reached
4. Build understanding from the ground up

**In this course**: The dialogues model this approach.

---

## Self-Assessment

Rate yourself on each prerequisite (1-5):

| Area | Rating | Notes |
|------|--------|-------|
| Compute intuition | | |
| Memory intuition | | |
| Networking intuition | | |
| OS intuition | | |
| Feedback loops | | |
| Layered abstraction | | |
| Distributed systems | | |
| LLM basics | | |

**If any rating is below 3**: Address that gap before starting.

**If all ratings are 3+**: You're ready to begin.

---

## Time Investment

**If starting from scratch** (multiple gaps):
- 10-20 hours of prerequisite reading
- Then 6 hours for this course

**If already familiar** (all ratings 3+):
- 6 hours for this course

**Recommended pace**:
- 1 module per day
- Complete exercises before moving on
- Allow time for reflection

---

## Tools Needed

### For Reading
- Any device that displays markdown or PDF

### For Exercises
- Text editor
- Optional: drawing tool for diagrams (pen and paper works)

### For Assessment
- Just yourself—assessments are self-reflective

---

## Ready to Start?

Proceed to: **[Module 1: The Four Primitives](./modules/01-primitives.md)**
