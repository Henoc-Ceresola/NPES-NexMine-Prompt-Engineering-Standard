# Investigación Técnica: Motores y APIs de Generación de Imágenes (Diciembre 2026)

- **Origen:** Extracto técnico generalizable y sanitizado de la comparativa de infraestructura de imágenes del ecosistema NEX (18 de diciembre de 2026)
- **Fecha original de verificación:** 2026-12-18
- **Estado:** Verificado en vivo (parcial: solo generación/edición de imagen; falta vídeo y benchmark visual empírico)
- **Clasificación:** `Hecho documentado` (endpoints, modelos, precios oficiales y capacidades verificadas) + `Hipótesis` (valoraciones cualitativas de fidelidad pendientes de benchmark)

> **Nota de alcance:** Se incluye únicamente conocimiento técnico reutilizable para NPES (motores, modalidades, capacidades de entrada/salida, límites técnicos y privacidad). Se ha excluido toda información comercial o privada de proyectos específicos.

---

## 1. Enfoque de API unificada frente a APIs directas (`[HECHO DOCUMENTADO]`)

Según el principio de **Independencia del Motor** de NPES (Capítulos 1, 2 y 4), separar la especificación del prompt del motor concreto permite cambiar de modelo sin rehacer la arquitectura.

Verificación técnica realizada el **18 de diciembre de 2026** sobre el hub **OpenRouter** como capa unificada:
- **Endpoints verificados:**
  - `GET /api/v1/images/models` y `GET /api/v1/models?output_modalities=image` (catálogo en vivo con **69 modelos de imagen activos** el 18/12/2026).
  - `POST /api/v1/images` para generación y edición homogénea entre proveedores (parámetros verificados: `model`, `prompt`, `aspect_ratio`, `resolution`, `quality`, `size`, `background`, `response_format`, `provider`, devolviendo `usage.cost` en USD).
  - `POST /api/v1/chat/completions` con `modalities: ["image", "text"]` para flujos de edición conversacional multi-turno.
- **Modelo económico verificado:** inferencia *pass-through* (0 % sobreprecio sobre la tarifa del proveedor) + comisión de recarga prepago (5,5 % con tarjeta, mín. $0.80; 5 % con USDC), con soporte **BYOK (Bring Your Own Key)** para conectar claves directas de proveedores si el volumen lo justifica.

---

## 2. Catálogo técnico de familias de modelos de imagen verificados (`[HECHO DOCUMENTADO]` + `[HIPÓTESIS]`)

| Modelo (ID verificado el 18/12/2026) | Entrada de imagen de referencia | Capacidad / Modalidad verificada | Precio de referencia verificado (USD) | Valoración cualitativa (`[HIPÓTESIS]` pendiente de benchmark) |
|---|---|---|---|---|
| `google/gemini-nano-banana-3` | **Sí** | `image, text → image, text` | ~$0.035 (1K) / $0.05 (2K) | Alta adherencia a instrucciones en español y retratos |
| `openai/gpt-image-2.6-sunburst` / `flare` | **Sí** | `text, image → image` | ~$0.04–$0.07 (1K medium) | Edición compleja precisa y coherencia de estilo |
| `black-forest-labs/flux.2-pro` / `flux.2-max` | **Sí** | `text, image → image` (multi-referencia) | ~$0.045 (1 MP pro) / ~$0.10 (max) | Alto rendimiento en arte pictórico y fotorrealismo |
| `black-forest-labs/flux-3-image` / `flux-3-1-image` | **Sí** | `text, image → image` | Desde ~$0.041/img | Nueva generación FLUX pendiente de evaluación |
| `x-ai/grok-imagine-image-2.0` | **Sí** | `text, image → image` | Input $0.01 + output desde $0.04 (1K Low) | Generación rápida; evaluar preservación facial |
| `bytedance-seed/seedream-5-5` / `4.5` | **Sí** | `text, image → image` | Input $0.008 + output competitivo | Buena ilustración; revisar requisitos de privacidad/jurisdicción |
| `recraft/recraft-v4.1-pro`, `-vector`, `remove-background` | **Sí** | Diseño gráfico, **SVG vectorial** y recorte de fondo | Pass-through Recraft | Especializado en diseño gráfico, iconos, logos vectoriales y recorte |

---

## 3. Limitación técnica verificada: Super-resolución / Upscaling (`[HECHO DOCUMENTADO]`)

- En la consulta en vivo del 18/12/2026, el catálogo de 69 modelos de imagen de OpenRouter contaba con **0 modelos dedicados de upscaling/super-resolución** (sin Topaz, Bria Upscale Exact, Real-ESRGAN ni Clarity Upscaler).
- **Alternativas técnicas identificadas (`[PROPUESTA]`):**
  1. Generación nativa en mayor resolución (2K/4K cuando el modelo lo soporta).
  2. Upscaling open-source local (ej. Real-ESRGAN) en infraestructura propia.
  3. Proveedor especializado bajo demanda (ej. `fal.ai` con Bria Upscale Exact / Topaz Precision V2) cuando se requiera alta resolución exacta para impresión (300 DPI).

---

## 4. Privacidad y Zero Data Retention (ZDR) (`[HECHO DOCUMENTADO]`)

- Se verificó soporte de controles granulares de **Zero Data Retention (ZDR)** por grupo de proveedores (`enforce_zdr_google`, `enforce_zdr_openai`, `enforce_zdr_xai`, `enforce_zdr_other`) y **Guardrails por API Key** (restricción de modelos permitidos y topes de gasto) para evitar entrenamiento con prompts o imágenes de entrada.
- **Implicación para NPES:** cuando un proyecto procese imágenes con datos personales o requisitos estrictos de privacidad, la capa de compilación/ejecución debe incluir metadatos de política de retención y selección de proveedor compatible con ZDR.

---

## 5. Pendiente de investigar (`[PENDIENTE]`)

- Evaluación comparativa empírica (benchmark visual controlado en `07_EXPERIMENTOS/`) de adherencia al estándar NPES en cada modelo.
- Diferencias de sintaxis óptima al compilar una misma especificación NPES hacia modelos basados en lenguaje natural (Gemini, GPT Image) frente a modelos de difusión (FLUX, etc.).
- Investigación equivalente para **motores generativos de vídeo**.
