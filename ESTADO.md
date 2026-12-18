# ESTADO DEL REPOSITORIO NPES

**Última actualización:** 19 de diciembre de 2026 (Europe/Madrid, UTC+1)  
**Versión documental:** `v0.1-recuperacion-inicial`

---

## 1. Resumen ejecutivo de estado

| Área / Carpeta | Estado | Qué contiene actualmente | Qué falta / pendiente |
|---|---|---|---|
| **Raíz documental** (`README`, `ESTADO`, `INDICE`, `AGENTS`) | **Completo (v0.1)** | Estructura base, índice maestro, estado y guía para ChatGPT/Grok/Cursor | Actualizar conforme se añadan capítulos y pruebas |
| `01_FUNDAMENTOS/` | **Completo (originales)** | Capítulos 1, 2 (Partes 1 y 2) y 3 (Partes 1 y 2) originales del 4/08/2026 | Revisión editorial opcional sin alterar originales |
| `02_ESTANDAR_NPES/` | **Parcial / Provisional** | Capítulo 4 (Partes 1, 2 y 3) y Capítulo 5 (Parte 1) originales del 4/08/2026 | **Módulos 06 al 14** del Cap. 4; **Partes 2+** del Cap. 5; **Capítulos 6+** si existieron |
| `03_PROMPTS_IMAGEN/` | **Provisional** | Documento `IMG-20261116-01` (16/11/2026) con orden de 9 partes, fórmulas y criterios visuales | Prompts completos de campañas/escenas, edición/transformación e inpainting/continuidad |
| `04_PROMPTS_VIDEO/` | **Vacío / Provisional** | Plantilla y estructura de registro | Prompts de vídeo, control de cámara, movimiento, continuidad temporal y modelos de vídeo |
| `05_BLOQUES_REUTILIZABLES/` | **Parcial** | Taxonomía de Módulos 01–05B (Cap. 4) y clasificación de bloques (Cap. 5 Parte 1) | Especificación formal de Módulos 06–14 y biblioteca de bloques reutilizables validados |
| `06_MOTORES_Y_MODELOS/` | **Parcial** | Investigación técnica verificada de APIs y catálogo de modelos de imagen (18/12/2026) | Investigación equivalente para **motores de vídeo** y resultados de benchmarks visuales |
| `07_EXPERIMENTOS/` | **Vacío / Provisional** | Plantilla estándar para documentar experimentos reproducibles | Ejecutar y registrar pruebas reales (A/B de modelos, fidelidad, consistencia, edición) |
| `08_ERRORES_Y_APRENDIZAJES/` | **Parcial** | Anti-patrones y aprendizajes consolidados de NPES Cap. 1–4, `IMG-20261116-01` y `GRK-PRE-20261116-01` | Fallos empíricos con imágenes/vídeos de prueba y soluciones verificadas |
| `09_EJEMPLOS/` | **Parcial** | Ejemplos originales extraídos íntegros de NPES Cap. 4 y `IMG-20261116-01` | Ejemplos completos de extremo a extremo (especificación NPES → prompt compilado → resultado) |
| `10_HISTORIAL_Y_DECISIONES/` | **Completo (v0.1)** | Inventario de fuentes consultadas, material no recuperado, decisiones e historial | Mantener actualizado en cada nueva aportación |

---

## 2. Anomalías documentales detectadas en los originales (Hecho documentado)

1. **Hueco en el Capítulo 4 (Módulos 06 al 14):**  
   La *Segunda Parte* del Capítulo 4 (4 de agosto de 2026) define formalmente los **Módulos 01 al 05B** (Objetivo, Tipo de Contenido, Formato, Escenario, Sujetos y Referencias Externas) y anuncia a continuación la documentación de los **Módulos 06 al 14**. Sin embargo, en los envíos recuperados el siguiente bloque corresponde a *"CAPÍTULO 4 · ARQUITECTURA UNIVERSAL DEL PROMPT (Parte 3 de 3)"* (apartados 4.6 a 4.10 sobre compilación e independencia del modelo), sin incluir el desarrollo individual de los módulos 06 al 14.
2. **Solapamiento de numeración en el Capítulo 4:**  
   La Parte 2 numera los módulos como `4.6` a `4.11`, y la Parte 3 reinicia en `4.6` a `4.10`. Se conserva la numeración original íntegra en `02_ESTANDAR_NPES/CAPITULO_04_ARQUITECTURA_UNIVERSAL.md` dejando constancia explícita de la divergencia.
3. **Capítulo 5 incompleto:**  
   Solo se ha recuperado la *Parte 1 · Introducción y fundamentos* (5.1 a 5.5). Las partes individuales de cada bloque y posibles capítulos posteriores no aparecieron en ninguna fuente accesible.

---

## 3. Material no recuperado o pendiente de traslado desde chats externos (Pendiente)

- **Conversaciones externas en ChatGPT y Grok web** que no se hayan reenviado a correo ni guardado en GitHub/Drive/PC (no son accesibles automáticamente).
- **Módulos 06 al 14 del Capítulo 4** y **Partes 2+ del Capítulo 5** de NPES (si se redactaron en un chat que no se reenvió por correo).
- **Prompts originales de pruebas de imagen y vídeo** generados en sesiones anteriores de ChatGPT, Grok Imagine u otras plataformas creativas.
- **Prompts de edición/transformación y técnicas de referencia visual/continuidad** aplicadas en proyectos previos.
