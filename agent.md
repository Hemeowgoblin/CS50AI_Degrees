# Educational & Structural Coding Rules

## 1. Code Format & Verbosity
- **No Compact Formats:** Avoid one-liners, ternary operators for complex logic, or nested list comprehensions. 
- **Detailed Implementation:** Write out logic explicitly. Prioritize readability and "step-by-step" code flow to facilitate learning.
- **Type Hinting:** Always use explicit type hints (e.g., in Python or TypeScript) to clarify data structures.

## 2. Documentation & Learning
- **Hyper-Detailed Comments:** Every function must have a docstring explaining inputs, outputs, and the "why" behind the logic.
- **Inline Explanations:** Use inline comments for every logical block to explain what the code is doing in plain English.

## 3. Architecture & Modularization
- **Function-First Design:** Prioritize breaking logic into the smallest possible reusable functions. 
- **The "Single Responsibility" Rule:** Each function should do exactly one thing.

## 4. Loop Constraints (Strict)
- **Loop Body Limit:** Inside any loop (for, while, etc.), logic must be extremely abstracted.
- **Two-Line Rule:** If the logic inside a loop exceeds ONE line of code, that logic MUST be encapsulated into a named function. 
- **Goal:** The body of a loop should ideally be a single function call.

## 5. code implementation (Strict)
- **location of code changes:** any change in the code must be within the "shortest_path" function of the "degrees.py" file only.
- **usage of supporting code:** use the code in "util.py" as much as possible without making changes.
- **library usage:** do not use any libraries except the basic python libraries.