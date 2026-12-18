# NPES — Capítulo 5 · Ingeniería de Bloques (Parte 1)

- **Origen:** Archivo personal del autor (texto original de NPES)
- **Fecha original:** 2026-08-04
- **Estado:** Parcial / Provisional (solo Parte 1 recuperada; faltan Partes 2 en adelante)
- **Clasificación:** `Hecho documentado` (Parte 1) + `Pendiente` (definición individual de bloques)

> **Nota editorial:** Se conserva íntegra la Parte 1 recuperada. Las partes posteriores anunciadas al final del texto (documentación individual de cada bloque empezando por Objetivo, Tipo de Contenido y Formato) quedan pendientes de recuperar o redactar.

---

Perfecto. Continuamos con el documento oficial.
NEXMINE PROMPT ENGINEERING STANDARD (NPES)
CAPÍTULO 5 · INGENIERÍA DE BLOQUES
Parte 1 · Introducción y fundamentos
5.1 Introducción
La arquitectura NPES se construye mediante bloques independientes. Cada
bloque tiene una única responsabilidad y aporta un tipo concreto de
información a la especificación visual.
Esta división elimina uno de los principales problemas del Prompt
Engineering tradicional: mezclar conceptos diferentes dentro de una misma
descripción.
Cuando un mismo fragmento intenta definir simultáneamente el sujeto, la
iluminación, la composición, los materiales y el estilo, la especificación
pierde claridad y aumenta la probabilidad de interpretaciones ambiguas.
El NPES evita este problema mediante una arquitectura modular en la que
cada bloque responde únicamente a una pregunta concreta.
5.2 Principio de Responsabilidad Única
Cada bloque debe contener exclusivamente la información correspondiente a
su función.
No debe asumir responsabilidades pertenecientes a otros bloques.
Por ejemplo:
Bloque Escenario
Describe únicamente el entorno donde ocurre la escena.
No describe iluminación.
No describe calidad.
No describe materiales del personaje.
No describe composición.
Bloque Sujetos
Describe únicamente quién aparece.
No describe dónde está.
No describe cómo ilumina la escena.
No describe parámetros técnicos.
Bloque Iluminación
Describe únicamente la luz.
No describe colores del vestuario.
No describe materiales.
No describe acciones.
Este principio simplifica enormemente el mantenimiento de las
especificaciones.
Modificar un aspecto de la imagen implica modificar únicamente el bloque
correspondiente.
5.3 Independencia entre bloques
Aunque todos los bloques colaboran para construir una única imagen, cada
uno debe poder modificarse sin afectar al resto.
Por ejemplo:
Podemos sustituir completamente el escenario:
De:
Castillo cyberpunk.
A:
Bosque encantado.
Sin necesidad de modificar:
el sujeto;
la iluminación;
la calidad;
las restricciones;
los parámetros.
La arquitectura permanece estable.
Únicamente cambia el contenido del bloque correspondiente.
5.4 Dependencias entre bloques
Aunque los bloques sean independientes, existe una relación lógica entre
ellos.
El orden de aparición responde a una cadena de dependencias.
Por ejemplo:
El sujeto necesita un escenario.
La acción necesita un sujeto.
Las consecuencias necesitan una acción.
La composición necesita conocer todo lo anterior.
La iluminación necesita conocer toda la escena.
Los parámetros necesitan conocer la especificación completa.
Esta dependencia explica por qué el orden del NPES no es arbitrario.
Cada bloque aporta información necesaria para el siguiente.
5.5 Clasificación de los bloques
Dentro del NPES, los bloques pueden agruparse en cuatro grandes categorías
funcionales.
Bloques de definición
Definen qué debe generarse.
Ejemplos:
Objetivo.
Tipo de contenido.
Formato.
Bloques estructurales
Construyen la escena.
Ejemplos:
Escenario.
Sujetos.
Referencias externas.
Acciones.
Consecuencias.
Bloques visuales
Determinan el aspecto final.
Ejemplos:
Composición.
Materiales.
Iluminación.
Atmósfera.
Calidad.
Bloques de control
Limitan y ajustan el comportamiento del modelo.
Ejemplos:
Restricciones.
Parámetros.
Esta clasificación facilita la comprensión de la arquitectura y permite
extender el estándar sin romper su coherencia interna.
Fin de la Parte 1 del Capítulo 5.
En la siguiente parte comenzaremos a documentar cada bloque de forma
individual, empezando por los bloques de definición: Objetivo, Tipo de
Contenido y Formato, con su función, responsabilidad, dependencias, buenas
prácticas, anti-patrones y ejemplos.
