# Taxonomía de Módulos y Bloques Reutilizables NPES

- **Origen:** Síntesis estructurada a partir de `02_ESTANDAR_NPES/CAPITULO_04_ARQUITECTURA_UNIVERSAL.md` y `02_ESTANDAR_NPES/CAPITULO_05_INGENIERIA_DE_BLOQUES_PARTE_1.md` (originales del 2026-08-04)
- **Fecha de consolidación:** 2026-12-19
- **Estado:** Parcial
- **Clasificación:** `Hecho documentado` (lo presente en Cap. 4 y 5) + `Pendiente` (Módulos 06–14)

---

## 1. Módulos formalmente definidos en el Capítulo 4 (Parte 2) — `[HECHO DOCUMENTADO]`

| ID Módulo | Nombre | Función principal documentada | Dependencias documentadas | Estado |
|---|---|---|---|---|
| **Módulo 01** | **Objetivo** | Definir qué se desea generar (finalidad principal del proyecto). | Ninguna (origen del Pipeline Universal). | Documentado en Cap. 4 Parte 2 |
| **Módulo 02** | **Tipo de Contenido** | Definir la naturaleza visual o categoría del resultado (fotografía, ilustración, 3D, etc.). | Módulo 01 (Objetivo). | Documentado en Cap. 4 Parte 2 |
| **Módulo 03** | **Formato** | Establecer proporciones, encuadre general y soporte de salida. | Módulos 01 y 02. | Documentado en Cap. 4 Parte 2 |
| **Módulo 04** | **Escenario** | Describir el entorno espacial, temporal y ambiental donde ocurre la escena. | Módulos 01–03. | Documentado en Cap. 4 Parte 2 |
| **Módulo 05** | **Sujetos** | Definir los protagonistas o elementos principales presentes en el escenario. | Módulos 01–04. | Documentado en Cap. 4 Parte 2 |
| **Módulo 05B** | **Referencias Externas** | Incorporar referencias visuales, identidad fija o material base externo. | Módulos previos aplicables (especialmente Sujetos/Escenario). | Documentado en Cap. 4 Parte 2 |

> Para la definición completa (responsabilidad, anti-patrones y ejemplos originales), consultar íntegro `02_ESTANDAR_NPES/CAPITULO_04_ARQUITECTURA_UNIVERSAL.md`.

---

## 2. Módulos anunciados pero no recuperados (06 al 14) — `[PENDIENTE]`

Al cierre de la Parte 2 del Capítulo 4 (4 de agosto de 2026) se menciona explícitamente que los **Módulos 06 al 14** transformarían la base de escenario y sujetos en una representación visual completa mediante:
- Acciones
- Composición
- Materiales
- Iluminación
- Atmósfera
- Calidad
- *(y resto de módulos hasta completar los 14 del Pipeline Universal)*

> **Nota de rigor:** su numeración exacta y especificación individual quedan como `[PENDIENTE]` hasta recuperar el bloque original correspondiente o redactar y aprobar una nueva versión del estándar.

---

## 3. Reglas estructurales de ingeniería de bloques (Capítulo 5 · Parte 1) — `[HECHO DOCUMENTADO]`

Principios normativos recogidos en `02_ESTANDAR_NPES/CAPITULO_05_INGENIERIA_DE_BLOQUES_PARTE_1.md`:
1. **Responsabilidad única:** cada bloque resuelve un único aspecto de la especificación sin invadir funciones de otros bloques.
2. **Independencia entre bloques:** un bloque puede modificarse o sustituirse sin reescribir la especificación completa.
3. **Dependencias explícitas:** las relaciones entre bloques siguen una jerarquía ordenada (arquitectura en cascada).
4. **Clasificación por función:** los bloques se organizan por categorías funcionales (comenzando por los bloques de definición: Objetivo, Tipo de Contenido y Formato).

---

## 4. Propuesta complementaria de orden de 9 partes para imagen (`IMG-20261116-01`) — `[HIPÓTESIS]`

En el documento posterior `03_PROMPTS_IMAGEN/CRITERIO_IMAGEN_Y_ESTILO_IMG-20261116-01.md` (16 de noviembre de 2026) se registró como `[HIPÓTESIS]` de trabajo práctico un orden secuencial de 9 bloques para prompts de imagen:
1. `SUJETO`
2. `IDENTIDAD`
3. `ESCENA`
4. `COMPOSICIÓN`
5. `ESTILO`
6. `ILUMINACIÓN`
7. `DETALLES`
8. `MOVIMIENTO`
9. `RESTRICCIONES`

> **Cuestión pendiente:** conciliar esta secuencia práctica de 9 partes con el Pipeline Universal de 14 módulos de NPES una vez se recuperen o definan los Módulos 06–14.
