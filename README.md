# AI Game Referee Chatbot – Rock Paper Scissors Plus

## Overview
This project implements a minimal AI Game Referee chatbot that runs a short
Rock–Paper–Scissors–Plus game. The referee enforces game rules, tracks state
across rounds, validates user input, and provides clear round-by-round feedback.

The solution is designed to evaluate logical reasoning, agent design,
Google ADK usage, product clarity, and engineering communication.

---

## Game Rules
- The game is played for a maximum of 3 rounds (best of 3)
- Valid moves: rock, paper, scissors, bomb
- Bomb can be used only once per player
- Bomb beats all other moves
- Bomb vs bomb results in a draw
- Invalid input wastes the round
- The game ends automatically after 3 rounds

---

## Architecture and Design
- A single **Referee Agent** manages the overall game flow
- Core game logic is implemented using explicit tools
- Game state is stored outside the prompt and persists across rounds
- The design follows Google ADK (Agent Development Kit) principles by separating:
  - Intent understanding
  - Game logic
  - Response generation

---

## Tools Used
The following explicit tools are defined and used:

- **validate_move**
  - Validates user input
  - Enforces bomb usage constraints
  - Handles invalid input gracefully

- **resolve_round**
  - Applies game rules
  - Determines the round winner
  - Explains the outcome of each round

- **update_game_state**
  - Updates scores
  - Tracks bomb usage
  - Advances the round counter

These tools are responsible for validation and state mutation, as required.

---

## State Modeling
The game state is explicitly modeled using a structured data object that tracks:
- Current round number
- User score
- Bot score
- Bomb usage for both user and bot

State does not live in the prompt and is updated only through tools, ensuring
clarity, consistency, and correctness across turns.

---

## Sample Interaction / Expected Output

The following example demonstrates the expected round-by-round behavior of the
AI referee chatbot:

Game Rules:

Best of 3 rounds

Moves: rock, paper, scissors, bomb

Bomb can be used once and beats all

Bomb vs bomb results in a draw

Invalid input wastes the round

--- Round 1 ---
User move: rock
Bot move: scissors
Round winner: User
Explanation: rock beats scissors
Score → User: 1 | Bot: 0

--- Round 2 ---
User move: fire
Result: Invalid input
Explanation: Invalid move wastes the round
Score → User: 1 | Bot: 0

--- Round 3 ---
User move: bomb
Bot move: paper
Round winner: User
Explanation: Bomb beats all other moves
Score → User: 2 | Bot: 0

=== Final Result ===
User wins



## Notes on Google ADK
This implementation follows Google ADK-style agent and tool abstractions as
required by the assignment. Google ADK is a restricted framework and is not
publicly executable. The sample interaction above represents the expected
runtime behavior of the system.
