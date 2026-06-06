# Finite State Machine (NFA) Implementation

A simple Python implementation of a **Nondeterministic Finite Automaton (NFA)** developed as part of an undergraduate university course on **Formal Languages and Automata Theory**.

This project demonstrates how finite state machines can be modeled using object-oriented programming concepts and used to recognize whether an input string belongs to a language defined by the automaton.

## Features

* Create states (nodes) dynamically
* Add transitions between states
* Support multiple transitions for the same input symbol (NFA behavior)
* Support epsilon (`e`) transitions
* Check whether a string can be processed by the automaton
* Object-oriented design using Python classes

## Project Structure

### `Node`

Represents a state in the automaton.

Attributes:

* `nameValue` – unique identifier of the state
* `nxtNode` – dictionary containing outgoing transitions

Example:

```python
state = Node(5)
```

---

### `stateMachine`

Represents the finite state machine.

Main methods:

```python
addNode(parent, transition, new_state)
```

Creates a new state and connects it to an existing state.

```python
addEdge(parent, transition, target_state)
```

Adds an additional transition between existing states.

---

### `problem`

Represents a language recognition problem using the constructed automaton.

Main method:

```python
isInLanguage(string)
```

Processes the input string character by character and determines whether the automaton can follow a valid sequence of transitions.

## Example

```python
a = Node(5)

machine = stateMachine(a)
language = problem(machine)

language.statemachine.addNode(5, 1, 6)
language.statemachine.addNode(6, 0, 7)
language.statemachine.addNode(6, 1, 8)

language.statemachine.addEdge(5, '1', 8)
language.statemachine.addEdge(5, '0', 7)

print(language.isInLanguage('11'))
```

## Concepts Demonstrated

* Finite State Machines (FSM)
* Nondeterministic Finite Automata (NFA)
* Epsilon transitions
* Graph-based state representation
* Object-Oriented Programming in Python

## Academic Context

This project was developed approximately eight years ago during my Bachelor's studies as part of coursework related to formal languages, automata theory, or compiler construction. It is preserved here as an educational example and a record of my early programming experience.

## Possible Improvements

If revisiting the project today, some potential enhancements would include:

* Full acceptance-state support
* DFA-to-NFA conversion utilities
* State minimization algorithms
* Visualization using Graphviz
* Unit tests
* Type hints and modern Python conventions
* Improved epsilon-closure implementation
* Documentation and examples

## License

This project is shared for educational purposes. Feel free to use or modify it for learning and experimentation.
