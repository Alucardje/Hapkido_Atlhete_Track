# Registro de Cambios

## Cabecera
- **Modelo / Autor**: `opencode / mimo-v2.6-flash-free`
- **Fecha**: `2026-11-11`
- **Dia**: `Miercoles`
- **Herramienta**: `opencode`

## Descripcion del Cambio
**Analizador de Combate Fase 2: Captura exprés, Ficha de Esquina y alertas KO.**

Implementación completa de la Fase 2 del analizador determinista de combate. Todo funciona 100% offline sin servidor ni IA.

### 1. Captura Exprés de Esquina (`hapkido-analysis.js`)
- **`openCornerExpress(roundNum)`**: Modal inyectado desde JS (regla HARNESS) que se abre automáticamente al terminar el tiempo del round o manualmente con el botón "Esquina" en el marcador
- **Chips de captura rápida**:
  - Fatiga percibida 1-5 (single-select)
  - "¿Qué funcionó?" (multi-select: Golpes simples, Patadas altas, Barridos, Proyecciones, Contraataque, Cuerpo a cuerpo, Salidas laterales)
  - "¿Qué falló?" (multi-select, misma lista)
  - Tendencias del rival (multi-select: Patadas altas, Derribos, Presión constante, Contraataque, Cierre de distancia, Bajo guardia, Cambia de guardia)
  - Checkbox "No pudo cerrar distancia (problema de alcance)"
  - Nota rápida de texto libre
- **`saveCornerExpress(advance)`**: Guarda en `activeCombat.roundsData[round].cornerNotes`; si `advance=true`, avanza al siguiente round
- **`closeCornerExpress()`**: Cierra el modal
- Los datos viajan automáticamente al guardar el registro COMBATE en `finishCombat()`

### 2. Ficha de Esquina Imprimible (`hapkido-analysis.js`)
- **`printCornerSheet(athleteId)`**: Genera hoja imprimible en `#printable-area` + `window.print()`
- **Contenido**:
  1. Datos del atleta (nombre, cinta, categoría, perfil combate)
  2. Perfil subjetivo de combate (8 métricas 1-10 con observaciones)
  3. Análisis de estilo (estilo dominante, fortalezas, debilidades, indicaciones para coach secundario)
  4. Notas de esquina del último combate por round (fatiga, qué funcionó/falló, tendencias rival, alcance, nota)
  5. Alerta KO si aplica
- **Botón "Ficha de Esquina"** en el panel de análisis de combate (toolbar `.ca-toolbar`)

### 3. Comparación de Perfiles Subjetivos en H2H (`hapkido-athletes.js`)
- **Nuevo panel-card `#h2h-profile-card`** inyectado antes del tactical card
- Compara `athleteBlue.combatProfile` vs `athleteRed.combatProfile` lado a lado
- Muestra índice global de cada atleta + tabla comparativa de 8 métricas con flecha de ventaja (◀ Azul / ▶ Rojo) si diferencia ≥ 2 puntos
- Muestra mensaje "Sin perfil" si alguno no tiene registro

### 4. Alerta "Al Borde de KO Técnico" (gap ≥ 10 pts)
- **`analyzeCombatRecord`**: Calcula `koFlag = {active, direction, text, cls}`:
  - `margin >= 10`: `{active: true, direction: 'ahead', text: 'Dominio total: +X pts', cls: 'warning'}`
  - `margin <= -10`: `{active: true, direction: 'behind', text: 'Al borde de KO técnico: -X pts', cls: 'danger'}`
  - `|margin| < 10`: `{active: false, cls: 'neutral'}`
- **`analyzeAthleteCombatForm`**: Agrega `koAlerts: analyses.filter(a => a.koFlag.active)`
- **NUNCA se muestra en el marcador en vivo** — solo en historial y panel de análisis (decisión del usuario 2026-10-16)

**Dónde se muestra:**
1. **Panel de análisis** (`renderCombatAnalysisPanel`):
   - Chip "Alertas KO" en resumen (`.ca-chip`)
   - Tabla "Historial de Combates y Alertas de KO Técnico" con columnas: Fecha, Rival, Resultado, Margen, Alerta KO, Notas esquina
2. **Tabla de historial del atleta** (`renderAthleteHistoryTable`):
   - Badge "⚠ KO técnico" en columna de detalles para combates con `|gap| >= 10`
3. **Tabla H2H fights** (`renderH2HComparison`):
   - Nueva columna "Alerta KO (≥10 pts)" con badge indicando quién dominó

### 5. Hooks en Marcador (`hapkido-combat.js`, `index.html`)
- **Timer end hook** (`startTimer` línea ~528): Cuando `timerSeconds` llega a 0, en vez de `alert("¡Tiempo finalizado!")` ahora llama `this.openCornerExpress()` (si existe y hay combate activo)
- **Botón "Esquina"** en `scoreboard-footer` (index.html):
  ```html
  <button class="sec-btn" id="btn-score-corner" onclick="app.openCornerExpress()" title="...">
    <i class="fa-solid fa-clipboard-check"></i> Esquina
  </button>
  ```
- Se inserta antes de "Round Anterior" en el footer

### 6. Estilos CSS (`css/themes-analysis.css`)
- `.ca-toolbar`: Flexbox justify-end para botón Ficha de Esquina
- `.ca-history-table`: Tabla del historial con KO flags (min-width 620px, overflow-x auto)
- `#corner-express-modal .modal-content`: max-width 580px
- `.corner-block`, `.corner-block-title`: Secciones del modal (Fatiga, Qué funcionó/falló, Tendencias)
- `.chip-row`: Flexbox wrap para chips
- `.corner-chip`: Pills con hover/active states (accent color primary)
- `.corner-toggle`: Checkbox label flexbox
- `.h2h-profile-head`: Header comparativo (badge Azul vs badge Rojo)
- `.h2h-profile-row`: Grid 70px 1fr 70px para tabla comparativa
- `.h2h-profile-val.blue/.red`: Colores #38bdf8 / #ef4444
- Responsive `@media (max-width: 600px)`: Grid 54px 1fr 54px

### 7. Registro de Métodos (`hapkido-init.js`)
Agregados a `requiredMethods` (grupo "Combat Analysis Fase 2"):
- `openCornerExpress`
- `closeCornerExpress`
- `saveCornerExpress`
- `printCornerSheet`

### 8. Versionado
- `index.html`: Todos los `?v=20261016-02` → `?v=20261109-02` (23 archivos)
- `sw.js`: `CACHE_NAME = 'hapkido-tracker-v20261109-02'`

## Archivos Modificados
| Archivo | Cambios |
|---------|---------|
| `hapkido-analysis.js` | +400 líneas: KO flag, roundNotes, koAlerts, openCornerExpress, closeCornerExpress, saveCornerExpress, printCornerSheet, toolbar en panel |
| `hapkido-athletes.js` | +80 líneas: H2H profile comparison card, KO badge en fights table, KO badge en athlete history table |
| `hapkido-combat.js` | Timer end hook: alert → openCornerExpress |
| `index.html` | Botón "Esquina" en scoreboard-footer, bump ?v= a 20261109-02 |
| `css/themes-analysis.css` | +150 líneas: estilos Fase 2 (modal, chips, history table, H2H profile) |
| `hapkido-init.js` | +4 métodos en requiredMethods |
| `sw.js` | CACHE_NAME bump a v20261109-02 |

## Decisiones de Diseño
1. **Modal inyectado desde JS** (no markup estático en index.html) — cumple regla HARNESS §2
2. **Datos en `roundsData[round].cornerNotes`** — viaja automáticamente al guardar registro COMBATE, sin cambios en schema
3. **KO flag solo en historial/panel** — decisión explícita del usuario (2026-10-16): "NUNCA en vivo en el marcador"
4. **Chips con aria-pressed** — accesibilidad básica para toggle buttons
5. **`saveCornerExpress(advance)`** — un solo método para guardar y opcionalmente avanzar round (reduce duplicación)

## Testing
- ✅ `node --check` pasa en todos los archivos JS modificados
- ✅ Prueba lógica KO flag: margin=10 → ahead warning, margin=-12 → behind danger, margin=8 → inactive
- ✅ Prueba roundNotes: extrae cornerNotes del round 1 correctamente
- ✅ Prueba koAlerts: filtra análisis con flag activo
- ⚠️  Browser test pendiente (Python server no inició) — requiere validación manual

## Pendientes
- [ ] Validación manual en navegador: abrir modal esquina, guardar notas, imprimir ficha, verificar H2H profile card
- [ ] Actualizar `docs/MANUAL_USUARIO.md` con flujo de captura exprés y ficha de esquina
- [ ] Marcar en `TEST_MANUALES.md` los flujos FLUJO 14 (Analizador Combate) como PASS
