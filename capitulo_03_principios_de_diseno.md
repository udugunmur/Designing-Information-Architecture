# Parte I: Fundamentos de la Arquitectura de Información

## Capítulo 3: Principios de diseño

¿Qué son los principios de diseño de **experiencia de usuario (UX)**? Los principios de diseño de UX son verdades fundamentales, leyes o premisas que encarnan el conocimiento colectivo de los investigadores y diseñadores de UX que nos han precedido. Se fundamentan en el estudio de las capacidades y conductas cognitivas y físicas de los seres humanos y constituyen la Estrella Polar para los diseñadores que sitúan las necesidades de los usuarios en el centro del diseño. Los principios de **diseño centrado en el usuario (UCD)** establecen los estándares y proporcionan una orientación de diseño ampliamente aplicable que sustenta directrices más específicas. Estos principios de diseño representan consideraciones esenciales que constituyen la base de todas las decisiones de diseño. Los diseñadores de UX y arquitectos de información eficaces siempre tienen presentes estos principios, especialmente al resolver problemas de diseño singulares o complejos.

Establecer qué principios deben aplicarse al resolver un problema de diseño concreto es un factor determinante para idear una solución eficaz. Al concebir un nuevo producto o conjunto de funcionalidades, determina qué principios de diseño son primordiales para asegurar su éxito. Estos principios definen las características clave del producto, y su identificación ayuda a alinear al equipo y a las partes interesadas (*stakeholders*) en torno a una visión compartida. Asimismo, proporcionan un estándar con respecto al cual medir el éxito.

En este capítulo, aprenderás principios de diseño especialmente útiles para la arquitectura de información, organizados en las siguientes categorías:

- **Diseñar para las capacidades humanas**: Principios que dan lugar a soluciones de diseño alineadas con las capacidades cognitivas y visuales de las personas.
- **Diseñar para la orientación y navegación espacial (*wayfinding*)**: Principios de creación de lugares (*placemaking*), orientación, navegación, etiquetado y búsqueda.

---

### Sección 1: Diseñar para las capacidades humanas

Los investigadores en interacción persona-ordenador (HCI) y ciencias cognitivas nos han enseñado mucho sobre las capacidades y limitaciones de las personas que utilizan software para consumir información.

Al diseñar una arquitectura de información para un espacio digital o una interfaz de usuario, debes considerar las capacidades fundamentales de las personas, en particular las cognitivas y visuales. A continuación se describen principios de aplicación general:

#### Accesibilidad
Los sistemas accesibles satisfacen las necesidades de personas con una amplia diversidad de capacidades físicas y cognitivas. En su libro *Universal Principles of Design*, William Lidwell, Kritina Holden y Jill Butler definen cuatro características de los diseños accesibles:

- **Perceptibilidad**: Cualquier usuario puede percibir la interfaz.
- **Operabilidad**: Cualquier usuario puede interactuar con la interfaz.
- **Simplicidad**: Cualquier usuario puede comprender y utilizar la interfaz.
- **Tolerancia al error (*Forgiveness*)**: Los usuarios se sienten seguros al explorar el espacio de información porque la mayoría de las interacciones son reversibles. [1]

Al diseñar cualquier espacio de información o interfaz de usuario, esfuérzate siempre por dar cabida a todo el espectro de capacidades humanas.

#### Consistencia
La consistencia en el uso, comportamiento, apariencia y disposición de los elementos dentro de un espacio de información digital o interfaz mejora notablemente su usabilidad y facilidad de aprendizaje (*learnability*). Cuando los elementos e interacciones similares son consistentes en toda la experiencia multicanal, las personas transfieren fácilmente sus conocimientos y habilidades de un contexto a otro.

*Universal Principles of Design* describe cuatro tipos de consistencia:

- **Consistencia estética o visual**: Coherencia en estilo y apariencia (color, tipografía) para reconocer contextos y componentes similares.
- **Consistencia funcional o conductual**: Coherencia en el funcionamiento y comportamiento para comunicar la finalidad de un elemento y transmitir significado.
- **Consistencia interna**: Coherencia estética y funcional dentro del propio sistema, lo que genera confianza.
- **Consistencia externa**: Coherencia con elementos externos o estándares de diseño comunes, aprovechando las expectativas forjadas en experiencias previas con otras interfaces. [2]

La consistencia en la organización del contenido a lo largo de un espacio de información facilita la localización de lo requerido, y el uso coherente de elementos de señalización agiliza la navegación.

#### Localizabilidad (*Findability*)
La localizabilidad es la característica esencial de todo espacio de información digital que garantiza que las personas puedan encontrar lo que necesitan. En *Ambient Findability*, Peter Morville la define como:

> «1. La cualidad de ser ubicable o navegable.  
> 2. El grado en que un objeto en particular es fácil de descubrir o localizar.  
> 3. El grado en que un sistema o entorno respalda la navegación y la recuperación de información.» [3]

Como señalan Peter Morville y Lou Rosenfeld en *Information Architecture for the World Wide Web*: *«La localizabilidad es un factor crítico de éxito para la usabilidad general. Si los usuarios no pueden encontrar lo que necesitan mediante una combinación de exploración, búsqueda y formulación de preguntas, el sitio fracasa... Los usuarios necesitan encontrar el contenido antes de poder usarlo: la localizabilidad precede a la usabilidad»*. [4]

Garantizar la localizabilidad requiere aplicar eficazmente todos los principios de diseño de *wayfinding* centrados en el usuario.

#### Metáforas
Las interfaces gráficas de usuario (GUI) recurren con frecuencia a metáforas del mundo real para resultar familiares y naturales, aumentando la comodidad del usuario. Emplear metáforas claras y concretas aprovecha los conocimientos previos que las personas tienen del mundo físico. Las animaciones y pistas sonoras pueden ayudar a comunicar la metáfora con nitidez. Es importante evitar extender una metáfora más allá de sus rasgos esenciales o volverla excesivamente literal. La metáfora del *wayfinding* es un pilar fundamental en la arquitectura de información.

#### Reconocimiento sobre recuerdo (*Recognition over recall*)
La capacidad de recordar información depende de la frecuencia y recencia con la que se ha evocado esa memoria en el pasado y de las pistas ambientales disponibles.

El uso de software no debería exigir una carga mnemotécnica excesiva. Las personas deben poder apoyarse en **reconocer** elementos visuales y textuales que ya han visto antes, en lugar de verse obligadas a **recordarlos** desde cero. Proporciona pistas contextuales que asistan la memoria durante la navegación y el consumo de información.

#### Reducción de la carga cognitiva
La carga cognitiva se refiere a la cantidad de memoria de trabajo a corto plazo empleada para razonar y tomar decisiones al realizar una tarea. Favorecer el reconocimiento sobre el recuerdo en interfaces de manipulación directa reduce la carga cognitiva, mejora el rendimiento y previene errores.

Para minimizar la carga cognitiva:
- Haz muy visibles las opciones de navegación disponibles.
- Elimina elementos e información innecesarios de la página o interfaz.
- Fragmenta el contenido en bloques lógicos (*chunking*) para facilitar su asimilación.

#### Simplicidad
Una interfaz o espacio digital debe ser fácil de aprender y de usar. Las personas deben descubrir con facilidad todas las funciones y encontrar la información necesaria. Un diseño simple y coherente incluye únicamente los elementos esenciales que satisfacen las necesidades del usuario.

Lograr la simplicidad exige concentrarse en las necesidades de los usuarios y resistir las presiones comerciales para agregar funciones superfluas o elementos llamativos distractores. Como afirman Sarah Horton y Whitney Quesenbery en *A Web for Everyone*: *«La simplicidad puede ser un gran diferenciador cuando los elementos importantes se destacan...»*. [5]

Una técnica fundamental para gestionar la complejidad y ganar simplicidad es la **divulgación progresiva** (*progressive disclosure*): agrupar lógicamente la información o funcionalidad, ocultar lo que no se requiere de inmediato y permitir que el usuario lo revele a demanda.

#### Control del usuario
Los usuarios deben tener la facultad de iniciar y controlar las interacciones, y los sistemas de software deben responder a ellos. Dar el control a los usuarios los mantiene comprometidos y facilita el aprendizaje. Ofréceles las funciones necesarias y amplia libertad de acción para decidir qué hacer y cuándo.

El sistema no debe ser sobreprotector ni imponer restricciones innecesarias. Aunque un asistente (*wizard*) resulta útil para guiar en procesos complejos, siempre deben existir mecanismos análogos para la acción independiente a medida que los usuarios adquieren experiencia.

Las excepciones donde el sistema debe tomar la iniciativa son:
- Emitir notificaciones solicitadas o alertas urgentes de acción requerida.
- Advertir sobre errores destructivos irreversibles, solicitando confirmación explícita sin arrebatar el control final al usuario.

---

### Sección 2: Diseñar espacios digitales para la orientación y navegación (*Wayfinding*)

Los arquitectos de información han adaptado muchos principios de diseño de la disciplina madura del *wayfinding* (diseño de señalización y orientación para entornos construidos) para describir las dinámicas de búsqueda de información, navegación y orientación dentro de espacios de información digital. [6]

¿Qué es el *wayfinding*? Las personas se orientan en espacios digitales y buscan la información requerida tomando una serie de decisiones interrelacionadas basadas en preferencias personales, factores del entorno y disponibilidad de información:
1. **Decisión inicial**: Iniciar la actividad de búsqueda para encontrar un dato o categoría de información.
2. **Decisión estratégica**: Elegir dónde buscar y qué tácticas y comportamientos emplear.
3. **Decisión de ruta**: Determinar qué camino seguir evaluando pistas de señalización y la utilidad de la información encontrada. [7]

#### Etapas del *wayfinding* digital
La siguiente tabla describe las tres etapas del recorrido de *wayfinding* en un espacio de información digital:

| Etapa de *wayfinding* | Información de *wayfinding* requerida | Interacción del usuario |
| :--- | :--- | :--- |
| **Acceder a un espacio de información digital** | Una dirección URL (obtenida de otros medios) o un hipervínculo. | Escribir la URL en el navegador; hacer clic en un marcador; o hacer clic en un enlace proveniente de un buscador, otro sitio web, correo electrónico, mensaje de texto o publicación en redes sociales. |
| **Navegar por un espacio de información digital** | Enlaces de navegación como postes de señalización en puntos de decisión; o enlaces en un mapa de sitio o directorio. | El usuario puede seguir una ruta directa o una ruta exploratoria con múltiples bifurcaciones según la complejidad del espacio y su estrategia de búsqueda. |
| **Identificar información útil** | Elementos distintivos como el logotipo institucional, títulos de página, encabezados de sección y contenido visual/textual. | Al llegar a una página, el usuario escanea y examina el contenido para validar y extraer la información de interés. [8] |

*Tabla 3.1: Información y etapas del wayfinding digital.*

#### Retrospectiva sobre el *wayfinding* en espacios físicos
En su libro *The Image of the City*, el reconocido urbanista **Kevin Lynch** acuñó el término *wayfinding* para describir el «uso y organización coherente de pistas sensoriales definidas del entorno externo» al desplazarse por espacios físicos. [9]

Romedi Passini y sus colaboradores formulan una definición integral:
> «El *wayfinding* es la capacidad de alcanzar los destinos deseados en el entorno natural y construido. Concebido en términos de resolución de problemas espaciales, se compone de tres procesos interrelacionados:
> 1. Toma de decisiones y formulación de un plan de acción.
> 2. Ejecución de decisiones: transformar el plan en acciones y comportamientos en el lugar y momento adecuados.
> 3. Recopilación y procesamiento de información para sustentar los dos procesos anteriores.» [10]

En 1948, el psicólogo Edward C. Tolman planteó la hipótesis de que las personas se orientan construyendo un modelo espacial mental del entorno, para lo cual acuñó el término **mapa cognitivo** (*cognitive map*). [11] Investigaciones posteriores han replanteado esto mediante el **control por estímulos**: las personas responden al entorno apoyándose en el reconocimiento visual directo más que en memorizar un mapa abstracto.

Roger M. Downs y David Stea definen el mapeo cognitivo como:
> «Un proceso compuesto por transformaciones psicológicas mediante las cuales un individuo adquiere, codifica, almacena, recuerda y descodifica información sobre las ubicaciones y atributos relativos de los fenómenos en su entorno espacial cotidiano.» [13]

Como explica Andrew Hinton en *Understanding Context*: *«El individuo que se orienta utiliza el propio entorno para el reconocimiento más que para el recuerdo, atendiendo a la mínima información necesaria. El entorno mismo sirve como un mapa externo de pistas físicas y semánticas... El entorno es el mapa, por lo que no es necesario construir un mapa mental completo en la cabeza»*. [14]

---

### Principios de diseño para *wayfinding*

A continuación se presentan los principios de diseño de *wayfinding* aplicados a espacios digitales (sitios web, intranets, aplicaciones ricas en información):

#### 1. Principios de creación de lugares (*Placemaking*)
Las personas forjan relaciones duraderas con espacios de información que transmiten un claro sentido de pertenencia y confiabilidad. Como afirma Jorge Arango en *Living in Information*: *«Concebir el diseño de software como una actividad de creación de lugares resulta en sistemas que satisfacen mejor nuestras necesidades a largo plazo»*. [18]

- **Dar a cada espacio una identidad visual única**:
  - Mostrar prominentemente el logotipo de la organización como hito global del espacio.
  - Mantener elementos estructurales comunes (cabeceras, barras de navegación, pies de página) en todas las pantallas.
  - Usar una paleta de colores coherente con la identidad de marca.
- **Distinguir visualmente las distintas secciones de un espacio a gran escala**:
  - Priorizar en la maquetación elementos que enfaticen el propósito propio de la sección.
  - Emplear códigos de color distintivos por sección (considerando opciones accesibles para personas con daltonismo).
  - Mostrar de forma destacada el título de la sección en todas sus páginas para confirmar la ubicación.

#### 2. Principios de orientación
Para navegar con éxito, los usuarios deben orientarse y reconocer de inmediato su posición actual:

- **Hacer evidente el propósito del espacio de información**: Que el visitante determine al instante si se encuentra en el lugar idóneo mediante enlaces primarios y secundarios descriptivos y contenido introductorio claro en la página de inicio.
- **Proporcionar vistas previas (*previews*) del contenido**: Mostrar resúmenes, fragmentos y titulares significativos en las páginas principales que inviten a explorar secciones profundas.
- **Crear contexto para asegurar la navegabilidad**: Proporcionar cabeceras, títulos y barras de navegación coherentes para que el usuario resuelva sus necesidades de navegación por la ruta más directa. [20]
- **Establecer puntos de referencia (*landmarks*) visualmente destacados y memorables**:
  - *Hitos globales*: Cabeceras, logotipos, menús principales y pies de página.
  - *Hitos locales*: Enlaces activos resaltados en la barra de navegación y títulos de página claros.
  - *Hitos ARIA*: Uso de atributos de accesibilidad en HTML para que los lectores de pantalla reconozcan zonas clave (`header`, `nav`, `main`, `footer`). [22]

#### 3. Principios de navegación
La navegabilidad depende de la utilidad y usabilidad de los sistemas de desplazamiento:

- **Proporcionar las opciones de navegación adecuadas en cada punto de decisión**: Etiquetas que indiquen con precisión el destino. Evitar sobrecargar la navegación global derivando enlaces secundarios a menús laterales o enlaces contextuales integrados en el cuerpo del texto.
- **Evitar presentar demasiadas opciones simultáneamente**: Mantener un equilibrio entre amplitud y profundidad aplicando **divulgación progresiva** (menús desplegables o niveles secundarios jerárquicos). En recorridos guiados (*tours*) o asistentes (*wizards*), limitar opciones para canalizar el flujo secuencial sin confusión.
- **Simplificar los sistemas de navegación agrupando enlaces relacionados**: Establecer categorías y relaciones lógicas para que el usuario evalúe o descarte bloques temáticos enteros de un vistazo.
- **Asegurar que cada enlace sea claramente distinguible de los demás**: Utilizar términos diferenciados, evitando comenzar varios enlaces consecutivos con la misma palabra.
- **Garantizar que la información de orientación sea clara y coherente**: Mantener la coherencia del significado a lo largo de todo el espacio digital y en las diversas rutas que conducen a un mismo destino. [23]
- **Considerar ofrecer una visión general del espacio**: Proporcionar mapas de sitio, directorios, índices temáticos o **migas de pan** (*breadcrumbs*):
  - *Migas de pan de ubicación*: Muestran la jerarquía de la página actual en la estructura general (altamente recomendadas por NN/g). [29, 30]
  - *Migas de pan de ruta*: Reflejan el historial de navegación seguido por el usuario.
  - *Migas de pan de atributos*: Muestran facetas y filtros aplicados (comunes en comercio electrónico). [25]

#### 4. Principios de etiquetado
Las etiquetas actúan como los postes de señalización del espacio digital:

- **Crear etiquetas de enlace claras y fáciles de diferenciar**: Usar palabras precisas y textos únicos que eviten pulsaciones erróneas.
- **Crear etiquetas que comuniquen con claridad qué información hay en el destino**: Transmitir un fuerte rastro de información (*information scent*).
- **Identificar claramente las páginas de destino**: Que el título de la página de llegada coincida conceptual y lingüísticamente con la etiqueta del enlace que la originó.
- **Utilizar terminología familiar en todas las etiquetas**: Usar el vocabulario propio de la audiencia objetivo y prescindir de jerga corporativa opaca.
- **Crear sistemas de etiquetado coherentes**: Mantener uniformidad sintáctica, estilística, tipográfica y de especificidad en todas las categorías.

#### 5. Principios de búsqueda
La búsqueda es el complemento imprescindible de la navegación en espacios extensos:

- **Proporcionar búsqueda accesible**: Diseñar mecanismos de búsqueda optimizados para personas con discapacidad para quienes la navegación por menús resulta lenta o compleja. [31]
- **Ubicar el cuadro de búsqueda en un lugar consistente**: Mantenerlo visible en la misma posición en todas las páginas.
- **Adaptar el diseño del sistema de búsqueda a su contexto**: Desde cajas simples hasta sistemas de búsqueda facetada avanzada.
- **Verificar la ortografía en las consultas**: Evitar páginas vacías mediante correctores automáticos o sugerencias de «¿Quiso decir...?».
- **Ignorar información irrelevante**: Omitir diferencias entre mayúsculas y minúsculas, caracteres de puntuación y palabras vacías (*stop words*).
- **Facilitar la modificación de la consulta**: Conservar el texto consultado en la barra de búsqueda en la página de resultados.
- **Mostrar los mejores resultados primero**: Ordenar por estricta relevancia para satisfacer las necesidades del usuario que se conforma con los primeros hallazgos (*satisficing*).
- **Mostrar la cantidad de resultados devueltos**: Orientar al usuario sobre la necesidad de ampliar o acotar su búsqueda.
- **Ofrecer soluciones cuando no haya resultados**: Explicar la situación amablemente, ofrecer sugerencias para ampliar la consulta y permitir la edición inmediata.
- **Asegurar que los resultados proporcionen suficiente rastro de información**: Incluir títulos claros como enlaces, fragmentos descriptivos (*snippets*), fechas/autores cuando corresponda y resaltar los términos coincidentes.

---

### Referencia rápida: Principios de diseño para *Wayfinding*

#### Principios de creación de lugares (*Placemaking*)
- Dar a cada espacio de información digital una identidad visual única que lo distinga de los demás.
- Distinguir visualmente las diversas secciones de un espacio de gran escala.

#### Principios de orientación
- Clarificar el propósito del espacio de información para determinar si es el lugar correcto.
- Proporcionar vistas previas de contenido relevante.
- Crear contexto para asegurar un espacio navegable.
- Establecer puntos de referencia visuales y memorables (hitos globales, locales y ARIA).

#### Principios de navegación
- Proporcionar las opciones de navegación adecuadas en cada punto de decisión.
- Evitar abrumar al usuario con demasiadas opciones simultáneas.
- Garantizar coherencia y claridad en la señalización en todo el espacio.
- Simplificar agrupando enlaces estrechamente relacionados.
- Asegurar que los enlaces de un grupo sean claramente distinguibles.
- Ofrecer visiones generales complementarias (mapas de sitio, migas de pan).

#### Principios de etiquetado
- Diseñar etiquetas diferenciadas y claras.
- Indicar con precisión el contenido del destino.
- Alinear el título de la página de llegada con la etiqueta de origen.
- Utilizar el lenguaje y terminología de los usuarios.
- Mantener coherencia en todo el sistema de etiquetas.

#### Principios de búsqueda
- Respaldar la búsqueda como vía prioritaria para usuarios con discapacidad.
- Posicionar el cuadro de búsqueda en una ubicación constante.
- Adaptar la sofisticación del motor al dominio de información.
- Comprobar ortografía y tolerar errores tipográficos.
- Ignorar mayúsculas, puntuación y términos no distintivos.
- Permitir ajustar y reformular consultas con facilidad.
- Priorizar los resultados de mayor relevancia en las primeras posiciones.
- Informar sobre el número total de coincidencias.
- Gestionar constructivamente los escenarios sin resultados.
- Proporcionar suficiente rastro semántico en cada resultado mostrado.

---

### Sección 3: Resumen

Todo arquitecto de información debe contar con una base sólida en principios de diseño de UX, los cuales se apoyan en la comprensión de las capacidades humanas. Asimilar estos principios te enseña a pensar como un diseñador y proporciona un fundamento riguroso para cada decisión técnica y estética.

En este capítulo has conocido principios que potencian las capacidades humanas en el marco del diseño centrado en el usuario (UCD), así como directrices de *wayfinding* que articulan la creación de lugares, orientación, navegación, etiquetado y búsqueda en entornos digitales.

En el **Capítulo 4, Patrones estructurales y esquemas de organización**, aprenderás sobre los patrones de estructura y modelos organizativos más comunes y eficaces para dar forma a la arquitectura de información.

---

### Sección 4: Referencias

Para facilitar el acceso a los enlaces y referencias bibliográficas de este capítulo, se encuentran disponibles en la web en:
[https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter03](https://github.com/PacktPublishing/Designing-Information-Architecture/tree/main/Chapter03)

---

### Sección 5: Lecturas complementarias

#### Libros
- Apple. *iOS Human Interface Guidelines*. Apple, Inc., 2011. [[PDF](https://tableless.github.io/exemplos/pdf/guidelines-interface-mobiles/MobileHIG.pdf)]
- Apple Computer. *Apple Human Interface Guidelines*. Apple Computer, 2005. [[PDF](https://tableless.github.io/exemplos/pdf/guidelines-interface-mobiles/MobileHIG.pdf)]
- Apple Computer. *Macintosh Human Interface Guidelines*. Apple Computer, 1995. [[PDF](http://interface.free.fr/Archives/Apple_HIGuidelines.pdf)]
- Apple Computer. *Apple Human Interface Guidelines: The Apple Desktop Interface*. Addison-Wesley, 1987.
- Kevin Lynch. *The Image of the City*. Cambridge, MA: The M.I.T. Press, 1960.
- Microsoft. *Microsoft Windows User Experience*. Redmond, WA: Microsoft Press, 1999.
- NeXT Publications. *NeXTSTEP User Interface Guidelines*, Release 3. Addison-Wesley, 1993.
- Romedi Passini. *Wayfinding in Architecture*. Nueva York: John Wiley & Sons, Inc., 1984.
- Romedi Passini. *Wayfinding: People, Signs and Architecture*. Nueva York: McGraw-Hill, 1992.
- Sarah Horton y Whitney Quesenbery. *A Web for Everyone: Designing Accessible User Experiences*. Brooklyn, NY: Rosenfeld Media, 2013.
- Sun Microsystems. *Java Look and Feel Design Guidelines* (2ª ed.). Addison-Wesley Professional, 2001.
- William Lidwell, Kritina Holden y Jill Butler. *Universal Principles of Design*. Beverly, MA: Rockport Publishers, Inc., 2003.

#### Artículos y publicaciones
- Apple. «iOS / macOS / tvOS / watchOS Design Themes». Apple, Inc.
- Google. «People + AI Guidebook». [[Enlace](https://pair.withgoogle.com/guidebook/)]
- Google. «Principles of Mobile App Design: Engage Users and Drive Conversions». (PDF) Google, 2016. [[PDF](https://www.thinkwithgoogle.com/_qs/documents/23/principles-of-mobile-app-design-engage-users-and-drive-conversions.pdf)]
- Google. «Principles of Mobile Site Design: Delight Users and Drive Conversions». (PDF) Google, 2014. [[PDF](https://www.thinkwithgoogle.com/_qs/documents/538/multi-screen-moblie-whitepaper_research-studies.pdf)]
- Interaction Design Foundation. «Design Principles». [[Enlace](https://www.interaction-design.org/literature/topics/design-principles)]
- Microsoft. «Our Inclusive Design Principles». [[Enlace](https://www.microsoft.com/design/inclusive/)]
- Pabini Gabriel-Petit. Artículos sobre teoría del color, pantallas digitales y accesibilidad en daltonismo. *UXmatters*, 2006-2007.
- W3C. «Accessibility Principles» y «Web Content Accessibility Guidelines (WCAG) 2.0». W3C. [[Enlace](https://www.w3.org/WAI/GL/WCAG20/)]
