CFG Simplifier — Grammar Transformation Tool

An interactive web-based tool for simplifying Context-Free Grammars (CFGs) step-by-step. It helps students understand formal language transformations visually and intuitively.

Features
Step-by-step CFG simplification:
Remove non-generating symbols
Remove non-reachable symbols
Eliminate null (ε) productions
Eliminate unit productions
Interactive UI with expandable transformation steps
Visual comparison of grammar before and after each step
Built-in examples for quick testing
Fully client-side (runs in browser)
Purpose

This tool is designed for:

Students studying Formal Languages & Automata Theory
Understanding CFG simplification in an exam-oriented and visual way
Practicing transformations like ε-removal and unit elimination
Tech Stack
HTML5
CSS3 (custom UI with modern styling)
Vanilla JavaScript (no frameworks)
Input Format
Start symbol (e.g., S)
Productions (one per line)

Example:

S -> aA | B
A -> b | ε
B -> A | C
C -> c
How It Works
Parse the input grammar
Apply transformations in order:
Remove non-generating symbols
Remove non-reachable symbols
Eliminate ε-productions
Eliminate unit productions
Display each step with explanations and comparisons
Output
Step-wise transformation cards
Highlighted changes (added/removed productions)
Final simplified grammar
Key Advantage

Unlike static solutions, this tool shows how each step modifies the grammar, making it ideal for learning + revision.
