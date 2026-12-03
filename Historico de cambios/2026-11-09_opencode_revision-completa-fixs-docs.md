# Revisión Completa del Proyecto — Fixes, Docs y Decisiones

**Fecha:** 2026-11-09  
**Responsable:** OpenCode (asistente)  
**Tipo:** Revisión integral + fixes + documentación

---

## 1. Verificación de Métricas Físicas No Obligatorias

**Estado:** ✅ Confirmado

El formulario `#physical-test-form` solo marca como `required`:
- `physical-athlete-select` (selector de atleta)
- `physical-date` (fecha de la prueba)

Todas las métricas (estatura, peso, cintura, grasa, etc.) son **opcionales**. La validación en `savePhysicalTest()` (hapkido-physical.js:290-304) solo exige:
1. Atleta + Fecha
2. Al menos 1 métrica

El guardado incremental (línea 306-314) hace merge con la ficha existente, permitiendo cargar datos a medida que se van midiendo.

---

## 2. Fixes Aplicados

### Bugs Críticos

| Bug | Archivo | Fix |
|-----|---------|-----|
| skipToNextTimerPhase dead branch | hapkido-timer.js:154 | Capturar `prevStatus` antes de `pauseTatamiTimer()` |
| generateTrainingPlanHTML null Ruffier crash | hapkido-physical.js:1204,1211,1575 | Guard `hasRuffier`, template con fallback "Pendiente" |

### Bugs Menores

| Bug | Archivo | Fix |
|-----|---------|-----|
| changeRound sin límite inferior | hapkido-combat.js:566 | Agregado `if (nextRound < 1) return;` |
| renderExamHistoryTable sin guard | hapkido-exams.js:389 | Guard `ed = rec.examDetails || {}`, escapeHTML, colspan 8 |
| showAlert heurística HTML | app.js:797 | Regex `/<[a-z][^>]*>/i` en vez de includes('<') |
| ruffier-index-val sin null check | app.js:590 | Null checks en idxEl y badge |
| firstScore \|\| 5.0 falsy zero | hapkido-athletes.js:836 | `\|\|` → `??` |
| SW offline fallback undefined | sw.js:121-124 | Response 503/504 como fallback |

### XSS Fixes

| Ubicación | Archivo |
|-----------|---------|
| Certificado: athlete.name, athlete.school | hapkido-exams.js:452,466 |
| Reporte físico: athlete.name, athlete.belt, athlete.school | hapkido-physical.js:1577,2530,2536-2537,2597 |
| Historial exámenes: athleteName, examDetails | hapkido-exams.js:384,389-393 |

---

## 3. Documentación Actualizada

| Archivo | Cambios |
|---------|---------|
| README.md | Estructura corregida (hapkido-combat.js, hapkido-analysis.js omitido, line counts), sección Modos de Operación agregada, nota de credenciales beta, docs/HARNESS y TEST_MANUALES en tabla |
| HARNESS.md | Line counts corregidos (2824, 2893), hapkido-combat.js renombrado, sección "Bugs conocidos" actualizada con fixes y pendientes |

---

## 4. Decisión: Descarte del Analizador de Combate Fase 2 (SUPERADA)

**⚠️ ACTUALIZACIÓN 2026-11-11:** Esta decisión fue **superada**. El usuario aclaró que lo descartado era el **analizador de video con IA** (que requería agente + servidor dedicado + 3 meses de entrenamiento + terabytes de video), NO el analizador determinista offline.

**Fase 2 del analizador determinista (captura exprés, ficha de esquina, H2H profiles, KO flag) SÍ se implementó** — ver `2026-11-11_opencode_analizador-combate-fase2.md`.

---

**Decisión original (2026-11-09):** El analizador de combate Fase 2 **se descarta**.

**Motivo:** Requería recursos adicionales (agente de IA, servidor dedicado) que exceden el alcance actual de la aplicación vanilla JS offline-first.

**Impacto (original):**
- Fase 1 del analizador (`hapkido-analysis.js`) se mantiene como está (funcionalidad determinista sin dependencias externas)
- Features pendientes de Fase 2 (captura de fatiga en descanso, ficha de esquina imprimible, comparativa subjetiva en H2H, flag "al borde de KO") **no se implementarán**
- Los tests FLUJO 14 del analizador se marcan como N/A

**Aclaración posterior:** El usuario confirmó que esta decisión aplicaba solo al enfoque de video+IA. El analizador determinista Fase 2 (100% offline) se implementó el 2026-11-11.

---

## 5. Estado de Tests Manuales

Los 14 flujos de `TEST_MANUALES.md` han sido ejecutados por el usuario pero no marcados. Se procederá a marcar los resultados después de la revisión del usuario.

---

## Pendientes

- [ ] Marcar resultados de TEST_MANUALES.md tras verificación del usuario
- [ ] Migrar 41 llamadas `alert()` nativo a `showAlert()`
- [ ] AudioContext singleton en timer (Fix #3)
- [ ] Agregar `.gitignore`
- [ ] Actualizar `docs/MANUAL_USUARIO.md` con features recientes
