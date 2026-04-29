# Daily Reflection Tree

## Overview
This project implements a **deterministic reflection system** that helps users analyze their daily experiences across three psychological axes:

- **Locus** (Victim vs Victor)
- **Orientation** (Contribution vs Entitlement)
- **Radius** (Self vs Others)

## Key Idea
The goal is to model human reflection using a **fully deterministic decision tree**:
- No randomness
- No LLM usage at runtime
- Fixed inputs and predictable outputs
- Clear and traceable reasoning flow

## Structure
- JSON-based decision tree
- Predefined questions and options
- Rule-based branching logic

## Files
- `reflection-tree.json` → core decision tree
- `write-up.md` → design reasoning and approach
- `tree-diagram.png` → visual representation

## How it Works
1. User starts at the root node  
2. Answers structured questions  
3. Each response leads to a fixed branch  
4. System generates reflection based on path  
5. Final summary provides insight  

## Constraints Followed
- No LLM or AI at runtime  
- Only fixed options (no free text)  
- Fully deterministic flow  

## Author
Bala
