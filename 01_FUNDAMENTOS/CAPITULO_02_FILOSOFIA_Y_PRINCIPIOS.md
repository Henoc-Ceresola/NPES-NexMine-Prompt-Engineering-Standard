# NPES — Capítulo 2 · Filosofía y Principios de Diseño

- **Origen:** Archivo personal del autor (texto original de NPES en 2 bloques consecutivos)
- **Fecha original:** 2026-08-04
- **Estado:** Original recuperado íntegro (Partes 1 y 2 completas)
- **Clasificación:** `Hecho documentado`

> **Nota editorial:** Se conservan íntegros ambos bloques originales tal como fueron archivados el 4 de agosto de 2026.

---

## Parte 1 (Apartados 2.1 a 2.3)

Perfecto. Ahora empieza el núcleo filosófico del estándar. Este capítulo es
muy importante porque todas las reglas posteriores se apoyarán en él.
NEXMINE PROMPT ENGINEERING STANDARD (NPES)
Capítulo 2 · Filosofía y Principios de Diseño
Introducción
Toda arquitectura necesita un conjunto de principios que definan su
comportamiento. Sin ellos, cualquier regla acaba convirtiéndose en una
recomendación aislada, difícil de justificar y aún más difícil de mantener.
El NPES no se construye sobre "trucos" para obtener mejores resultados. Se
construye sobre principios de ingeniería que buscan reducir la ambigüedad,
aumentar la coherencia y facilitar la reutilización del conocimiento.
Cada principio de este capítulo responde siempre a la misma estructura:
Principio
Problema
Solución
Justificación
Beneficios
Excepciones
Esta estructura permite comprender no solo qué debe hacerse, sino también
por qué se decidió hacerlo de esa forma y qué problema pretende resolver.
2.1 Principio de Responsabilidad Única
Principio
Cada bloque de una especificación debe tener una única responsabilidad
claramente definida.
Un bloque no debe mezclar información perteneciente a otro bloque.
Problema
Uno de los errores más frecuentes en los prompts tradicionales consiste en
mezclar distintos tipos de información dentro de la misma frase.
Por ejemplo, describir simultáneamente:
el personaje;
la iluminación;
la cámara;
el estilo;
la atmósfera.
Cuando esto ocurre, la especificación pierde claridad y resulta difícil
modificar cualquiera de sus partes sin afectar al conjunto.
Además, la reutilización se vuelve prácticamente imposible.
Solución
El NPES divide la especificación en bloques independientes.
Cada bloque responde únicamente a una pregunta concreta.
Por ejemplo:
¿Qué quiero generar?
¿Dónde ocurre?
¿Quién aparece?
¿Qué está haciendo?
¿Cómo está iluminado?
¿Qué restricciones existen?
Cada respuesta pertenece únicamente a un bloque.
Justificación
Separar responsabilidades facilita el mantenimiento del sistema.
Si posteriormente se desea modificar únicamente la iluminación, basta con
editar el bloque correspondiente sin alterar el escenario, los personajes o
la composición.
El conocimiento deja de estar mezclado y pasa a estar organizado.
Beneficios
Mayor claridad.
Mayor reutilización.
Menor probabilidad de contradicciones.
Modificaciones más sencillas.
Arquitectura escalable.
Excepciones
No existen excepciones intencionadas.
Si un bloque necesita información perteneciente a otro, debe establecer una
dependencia entre ambos, nunca absorber su responsabilidad.
2.2 Principio de Claridad Estructural
Principio
La claridad estructural siempre tiene prioridad sobre la longitud del texto.
Problema
Existe la creencia de que un prompt más largo produce mejores resultados.
La experiencia demuestra que esto no siempre es cierto.
En muchos casos, añadir más información solo incrementa el ruido y
dificulta la identificación de los elementos realmente importantes.
Solución
El objetivo no consiste en escribir más.
Consiste en organizar mejor.
Cada bloque debe contener únicamente la información necesaria para cumplir
su función.
Eliminar redundancias suele mejorar más una especificación que añadir
nuevos adjetivos.
Justificación
Una arquitectura clara facilita tanto el trabajo humano como la
transformación posterior de la especificación en un prompt adaptado a un
motor concreto.
Beneficios
Especificaciones más fáciles de leer.
Menor redundancia.
Mejor mantenimiento.
Mayor facilidad para automatizar.
Excepciones
En escenas extremadamente complejas puede ser necesario ampliar un bloque.
Sin embargo, la ampliación nunca debe romper su responsabilidad principal.
2.3 Principio de Separación entre Contenido y Estilo
Principio
El contenido y el estilo son conceptos diferentes y deben tratarse de forma
independiente.
Problema
Uno de los errores más habituales consiste en mezclar la descripción del
contenido con las preferencias estéticas.
Por ejemplo, describir simultáneamente:
"Una niña en Disneyland con iluminación cyberpunk."
Aquí se están mezclando dos responsabilidades distintas:
qué aparece;
cómo debe representarse.
Solución
El contenido define la escena.
El estilo define la forma de representarla.
La misma escena puede representarse como:
fotografía editorial;
óleo clásico;
anime;
Pixar;
cyberpunk;
acuarela;
ilustración infantil.
El contenido permanece.
Solo cambia el estilo.
Justificación
Separar ambos conceptos permite reutilizar la misma especificación en
múltiples estilos sin reescribir todo el documento.
Beneficios
Mayor reutilización.
Biblioteca de estilos independiente.
Fácil adaptación a nuevos proyectos.
Menor duplicidad.
Excepciones
Ninguna.
El estilo nunca debe sustituir al contenido.
Fin de la Primera Parte del Capítulo 2
En la siguiente parte continuaremos con los principios restantes, entre
ellos:
Cascada de Consecuencias Coherentes.
Determinismo mediante Restricciones.
Modularidad.
Reutilización.
Independencia del Motor.
Evolución basada en evidencia.
Estos principios terminarán de definir la filosofía completa sobre la que
se construye el NPES.

---

## Parte 2 (Apartados 2.4 a 2.8)

Perfecto. Este bloque completa la filosofía del NPES. Cuando terminemos el
Capítulo 2, ya tendremos definidos los principios que gobernarán todo el
estándar.
NEXMINE PROMPT ENGINEERING STANDARD (NPES)
Capítulo 2 · Filosofía y Principios de Diseño
Segunda Parte
2.4 Principio de Cascada de Consecuencias Coherentes
Principio
Toda especificación debe construirse siguiendo una secuencia lógica donde
cada bloque sirva de base para el siguiente.
Ningún bloque debe contradecir o invalidar decisiones tomadas anteriormente.
Problema
Uno de los errores más habituales en la creación de prompts consiste en
añadir información sin respetar una jerarquía lógica.
Por ejemplo, definir una iluminación muy concreta antes de haber decidido
el escenario, o describir materiales incompatibles con el entorno
previamente establecido.
Esto genera especificaciones inconsistentes y obliga al modelo a resolver
contradicciones.
Solución
El NPES organiza la información como una cascada de decisiones.
Cada bloque responde a una pregunta concreta y condiciona parcialmente los
bloques posteriores.
Ejemplo simplificado:
Objetivo
↓
Tipo de contenido
↓
Formato
↓
Escenario
↓
Sujetos
↓
Acciones
↓
Consecuencias
↓
Composición
↓
Materiales
↓
Iluminación
↓
Atmósfera
↓
Calidad
↓
Restricciones
↓
Parámetros
Cada nivel se apoya en el anterior.
Justificación
La mayoría de elementos visuales dependen de decisiones previas.
Por ejemplo:
La iluminación depende del escenario.
Las sombras dependen de la iluminación.
Los reflejos dependen de los materiales.
La atmósfera depende del conjunto.
Organizar las decisiones siguiendo esta lógica reduce contradicciones y
mejora la coherencia global.
Beneficios
Mayor consistencia.
Menos conflictos internos.
Mejor reutilización.
Arquitectura escalable.
Especificaciones más fáciles de mantener.
Excepciones
No existen excepciones estructurales.
Puede ampliarse un bloque, pero nunca romper el orden lógico de la cascada.
2.5 Principio de Determinismo mediante Restricciones
Principio
Las restricciones son tan importantes como las descripciones.
Definen aquello que el sistema no debe generar.
Problema
Muchos prompts describen únicamente lo que desean obtener.
Sin embargo, dejan abiertas numerosas interpretaciones no deseadas.
Como consecuencia aparecen errores repetitivos:
manos deformadas;
texto incorrecto;
objetos adicionales;
expresiones equivocadas;
estilos mezclados;
elementos fuera de contexto.
Solución
Toda especificación debe incorporar un bloque específico de restricciones.
Las restricciones forman parte del diseño y no deben considerarse un
añadido opcional.
Justificación
Definir únicamente el objetivo deja libertad excesiva al modelo.
Las restricciones reducen el espacio de soluciones posibles.
No obligan al modelo a hacer algo.
Le indican qué caminos debe evitar.
Beneficios
Mayor estabilidad.
Menor variabilidad.
Menos errores repetitivos.
Mejor control creativo.
Excepciones
Las restricciones nunca deben utilizarse para repetir información ya
definida en otros bloques.
Su función consiste exclusivamente en limitar resultados no deseados.
2.6 Principio de Modularidad
Principio
Cada bloque debe poder reutilizarse independientemente del resto de la
especificación.
Problema
Cuando toda la información está mezclada en un único texto, cualquier
modificación obliga a reescribir gran parte del documento.
Esto dificulta enormemente la reutilización.
Solución
El NPES trata cada bloque como un módulo independiente.
Por ejemplo:
Un escenario puede reutilizarse con distintos personajes.
Un estilo puede reutilizarse con distintos escenarios.
Una iluminación puede aplicarse sobre múltiples escenas.
Una composición puede mantenerse mientras cambia completamente el contenido.
Justificación
La modularidad reduce el trabajo repetitivo.
Permite construir nuevas especificaciones reutilizando componentes ya
validados.
Beneficios
Mayor velocidad.
Menor duplicidad.
Biblioteca reutilizable.
Fácil mantenimiento.
Excepciones
Los módulos pueden depender unos de otros.
Sin embargo, esa dependencia debe ser explícita y nunca implícita.
2.7 Principio de Independencia del Motor
Principio
La especificación debe existir antes que el prompt.
Problema
Cada motor utiliza una sintaxis distinta.
MidJourney utiliza unos parámetros.
Flux utiliza otros.
Stable Diffusion incorpora pesos.
ChatGPT interpreta instrucciones conversacionales.
Si la especificación depende directamente de un motor concreto, deja de ser
reutilizable.
Solución
El NPES separa claramente dos conceptos:
Especificación
Es la representación estructurada del conocimiento.
Prompt
Es la traducción de esa especificación al lenguaje requerido por un motor
determinado.
Justificación
El conocimiento permanece.
Solo cambia la forma de expresarlo.
Esta separación permite adaptar la misma especificación a distintos motores
sin modificar su arquitectura.
Beneficios
Mayor compatibilidad.
Preparado para motores futuros.
Menor dependencia tecnológica.
Facilita la automatización mediante compiladores.
Excepciones
Ninguna.
La especificación nunca debe construirse pensando exclusivamente en un
único motor.
2.8 Principio de Evolución Basada en Evidencia
Principio
Toda nueva regla incorporada al NPES debe estar respaldada por
observaciones y experimentos.
Problema
Es habitual incorporar recomendaciones basadas únicamente en opiniones o
experiencias aisladas.
Con el tiempo, esto convierte cualquier estándar en una colección de reglas
difíciles de justificar.
Solución
El NPES adopta un proceso de mejora continua basado en evidencia.
Toda nueva regla debe seguir un ciclo de validación:
Observación
↓
Hipótesis
↓
Experimento
↓
Comparación
↓
Análisis
↓
Conclusión
↓
Nueva regla
↓
Documentación
↓
Reutilización
Justificación
El estándar no pretende acumular trucos.
Pretende documentar conocimiento verificable.
Cada regla debe poder explicar:
qué problema resuelve;
cómo se descubrió;
por qué funciona mejor;
cuándo debe aplicarse.
Beneficios
Estándar vivo.
Mejora continua.
Mayor rigor técnico.
Menor dependencia de opiniones personales.
Excepciones
No deben incorporarse reglas basadas únicamente en preferencias estéticas o
modas temporales.
Conclusión del Capítulo 2
Los principios definidos en este capítulo constituyen la base filosófica
del NPES.
No describen cómo escribir un prompt concreto, sino cómo diseñar una
arquitectura capaz de producir especificaciones claras, reutilizables y
escalables.
Todos los capítulos posteriores desarrollarán estos principios desde un
punto de vista técnico, transformándolos en una metodología práctica para
la construcción de especificaciones generativas.
Capítulo 2 completado.
A partir del Capítulo 3 comenzaremos a explicar cómo un modelo interpreta
una especificación desde un modelo funcional práctico, preparando el
terreno para justificar por qué la arquitectura del NPES está organizada de
la forma en que lo está.
