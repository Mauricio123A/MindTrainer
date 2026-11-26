# MindTRAINER

Entrenador mental minimalista, progresivo y responsivo (**escritorio y móvil**) contenido en **un único archivo `index.html`** sin dependencias externas en tiempo de ejecución, listo para publicarse directamente en **GitHub Pages**.

---

## Características principales

- **13 minijuegos cognitivos infinitos (niveles ilimitados):**
  1. **MathBlitz** — Cálculo mental progresivo (desde sumas simples hasta operaciones combinadas y multiplicaciones).
  2. **Schulte Grid** — Atención visual en tableros ascendentes/descendentes (3×3 hasta 8×8+).
  3. **Memory Match** — Parejas de cartas con dificultad y pares crecientes.
  4. **1 N-Back** — Memoria de trabajo espacial N pasos atrás (sin límite de N).
  5. **Double N-Back** — Posición + letra/sonido simultáneos.
  6. **Triple N-Back** — Posición + color + letra/sonido simultáneos.
  7. **Number Memory** — Memorización de secuencias numéricas crecientes con tiempo de lectura ampliado.
  8. **Pattern Recall** — Reproducción de patrones espaciales en cuadrículas crecientes.
  9. **Simon Says** — Secuencias de colores en tableros escalables (4, 6, 9, 12 y hasta 16 botones).
  10. **Speed Match** — Velocidad de procesamiento comparando símbolos consecutivos.
  11. **Reaction Time** — Reflejos con trampas progresivas en niveles altos.
  12. **Word Memory** — Memoria verbal (palabra nueva vs. repetida).
  13. **Cube Vision** — Memorización de matrices de colores con rotaciones y transformaciones espaciales.
- **Inicio configurable por nivel:** Cada juego empieza en Nivel 1 y permite seleccionar cualquier nivel inicial hasta el máximo alcanzado en modo práctica o sesión completa.
- **Puntuación escalada por nivel:** Multiplicador progresivo según el nivel actual y el nivel de inicio (jugar desde niveles altos otorga sustancialmente más puntos que acumular rondas desde nivel 1).
- **Panel de Progreso, Gráficas y Logros (32 medallas):**
  - Gráfica de evolución por **Sesiones Completas** y gráfica independiente **por cada minijuego**.
  - **32 medallas digitales** (`Bronce`, `Plata`, `Oro`, `Platino`) con filtros, barras de progreso y desbloqueo en tiempo real (ej. *Racha de 50* en MathBlitz, *Maestro Nivel 50*, *Triple N-Back Nv.15*, rachas diarias).
- **Historial y almacenamiento optimizado (`LocalStorage` v4):**
  - Esquema compacto en tuplas (`v4`) con retención inteligente (conserva siempre los mejores récords), control de espacio usado, compactación manual y **exportación/importación en JSON** compatible con versiones anteriores.

---

## Datos del proyecto e IA

| Campo | Detalle |
| --- | --- |
| **Aplicación** | MindTRAINER — Entrenador Mental |
| **Formato de distribución** | Archivo único autocontenido (`index.html`, ~152 KB) |
| **Tecnologías** | HTML5, CSS3 (diseño responsivo *mobile-first*), JavaScript (Canvas 2D, `LocalStorage`, Web Audio) |
| **Entorno de desarrollo** | Google AI Studio Build |
| **Modelo de IA** | Google Gemini (`models/gemini-4-hydrogen`) |
| **Fecha de creación/actualización** | Noviembre 2026 |
| **Pruebas automatizadas** | Suite unitaria (`src/mindtrainer.test.ts`, 11 pruebas) + verificación visual en Chromium |
