# Sistemas Inteligentes (SSII · 2025–2026) — UCLM

Prácticas de laboratorio de **Sistemas Inteligentes** (Grado en Ingeniería Informática, Mención en Computación · Universidad de Castilla-La Mancha), implementadas desde cero en Python sin librerías de caja negra.

> **Demo interactiva en vivo:** prueba los 3 simuladores (búsqueda paso a paso, ascensor MDP y evolución VRP) directamente en el navegador en [rodrigodiazq.com/ai-lab/#ssii-algorithms](https://www.rodrigodiazq.com/ai-lab/#ssii-algorithms).

---

## Prácticas incluidas

| # | Práctica | Notebook | Algoritmos implementados | Resultado destacado |
| :-: | :--- | :--- | :--- | :--- |
| **01** | Búsqueda en espacio de estados | [Lab1_25_25_ES.ipynb](notebooks/Lab1_25_25_ES.ipynb) | Coste Uniforme (UCS), Primero el Mejor, **A\*** | **-59,7%** nodos expandidos vs UCS manteniendo coste óptimo |
| **02** | Aprendizaje por refuerzo (MDP) | [Lab2_25-26_ES.ipynb](notebooks/Lab2_25-26_ES.ipynb) | **Value Iteration** (model-based), **Q-Learning** (model-free) | Escalado hasta **6.315 estados**; **12,3×** menor MSE en `time_budget` |
| **03** | Algoritmos metaheurísticos | [Lab3_25-26_ES_v2.ipynb](notebooks/Lab3_25-26_ES_v2.ipynb) | **Hill Climbing** (2-swap), **Algoritmo Genético** (torneo, OX, elitismo) | Escape de óptimos locales (**-11,3%** distancia en gen. 29) |

---

## 1. Búsqueda en Espacio de Estados (`Lab1`)

Búsqueda de ruta de distancia mínima en mapas sintéticos 2D (`[0, 500] × [0, 500]`) modelados como grafos no dirigidos con ruido positivo $U[0, 10\%]$ en carreteras.

- **Arquitectura OOP:** clases `Estado`, `Accion`, `Problema`, `Nodo` y `MetodoDeBusqueda` con cola de prioridad (`PriorityQueue`) y tabla hash de cerrados para búsqueda en grafos sin estados repetidos.
- **Heurística admisible y consistente:** distancia euclídea $h(n) \le d_{\text{real}}(n, \text{goal})$, garantizando la optimalidad de **A\***.

### Resumen experimental

| Escenario | Algoritmo | Coste (`m ± s`) | Expandidos (`m ± s`) | Observación |
| :--- | :--- | ---: | ---: | :--- |
| Moderado (10 mapas · 30–50 ciudades) | **A\*** | **227.25 ± 163.54** | **5.11 ± 5.21** | **-57,8%** expandidos vs UCS |
| Moderado (10 mapas · 30–50 ciudades) | UCS | 227.25 ± 163.54 | 12.11 ± 8.34 | Óptimo (referencia) |
| Moderado (10 mapas · 30–50 ciudades) | Primero el Mejor | 247.28 ± 176.09 | 3.11 ± 2.57 | +8,8% subóptimo |
| Grande (20 mapas · 100–120 ciudades) | **A\*** | **518.01 ± 260.74** | **25.15 ± 25.46** | **-59,7%** expandidos vs UCS |
| Grande (20 mapas · 100–120 ciudades) | UCS | 518.01 ± 260.74 | 62.35 ± 34.22 | Óptimo (referencia) |
| Grande (20 mapas · 100–120 ciudades) | Primero el Mejor | 603.03 ± 344.77 | 11.00 ± 10.56 | +16,4% subóptimo |
| Trampa Heurística (200 ciudades · `C47→C25`) | **A\*** | **906.17** | **127** | **-32,8%** vs UCS (`189`), Best-First sube a `1127.95` (+24,5%) |

---

## 2. Aprendizaje por Refuerzo — Control de Ascensor MDP (`Lab2`)

Modelado de un ascensor en un edificio de $F$ plantas como un **MDP continuo** (sin estados terminales) con espacio de estados $s = (ef, \text{status}, o, d)$ de tamaño $|S| = F \cdot (1 + 2F(F-1))$.

- **Value Iteration:** convergencia exacta por ecuaciones de Bellman ($\theta = 10^{-6}$, $\gamma = 0.95$).
- **Q-Learning (model-free):** política $\varepsilon$-greedy sobre `ElevatorEnv` comparando los dos esquemas de tarea continua: `service_completion` vs `time_budget`.
- **Hallazgos principales:**
  - En demanda uniforme ($F=3$, 39 estados), la política óptima aparca espontáneamente en la planta central cuando está libre (`16.56` de recompensa y `20` servicios en 100 ticks).
  - Bajo priors sesgados (p. ej. 50% destino planta 0 o sesgo de origen), el piso de aparcamiento se desplaza hacia la zona de mayor demanda.
  - En entornos grandes (`6.315` estados con $F=15$), `time_budget` reduce **12,3×** el error cuadrático medio frente a $V^*(s)$ respecto a `service_completion` (MSE `0.803` vs `9.845`).

---

## 3. Metaheurísticas — VRP de Recogida y Entrega con Capacidad (`Lab3`)

Optimización combinatoria NP-difícil de rutas cerradas desde el depósito `C1` con restricciones de visita única, precedencia ($C_i$ antes que $C_j$) y capacidad máxima del vehículo $L$.

$$F(R) = \rho_{\text{ent}} \cdot p(R) - \rho_{\text{dis}} \cdot \hat{d}(R) - \Pi(R)$$

- **Ascenso de Colinas (Hill Climbing):** vecindad completa 2-swap manteniendo fija la base `C1`.
- **Algoritmo Genético (GA):** representación por permutación, selección por torneo, cruce **Order Crossover (OX)** preservando rutas válidas sin duplicados, mutación por intercambio y **elitismo**.
- **Hallazgos principales:**
  - En `N=10, seed=50 (medium)`, Hill Climbing se estanca en iteración 2 (`fitness = -0.1153`, dist. `424.13`), mientras el GA lo supera en la **generación 29** alcanzando `fitness = +0.0498` (`-11,3%` distancia).
  - En el estudio de mutación (`N=15, seed=123`), elevar $p_{\text{mut}}$ de `0.1` a `0.9` evita convergencia prematura y triplica el fitness (`0.0509 → 0.1687`, recortando distancia de `372.20` a `351.62`).

---

## Ejecución local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook notebooks/
```

## Autores

- **Rodrigo Díaz Quintanar** — [Portfolio](https://www.rodrigodiazq.com) · [GitHub](https://github.com/rodrivva)
- **José María Romero Tendero** (Grupo G1 · UCLM)
