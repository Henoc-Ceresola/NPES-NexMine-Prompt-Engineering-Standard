# Guía de trabajo para IA (ChatGPT, Grok y Cursor)

Este repositorio es la fuente central pública del **NEXMINE PROMPT ENGINEERING STANDARD (NPES)**.  
Cualquier asistente de IA (**ChatGPT**, **Grok**, **Cursor** u otro agente) que consulte o amplíe este repositorio debe seguir estas reglas obligatorias.

---

## 1. Reglas estrictas de integridad

1. **No inventes contenido histórico:** si falta un capítulo, un módulo o un resultado de prueba, márcalo como `[PENDIENTE]`. Nunca reconstruyas conversaciones que no hayas leído.
2. **Etiqueta siempre el tipo de afirmación:**
   - `[HECHO DOCUMENTADO]`: texto original recuperado, resultado de prueba ejecutada o dato técnico verificado con fecha y fuente.
   - `[PROPUESTA]`: cambio, bloque o estándar sugerido pendiente de aprobación.
   - `[HIPÓTESIS]`: criterio o comportamiento esperado de un modelo que todavía no se ha probado empíricamente.
   - `[PENDIENTE]`: elemento faltante o por validar.
3. **No resumas ni sobrescribas prompts ni capítulos originales:**
   - Los originales recuperados deben permanecer íntegros.
   - Si creas una versión mejorada (por ejemplo `v0.2` o `v1.0`), guarda la nueva versión aparte o con control de versiones explícito y documenta las diferencias en `10_HISTORIAL_Y_DECISIONES/HISTORIAL_VERSIONES_Y_DECISIONES.md`.
4. **Cero secretos y cero datos privados (repositorio público):**
   - Nunca incluyas claves API, tokens, contraseñas, correos personales, teléfonos, rutas privadas sensibles ni datos internos de negocio de terceros proyectos.
5. **Separación de dominios:**
   - No mezcles documentación comercial o de negocio de otros proyectos del ecosistema salvo conocimiento técnico generalizable y debidamente sanitizado.

---

## 2. Cómo consultar este repositorio

1. Lee primero `ESTADO.md` e `INDICE.md` para saber qué partes son definitivas y cuáles son provisionales.
2. Consulta `01_FUNDAMENTOS/` y `02_ESTANDAR_NPES/` antes de diseñar cualquier bloque o prompt nuevo.
3. Revisa `08_ERRORES_Y_APRENDIZAJES/` para no repetir anti-patrones ya documentados.

---

## 3. Cómo incorporar nuevo material

1. Ubica el documento en la carpeta correspondiente (`01` a `10`).
2. Incluye siempre al inicio una cabecera con:
   - **Origen:** dónde se generó o recuperó (sin datos personales).
   - **Fecha original:** `YYYY-MM-DD`.
   - **Estado:** `Original recuperado` / `Borrador` / `Validado` / `Provisional`.
   - **Clasificación:** `Hecho documentado` / `Propuesta` / `Hipótesis` / `Pendiente`.
3. Actualiza `INDICE.md`, `ESTADO.md` y `10_HISTORIAL_Y_DECISIONES/HISTORIAL_VERSIONES_Y_DECISIONES.md` en el mismo cambio.
4. No desarrolles código de aplicación ni motores generativos dentro de este repositorio salvo decisión explícita del propietario.
