# NEXMINE PROMPT ENGINEERING STANDARD (NPES)

Repositorio oficial y público para recopilar, organizar, documentar y evolucionar el conocimiento de **ingeniería de prompts del ecosistema NexMine**, con foco especial en la **generación y edición de imágenes y vídeos mediante IA**.

> **Estado actual:** Primera versión documental consolidada (**v0.1 — Recuperación inicial**, 19 de diciembre de 2026).  
> Este repositorio contiene únicamente **documentación y estándar técnico**. Todavía no incluye una aplicación ni un motor generativo ejecutable.

---

## Principios de rigor documental de este repositorio

1. **Cero invención:** no se reconstruyen conversaciones no consultables ni se rellenan huecos con texto inventado.
2. **Clasificación explícita:** todo el contenido distingue entre:
   - **Hecho documentado:** texto original recuperado o dato técnico verificado con fuente y fecha.
   - **Propuesta:** diseño o criterio planteado, pendiente de validación experimental.
   - **Hipótesis:** suposición técnica o de comportamiento de modelos sujeta a comprobación.
   - **Pendiente:** material no recuperado todavía o capítulo por redactar/validar.
3. **Conservación íntegra de originales:** los capítulos originales del estándar NPES y los prompts/ejemplos recuperados se conservan íntegros sin resumirlos ni parafrasearlos.
4. **Historial de versiones:** cuando existen partes con distinta numeración o evolución, se conservan ambas y se explican las diferencias.
5. **Seguridad de repositorio público:** no se almacenan claves, tokens, credenciales, direcciones de correo personal ni datos privados.

---

## Estructura del repositorio

| Carpeta / Archivo | Propósito | Estado |
|---|---|---|
| `README.md` | Visión general, reglas y mapa rápido del repositorio | Completo (v0.1) |
| `ESTADO.md` | Estado real de cobertura: qué está completo, qué es provisional y qué falta | Completo (v0.1) |
| `INDICE.md` | Índice maestro navegable de todos los documentos | Completo (v0.1) |
| `AGENTS.md` | Guía de trabajo para **ChatGPT, Grok y Cursor** al consultar o ampliar NPES | Completo (v0.1) |
| `01_FUNDAMENTOS/` | Capítulos 1, 2 y 3 del estándar NPES (visión, filosofía, interpretación del modelo) | Completo (originales recuperados) |
| `02_ESTANDAR_NPES/` | Capítulos 4 y 5 del estándar NPES (arquitectura universal e ingeniería de bloques) | Parcial (faltan Módulos 06–14 y Cap. 5 Parte 2+) |
| `03_PROMPTS_IMAGEN/` | Metodología y prompts de generación/edición de imágenes | Provisional (1 documento recuperado) |
| `04_PROMPTS_VIDEO/` | Metodología y prompts de generación de vídeo | Provisional (pendiente de aportar material) |
| `05_BLOQUES_REUTILIZABLES/` | Catálogo y taxonomía de bloques y módulos reutilizables NPES | Parcial (Módulos 01–05B + taxonomía Cap. 5) |
| `06_MOTORES_Y_MODELOS/` | Investigaciones técnicas sobre APIs, motores y modelos generativos | Parcial (imágenes verificado 18/12/2026; vídeo pendiente) |
| `07_EXPERIMENTOS/` | Pruebas controladas, comparativas visuales y benchmarks reproducibles | Provisional (pendiente de ejecutar pruebas) |
| `08_ERRORES_Y_APRENDIZAJES/` | Anti-patrones, fallos detectados, limitaciones y aprendizajes | Parcial (extraído de fuentes recuperadas) |
| `09_EJEMPLOS/` | Ejemplos originales de prompts y especificaciones NPES | Parcial (ejemplos originales conservados) |
| `10_HISTORIAL_Y_DECISIONES/` | Registro de fuentes consultadas, recuperaciones, versiones y decisiones técnicas | Completo (v0.1) |

---

## Cómo empezar

- Para leer el estándar desde el principio: entra en `01_FUNDAMENTOS/` y continúa por `02_ESTANDAR_NPES/`.
- Para saber exactamente qué falta por recuperar o completar: consulta `ESTADO.md`.
- Si eres un asistente de IA (**ChatGPT**, **Grok** o **Cursor**) trabajando sobre este repositorio: lee primero `AGENTS.md`.
