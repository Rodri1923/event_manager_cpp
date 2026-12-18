# 🏆 Player Management & Scheduling System

[![CI](https://github.com/Rodri1923/event_manager_cpp/actions/workflows/ci.yml/badge.svg)](https://github.com/Rodri1923/event_manager_cpp/actions/workflows/ci.yml)

🌍 **[English](README.md) · [Español](README.es.md)**

> Academic C++ project implementing custom dynamic data structures and ADTs to manage players, matches, and events.

## 📋 Overview
Final implementation for a Data Structures course: a system built from scratch using custom abstract data types (ADTs) and dynamic structures — no standard library containers — to manage dates, events, matches, and players.

## 🚀 Features
- Dates and events management
- Event agendas
- Moves, matches, and players
- Custom-built: singly/doubly linked lists, stacks, queues, binary search trees, sets, priority queue
- Automated test suite provided by the course, run via Makefile

## 🧱 Tech Stack
- C++
- Makefile
- Linux (target environment)

## 📁 Project Structure
```
include/       → header files (.h)
src/           → C++ implementations (.cpp) — authored by me
test/          → test cases (.in / .out), provided by the course
obj/           → object files generated on build
Makefile       → build rules, provided by the course
principal.cpp  → main program, provided by the course
```

## ▶️ Getting Started
> Built for Linux; compiling on macOS/Windows may need compiler flag adjustments.

```bash
make
./principal
```

Run a specific test case:
```bash
./principal < test/CP1-crear-liberar-vacia-esta-insertar.in
```

Run the full automated test suite:
```bash
make testing
```

## ✍️ Authorship
`principal.cpp`, the `Makefile`, and the test files (`.in`/`.out`) were provided by the course. All `.cpp` files under `src/` are my own implementation: `fecha.cpp`, `jugada.cpp`, `jugador.cpp`, `partida.cpp`, `jugadoresLDE.cpp`, `jugadoresABB.cpp`, `pilaJugador.cpp`, `colaJugadoresABB.cpp`, `conjuntoIds.cpp`, `tablaJugadores.cpp`, `aplicaciones.cpp`, `colaDePrioridadJugador.cpp`.

## 👤 Author
**Rodrigo Navone**
[GitHub](https://github.com/Rodri1923) · [LinkedIn](https://www.linkedin.com/in/rodrigonavone)
