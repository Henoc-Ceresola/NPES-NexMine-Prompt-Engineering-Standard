# Historial de Versiones y Decisiones Técnicas — NPES

- **Clasificación:** `Hecho documentado` + `Propuesta`

---

## 1. Historial de versiones del repositorio y del estándar

| Versión | Fecha | Descripción | Estado |
|---|---|---|---|
| **NPES Borrador Original (Cap. 1–5 Parte 1)** | 2026-08-04 | Redacción inicial de los Capítulos 1, 2, 3, 4 (Partes 1–3, sin Módulos 06–14) y Capítulo 5 (Parte 1), archivada por el autor en correos personales. | Recuperado e incorporado íntegro |
| **Notas de criterio visual (`IMG-20261116-01`)** | 2026-11-16 | Formalización práctica de orden de 9 partes para prompts de imagen, fórmulas y anti-patrones, con separación explícita `[HECHO]` / `[HIPÓTESIS]`. | Recuperado e incorporado íntegro |
| **Investigación de motores de imagen API** | 2026-12-18 | Verificación en vivo de catálogo de 69 modelos de imagen en OpenRouter, parámetros unificados, gap de upscaling y ZDR. | Extraído y sanitizado |
| **`v0.1-recuperacion-inicial` (este repositorio)** | 2026-12-19 | Creación del repositorio público `NPES-NexMine-Prompt-Engineering-Standard`, estructura documental en 10 carpetas, incorporación íntegra de todo el material recuperado y guía `AGENTS.md` para ChatGPT, Grok y Cursor. | **Publicado** |

---

## 2. Decisiones técnicas y de gobierno registradas (`[HECHO DOCUMENTADO]`)

1. **Repositorio público central independiente:** NPES vive en su propio repositorio público (`NPES-NexMine-Prompt-Engineering-Standard`) separado de otros proyectos del ecosistema NEX, para facilitar su consulta por ChatGPT, Grok, Cursor y la comunidad sin mezclar información privada ni de negocio.
2. **Separación estricta Especificación vs. Prompt Final:** adoptada desde NPES Cap. 3 y Cap. 4 Parte 3. La arquitectura del prompt es independiente del motor y se compila hacia cada modelo concreto.
3. **Prioridad documental antes de programar:** no se desarrollará todavía ninguna aplicación ni motor generativo hasta consolidar y completar el conocimiento del estándar NPES.
4. **Conservación sin reescritura de anomalías históricas:** el solapamiento de numeración del Capítulo 4 (`4.6`–`4.11` en Parte 2 vs. `4.6`–`4.10` en Parte 3) se conserva fielmente en los originales y se documenta aquí; su normalización se abordará en una futura versión `v1.0` aprobada.
5. **Política de repositorio público:** cero secretos, cero correos personales, cero datos privados de proyectos de negocio.

---

## 3. Decisiones pendientes (`[PENDIENTE]`)

- Confirmar si existen los **Módulos 06 al 14** del Capítulo 4 y las **Partes 2+** del Capítulo 5 en chats externos de ChatGPT/Grok para trasladarlos íntegros.
- Definir cómo armonizar el **Pipeline Universal de 14 módulos** (agosto 2026) con el **orden práctico de 9 partes para imagen** (noviembre 2026) en una futura versión `NPES v1.0`.
- Establecer el esquema formal de **compiladores por motor** (Gemini, FLUX, GPT Image, Grok Imagine, motores de vídeo) una vez se realicen pruebas empíricas en `07_EXPERIMENTOS/`.
