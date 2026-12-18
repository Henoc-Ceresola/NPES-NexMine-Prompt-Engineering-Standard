# Anti-patrones, Limitaciones y Aprendizajes Recuperados

- **Origen:** Extraído de documentos originales recuperados (`NPES Cap. 1–4` del 2026-08-04, `IMG-20261116-01` del 2026-11-16 y `GRK-PRE-20261116-01` del 2026-11-16)
- **Fecha de consolidación:** 2026-12-19
- **Estado:** Parcial (base documental; pendiente de ampliar con fallos empíricos)
- **Clasificación:** `Hecho documentado` (lo citado de los originales) + `Hipótesis` (donde la fuente original lo marca como hipótesis)

---

## 1. Anti-patrones estructurales definidos en NPES (Capítulos 1 a 4) — `[HECHO DOCUMENTADO]`

1. **Mezclar responsabilidades dentro de un mismo módulo** *(Cap. 2 y Cap. 4)*:
   - Ejemplo documentado en el Módulo 01 (Objetivo): introducir iluminación, composición, materiales, cámara o parámetros técnicos dentro del módulo Objetivo rompe la separación de responsabilidades.
2. **Saturación semántica y competencia entre descriptores** *(Cap. 3)*:
   - Acumular listas largas de atributos sin estructura ni jerarquía provoca que los descriptores compitan por la atención del modelo y degraden la coherencia global.
3. **Listas planas de atributos en lugar de relaciones** *(Cap. 3)*:
   - Las relaciones explícitas entre elementos generan contexto real; las listas inconexas de adjetivos generan ruido.
4. **Confundir la especificación con el prompt final** *(Cap. 3 y Cap. 4 Parte 3)*:
   - Tratar el texto final enviado a un motor concreto como si fuera la arquitectura provoca acoplamiento al modelo y pérdida de reutilización.
5. **Duplicación de información entre módulos** *(Cap. 4 Parte 1)*:
   - Repetir la misma decisión en varios módulos genera contradicciones cuando se edita uno de ellos.

---

## 2. Factores que confunden a un generador de imágenes (`IMG-20261116-01`) — `[HIPÓTESIS]`

Recogido textualmente como `[HIPÓTESIS]` en `03_PROMPTS_IMAGEN/CRITERIO_IMAGEN_Y_ESTILO_IMG-20261116-01.md`:
- Incluir demasiadas instrucciones contradictorias.
- Mezclar varios estilos sin establecer uno dominante.
- Pedir demasiados detalles pequeños en una sola imagen.
- Usar palabras genéricas como *«futurista»*, *«avanzado»* o *«tecnológico»* sin concretar qué significan visualmente.
- Pedir una interfaz funcional completa mediante una imagen estática (*«una imagen puede representar una pantalla, pero no construir su funcionamiento»*).
- Dejar que el generador invente una estructura de interfaz completa en lugar de partir de una especificación visual previa.

---

## 3. Aprendizajes de iteración de prompts (`GRK-PRE-20261116-01`) — `[HECHO DOCUMENTADO]`

Recuperado de `GRK-PRE-20261116-01` (16 de noviembre de 2026):
- **Exceso de longitud y repetición:** un prompt largo y repetitivo degrada la claridad y exige compresión manteniendo solo el perfil esencial y la estructura modular.
- **Falsos cierres de aprobación:** expresiones coloquiales como *«Ok me parece perfecto»* no siempre implican aprobación final definitiva si inmediatamente después se solicitan ajustes de concisión o integración de bloques.

---

## 4. Limitaciones técnicas de motores detectadas (18/12/2026) — `[HECHO DOCUMENTADO]`

- **Ausencia de upscalers dedicados en hubs generalistas:** OpenRouter disponía el 18/12/2026 de 69 modelos de generación/edición de imagen, pero **0 modelos dedicados de upscaling/super-resolución**, lo que obliga a planificar por separado la etapa de reescalado cuando se necesita salida de alta resolución para impresión.
