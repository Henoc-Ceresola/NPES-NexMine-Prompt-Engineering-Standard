# NPES — Capítulo 4 · Arquitectura Universal de la Especificación y del Prompt

- **Origen:** Archivo personal del autor (3 bloques consecutivos recuperados)
- **Fecha original:** 2026-08-04
- **Estado:** Original recuperado parcialmente (**faltan los Módulos 06 al 14**)
- **Clasificación:** `Hecho documentado` (texto original) + `Pendiente` (Módulos 06–14)

> **Notas editoriales importantes:**
> 1. Se conservan íntegros los 3 bloques originales recuperados sin alterarlos.
> 2. En los originales existe un **solapamiento de numeración**: la Parte 2 numera los Módulos 01–05B como `4.6`–`4.11`, mientras que la Parte 3 (titulada *"CAPÍTULO 4 · ARQUITECTURA UNIVERSAL DEL PROMPT (Parte 3 de 3)"*) reinicia la numeración en `4.6`–`4.10`.
> 3. **Hueco detectado (`[PENDIENTE]`):** al final de la Parte 2 se indica que continuaría la documentación detallada de los **Módulos 06 al 14**. Ese bloque intermedio no se encontró en las fuentes accesibles y queda pendiente de recuperar o redactar.

---

## Parte 1 · Pipeline Universal y Principios Estructurales (4.1 a 4.5)

Perfecto.
NEXMINE PROMPT ENGINEERING STANDARD (NPES)
Capítulo 4 · Arquitectura Universal de la Especificación
Introducción
Una vez definidos los principios filosóficos del NPES y el modelo funcional
sobre el que se fundamenta, el siguiente paso consiste en establecer una
arquitectura formal para construir cualquier especificación.
Esta arquitectura recibe el nombre de Pipeline Universal NPES.
El Pipeline Universal define el orden en que debe organizarse la
información, la responsabilidad de cada bloque y las relaciones existentes
entre ellos.
No describe un prompt concreto.
Describe la estructura que debe seguir cualquier especificación antes de
ser transformada en el formato requerido por un motor generativo.
El objetivo principal del Pipeline Universal es garantizar que todas las
especificaciones compartan una organización coherente, independientemente
del proyecto, del estilo artístico o del sistema de generación utilizado.
4.1 El Pipeline Universal NPES
El Pipeline Universal organiza la información siguiendo una construcción
progresiva del contexto.
Cada módulo añade una nueva capa de información sobre la ya existente.
El resultado no es una lista de instrucciones independientes, sino una
estructura donde cada decisión condiciona y complementa las siguientes.
La arquitectura oficial del NPES está formada por los siguientes módulos:
01. Objetivo

↓

02. Tipo de Contenido

↓

03. Formato

↓

04. Escenario

↓

05. Sujetos

↓

05B. Referencias Externas (Opcional)

↓

06. Acciones

↓

07. Consecuencias

↓

08. Composición

↓

09. Materiales

↓

10. Iluminación

↓

11. Atmósfera

↓

12. Calidad

↓

13. Restricciones

↓

14. Parámetros del Motor
Este orden no es arbitrario.
Cada módulo existe porque los módulos posteriores dependen parcialmente de
las decisiones tomadas en los anteriores.
Modificar el orden rompe la lógica de construcción del contexto y aumenta
la probabilidad de generar inconsistencias.
4.2 Arquitectura en Cascada
El NPES utiliza una arquitectura en cascada.
Esto significa que la información no se procesa como elementos aislados,
sino como una secuencia de decisiones relacionadas.
Cada bloque responde únicamente a una pregunta concreta.
Por ejemplo:
Objetivo
¿Qué quiero generar?
↓
Tipo de contenido
¿Qué tipo de representación será?
↓
Formato
¿Cómo se mostrará?
↓
Escenario
¿Dónde ocurre?
↓
Sujetos
¿Quién aparece?
↓
Acciones
¿Qué sucede?
↓
Consecuencias
¿Qué provoca esa acción?
↓
Composición
¿Cómo se organiza visualmente?
↓
Materiales
¿De qué están hechos los elementos?
↓
Iluminación
¿Cómo se ilumina la escena?
↓
Atmósfera
¿Qué sensación transmite?
↓
Calidad
¿Qué nivel técnico debe alcanzar?
↓
Restricciones
¿Qué debe evitar el sistema?
↓
Parámetros
¿Cómo debe interpretarlo el motor concreto?
4.3 Macroestructura y Microestructura
El Pipeline Universal puede dividirse en dos niveles.
Macroestructura
Construye el significado de la escena.
Incluye:
Objetivo.
Tipo de contenido.
Formato.
Escenario.
Sujetos.
Referencias externas.
Acciones.
Consecuencias.
En esta fase todavía no se define la apariencia visual final.
Se construye la lógica de la escena.
Microestructura
Define cómo debe representarse esa escena.
Incluye:
Composición.
Materiales.
Iluminación.
Atmósfera.
Calidad.
Restricciones.
Parámetros.
En esta fase no cambia el significado.
Únicamente cambia la forma de representarlo.
4.4 Dependencias entre módulos
Cada módulo posee dependencias naturales respecto a otros módulos.
Por ejemplo:
La iluminación depende del escenario.
Los reflejos dependen de los materiales.
La atmósfera depende del escenario y de la iluminación.
Las consecuencias dependen de las acciones.
La composición depende de los sujetos.
Las restricciones afectan al conjunto de la especificación.
Los parámetros únicamente controlan el motor de generación.
Esta organización evita que distintos bloques intenten controlar
simultáneamente el mismo aspecto de la escena.
4.5 El principio de no duplicación
Cada decisión debe aparecer una sola vez dentro de la arquitectura.
Si una característica ya ha sido definida en un bloque, no debe repetirse
innecesariamente en otros módulos.
La repetición aumenta la complejidad, dificulta el mantenimiento y puede
introducir contradicciones.
Cuando un bloque necesita información definida anteriormente, debe asumirla
mediante herencia de contexto y no volver a describirla.
Este principio convierte al Pipeline Universal en una arquitectura limpia,
modular y fácilmente reutilizable.
Conclusión del Primer Bloque del Capítulo 4
El Pipeline Universal constituye la estructura oficial del NPES.
Toda especificación desarrollada bajo este estándar deberá organizar la
información siguiendo esta arquitectura, respetando el orden de
construcción del contexto, la responsabilidad única de cada módulo y las
dependencias existentes entre ellos.
A partir de este punto, los siguientes apartados del Capítulo 4
desarrollarán cada módulo de forma individual, definiendo con precisión su
función, alcance, dependencias, errores habituales y buenas prácticas de
diseño.

---

## Parte 2 · Definición Formal de los Módulos 01 a 05B (4.6 a 4.11)

Perfecto.
NEXMINE PROMPT ENGINEERING STANDARD (NPES)
Capítulo 4 · Arquitectura Universal de la Especificación
Segunda Parte · Definición Formal de los Módulos
4.6 Módulo 01 · Objetivo
Función
El módulo Objetivo define qué se desea generar.
Es el punto de partida de toda la especificación y determina la intención
principal del proyecto.
No describe la escena.
No describe el estilo.
No describe personajes.
Únicamente responde a la pregunta:
¿Qué quiero crear?
Responsabilidad
Su única responsabilidad consiste en establecer la finalidad de la
generación.
Ejemplos:
Ilustración cinematográfica.
Fotografía hiperrealista.
Concept art.
Render arquitectónico.
Animación.
Logotipo.
Diseño de producto.
Dependencias
No depende de ningún otro módulo.
Es el origen del Pipeline Universal.
Anti-patrones
No incluir:
iluminación;
composición;
materiales;
cámara;
parámetros técnicos.
Todo ello pertenece a módulos posteriores.
Ejemplo
Correcto:
Masterwork cinematic cyberpunk illustration.
Incorrecto:
Masterwork cinematic cyberpunk illustration with dramatic rain, blue
lighting, volumetric fog and reflective floor.
La primera frase define el objetivo.
La segunda mezcla responsabilidades.
4.7 Módulo 02 · Tipo de Contenido
Función
Define la naturaleza visual del resultado.
Responde a:
¿Cómo debe representarse ese objetivo?
Responsabilidad
Determinar el lenguaje visual principal.
Ejemplos:
Fotografía.
Ilustración.
Pintura digital.
Concept art.
Render 3D.
Animación.
Pixel art.
Acuarela.
Boceto.
Low poly.
Dependencias
Depende del Objetivo.
Anti-patrones
No definir personajes.
No definir escenarios.
No introducir iluminación.
No introducir materiales.
Ejemplo
Correcto:
Hyper realistic cinematic photography.
Correcto:
Stylized digital illustration inspired by modern animation.
Incorrecto:
Realistic photograph with blue neon lights and rainy streets.
La iluminación pertenece a otro módulo.
4.8 Módulo 03 · Formato
Función
Define cómo se presentará visualmente la generación.
Responde a:
¿Qué formato físico o visual tendrá?
Responsabilidad
Describe:
relación de aspecto;
orientación;
plano;
encuadre general.
Ejemplos
Vertical 9:16.
Horizontal 16:9.
Square 1:1.
Close-up.
Full body.
Medium shot.
Wide shot.
Dependencias
Depende del Tipo de Contenido.
Anti-patrones
No introducir personajes.
No introducir acciones.
No introducir iluminación.
4.9 Módulo 04 · Escenario
Función
Construir el mundo donde sucede la escena.
Es el primer módulo que crea contexto espacial.
Responsabilidad
Define:
ubicación;
arquitectura;
entorno;
época;
clima general;
elementos permanentes.
Descubrimiento
Durante el desarrollo del NPES se observó que el escenario condiciona una
gran parte de las decisiones posteriores.
La iluminación.
Los materiales.
La atmósfera.
La composición.
Incluso las acciones.
Por ello ocupa una posición temprana dentro del Pipeline.
Anti-patrones
No describir aún lo que hacen los personajes.
No introducir efectos de iluminación complejos.
No hablar de calidad.
Ejemplo
Correcto:
Ancient cyberpunk fortress built over gigantic cliffs with neon circuitry
embedded into gothic stone walls.
Incorrecto:
Ancient cyberpunk fortress illuminated by dramatic pink rim lights with
cinematic camera and reflective materials.
Cada bloque debe asumir únicamente su responsabilidad.
4.10 Módulo 05 · Sujetos
Función
Definir los elementos principales de la escena.
Responde a:
¿Quién o qué aparece?
Responsabilidad
Describe:
personajes;
animales;
vehículos;
objetos principales;
criaturas;
edificios protagonistas.
Incluye únicamente características propias del sujeto.
Qué debe contener
Aspecto físico.
Vestimenta.
Expresión.
Proporciones.
Identidad.
Accesorios.
Qué no debe contener
Acciones.
Iluminación.
Materiales del escenario.
Composición.
Parámetros técnicos.
Ejemplo
Correcto:
Jinx from Arcane with pale skin, long blue braids, chaotic smile, tattoos,
cropped jacket and combat boots.
Incorrecto:
Jinx illuminated by blue neon lights while jumping dramatically inside a
rainy castle.
La iluminación y la acción pertenecen a módulos posteriores.
4.11 Módulo 05B · Referencias Externas
Función
Incorporar información visual procedente de recursos externos que no
resulta eficiente describir únicamente mediante texto.
Este módulo convierte al NPES en una arquitectura multimodal.
Responsabilidad
Gestionar todas las referencias externas utilizadas durante la generación.
Por ejemplo:
fotografías de identidad;
retratos;
logotipos;
imágenes de estilo;
bocetos;
planos;
renders;
composiciones;
referencias arquitectónicas;
texturas;
capturas de pantalla.
Justificación
Algunas características visuales son extremadamente difíciles de describir
mediante lenguaje natural.
Una fotografía puede representar miles de detalles imposibles de expresar
con precisión utilizando únicamente texto.
Separar estas referencias en un módulo específico evita mezclarlas con la
descripción textual del sujeto.
Dependencias
Este módulo complementa al bloque Sujetos.
No lo sustituye.
La descripción textual continúa siendo necesaria.
Las referencias únicamente aportan información adicional.
Anti-patrones
No describir la imagen.
No mezclar instrucciones del motor.
No indicar pesos específicos.
Los parámetros asociados a cada motor pertenecen exclusivamente al módulo
de Parámetros.
Ejemplo
Referencia 01:
Fotografía de identidad del sujeto principal.
Objetivo:
Mantener máxima fidelidad facial.
Referencia 02:
Logotipo corporativo.
Objetivo:
Respetar geometría, colores y proporciones.
Referencia 03:
Imagen de referencia arquitectónica.
Objetivo:
Inspirar el diseño del escenario sin copiar literalmente la composición.
Conclusión de la Segunda Parte del Capítulo 4
Los primeros módulos del Pipeline Universal construyen el significado de la
escena.
Hasta este punto todavía no se ha definido cómo debe verse visualmente.
Únicamente se ha establecido:
qué se genera;
de qué tipo es;
cómo se presenta;
dónde ocurre;
quién participa;
qué referencias externas complementan la especificación.
Sobre esta base se construirán, en la siguiente parte del capítulo, los
módulos responsables de transformar esa información en una representación
visual completa mediante acciones, composición, materiales, iluminación,
atmósfera y calidad.
Continúa con la tercera parte del Capítulo 4, donde se documentarán los
módulos 06 al 14 con el mismo nivel de detalle. Ese bloque completará la
arquitectura oficial del NPES.

---

## [PENDIENTE] Módulos 06 al 14

> **Estado:** `Pendiente de recuperar o redactar`.  
> No se ha inventado ni reconstruido el desarrollo formal de los módulos 06 al 14.

---

## Parte 3 · Arquitectura Universal del Prompt, Compilador e Independencia (4.6 a 4.10 en numeración original)

Perfecto. Seguimos exactamente donde lo dejamos.
CAPÍTULO 4 · ARQUITECTURA UNIVERSAL DEL PROMPT (Parte 3 de 3)
4.6 El Prompt Final no es la Arquitectura
Uno de los descubrimientos más importantes realizados durante el desarrollo
del NPES es que la arquitectura interna y el prompt final no son la misma
cosa.
Este principio modifica completamente la forma tradicional de construir
prompts.
Durante mucho tiempo se asumió que un prompt era simplemente un texto
escrito en lenguaje natural que el usuario introducía directamente en el
modelo. Sin embargo, la experiencia acumulada demuestra que este enfoque
mezcla dos responsabilidades distintas:
La organización del conocimiento.
La comunicación con el modelo.
El NPES separa ambas responsabilidades.
La arquitectura organiza la información.
El prompt final comunica esa información al modelo.
Son procesos distintos.
4.7 La Arquitectura como Representación Estructurada
Internamente, toda la información debe mantenerse organizada mediante
bloques independientes.
Cada bloque representa una única responsabilidad dentro del sistema.
Por ejemplo:
Objetivo.
Tipo de contenido.
Formato.
Escenario.
Sujetos.
Referencias externas.
Acciones.
Consecuencias.
Composición.
Materiales.
Iluminación.
Atmósfera.
Calidad.
Restricciones.
Parámetros.
Esta estructura constituye la representación canónica del proyecto.
No está pensada para ser enviada directamente al modelo.
Está pensada para que el sistema pueda comprender, modificar, reutilizar y
validar cada componente de forma independiente.
4.8 El Compilador de Prompt
Una vez construida la arquitectura interna, entra en funcionamiento un
segundo componente del sistema:
El Compilador de Prompt.
Su función consiste en transformar la estructura modular en un texto
continuo optimizado para el modelo generativo correspondiente.
Este proceso es equivalente al funcionamiento de un compilador en
ingeniería del software.
El usuario trabaja sobre una representación estructurada.
El compilador genera automáticamente el formato que entiende el modelo.
Esta separación aporta ventajas fundamentales:
El usuario nunca necesita preocuparse por el orden final del texto.
El sistema puede reorganizar automáticamente la información según el modelo
utilizado.
Es posible adaptar el mismo proyecto a distintos motores sin reconstruir
toda la especificación.
La arquitectura permanece estable aunque cambie la sintaxis del modelo.
4.9 Independencia respecto al Modelo
Uno de los principios fundamentales del NPES consiste en que la
arquitectura nunca debe depender de un modelo concreto.
Midjourney, GPT Image, Flux, Ideogram, Runway, Kling o cualquier otro
sistema pueden requerir formatos diferentes.
Sin embargo, el conocimiento permanece idéntico.
Lo único que cambia es la fase de compilación.
De esta forma, el NPES deja de ser un sistema de prompts y pasa a
convertirse en un sistema de especificaciones visuales.
4.10 Conclusiones del Capítulo
La arquitectura del NPES establece una separación clara entre tres niveles:
Nivel 1 — Especificación
Organiza toda la información de forma estructurada mediante bloques
independientes.
Nivel 2 — Compilación
Transforma automáticamente esa estructura en el formato óptimo para el
modelo de generación.
Nivel 3 — Ejecución
El modelo interpreta el prompt compilado y genera el resultado visual.
Esta separación elimina gran parte de la complejidad tradicional del Prompt
Engineering y convierte el proceso en un sistema modular, mantenible y
preparado para evolucionar con futuras generaciones de modelos.
CAPÍTULO 4 FINALIZADO
A partir del siguiente paso comenzaremos el Capítulo 5 · Ingeniería de
Bloques, que probablemente será el capítulo más importante y extenso de
todo el NPES, ya que definirá con precisión la función, responsabilidad,
dependencias y reglas de cada bloque que compone la arquitectura.
