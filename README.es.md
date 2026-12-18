# 🏆 Sistema de Gestión de Jugadores y Partidas

[![CI](https://github.com/Rodri1923/event_manager_cpp/actions/workflows/ci.yml/badge.svg)](https://github.com/Rodri1923/event_manager_cpp/actions/workflows/ci.yml)

🌍 **[English](README.md) · [Español](README.es.md)**

> Proyecto académico en C++ que implementa estructuras dinámicas y TADs propios para gestionar jugadores, partidas y eventos.

## 📋 Descripción
Implementación final para un curso de Estructuras de Datos: un sistema construido desde cero con tipos abstractos de datos (TADs) y estructuras dinámicas propias — sin contenedores de la librería estándar — para gestionar fechas, eventos, partidas y jugadores.

## 🚀 Funcionalidades
- Gestión de fechas y eventos
- Agendas de eventos
- Jugadas, partidas y jugadores
- Implementación propia de: listas simple/doblemente enlazadas, pilas, colas, árboles binarios de búsqueda, conjuntos, cola de prioridad
- Suite de tests automatizados provista por el curso, ejecutada vía Makefile

## 🧱 Stack técnico
- C++
- Makefile
- Linux (entorno objetivo)

## 📁 Estructura del proyecto
```
include/       → archivos de cabecera (.h)
src/           → implementaciones en C++ (.cpp) — hechas por mí
test/          → casos de prueba (.in / .out), provistos por el curso
obj/           → archivos objeto generados al compilar
Makefile       → reglas de compilación, provisto por el curso
principal.cpp  → programa principal, provisto por el curso
```

## ▶️ Cómo ejecutar
> Pensado para Linux; compilar en macOS/Windows puede requerir ajustar flags del compilador.

```bash
make
./principal
```

Ejecutar un caso de prueba específico:
```bash
./principal < test/CP1-crear-liberar-vacia-esta-insertar.in
```

Ejecutar toda la suite de tests automatizados:
```bash
make testing
```

## ✍️ Autoría
`principal.cpp`, el `Makefile` y los archivos de test (`.in`/`.out`) fueron provistos por el curso. Todos los `.cpp` dentro de `src/` son implementación propia: `fecha.cpp`, `jugada.cpp`, `jugador.cpp`, `partida.cpp`, `jugadoresLDE.cpp`, `jugadoresABB.cpp`, `pilaJugador.cpp`, `colaJugadoresABB.cpp`, `conjuntoIds.cpp`, `tablaJugadores.cpp`, `aplicaciones.cpp`, `colaDePrioridadJugador.cpp`.

## 👤 Autor
**Rodrigo Navone**
[GitHub](https://github.com/Rodri1923) · [LinkedIn](https://www.linkedin.com/in/rodrigonavone)
