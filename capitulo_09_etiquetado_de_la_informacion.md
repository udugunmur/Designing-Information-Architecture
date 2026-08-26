# Parte III: Diseño de arquitecturas de información para espacios digitales

## Capítulo 9: Etiquetado de la información

> «El contenido, los usuarios y el contexto afectan a todos los aspectos de una arquitectura de información, y esto es especialmente cierto en el caso de las etiquetas».  
> — **Peter Morville y Louis Rosenfeld** [1]

Las etiquetas identifican los diversos elementos de la interfaz de usuario (UI) de un espacio o producto de información digital. Al diseñar la arquitectura de información de un espacio digital, las etiquetas más críticas son aquellas que describen su estructura organizativa —especialmente los rótulos de sus sistemas de navegación global y local—, así como aquellas que identifican y confieren estructura a sus páginas.

Para garantizar la localizabilidad (*findability*) de la información, las etiquetas de los enlaces de navegación deben describir con precisión y concisión su destino, proporcionando un buen **rastro de información (*information scent*)**. Para resultar significativas, las etiquetas deben adoptar el lenguaje natural que los usuarios emplean al referirse a conceptos familiares.

Cuando sea indispensable introducir conceptos nuevos o terminología técnica que pueda resultar confusa, se deben crear etiquetas claras y memorables, educando a los usuarios mediante explicaciones aclaratorias y manteniendo una consistencia terminológica absoluta en todo el entorno digital para favorecer su aprendizaje. [2]

En este capítulo abordaremos los siguientes temas clave:
- Diseño de sistemas de etiquetado eficaces
- Atributos esenciales de las etiquetas de alto impacto
- Tipología de etiquetas en entornos digitales
- Optimización de direcciones web (URLs) y títulos de navegador
- Etiquetas icónicas frente a etiquetas textuales
- Retos en la traducción y localización de etiquetas
- Métodos para el descubrimiento y la definición de etiquetas óptimas
- Diseño de tablas de etiquetado para navegación y páginas
- Pruebas y validación de etiquetas con usuarios

---

### Sección 1: Diseño de sistemas de etiquetado eficaces

Las etiquetas deben formar parte de un **sistema de etiquetado** planificado y aplicado sistemáticamente en todo el espacio o producto de información. Un sistema de etiquetado eficaz abarca toda la amplitud y profundidad de la arquitectura de información, reflejando el alcance total del contenido sin lagunas ni solapamientos conceptuales.

Los sistemas de etiquetado deben evolucionar continuamente a medida que se añade nuevo contenido, se retira información obsoleta o se detectan problemas de localizabilidad en las pruebas de usabilidad o en los registros de búsqueda interna (*search logs*). [3, 4]

#### Delimitación del alcance (*Narrowing scope*)
Establecer un alcance bien delimitado reduce drásticamente la ambigüedad de las etiquetas a través de tres dimensiones:

1. **Alcance del contexto de negocio**: Cada sector posee conceptos y jergas características. La estrategia de negocio define quién usará el espacio, bajo qué circunstancias y con qué propósito, determinando el marco terminológico.
2. **Alcance de la audiencia**: Una audiencia homogénea compartirá modelos mentales y facilitará la interpretación unívoca de las etiquetas. Si el espacio atiende a públicos heterogéneos (por ejemplo, público general y profesionales especializados), es necesario diseñar subsistemas de etiquetado específicos para cada segmento.
3. **Alcance del contenido**: Limitar el contenido a materias específicas facilita que los usuarios interpreten el lenguaje dentro de su contexto temático natural. Para espacios multidisciplinares, se deben definir secciones claramente acotadas con sistemas de etiquetado adaptados a cada área. [5]

---

### Sección 2: Atributos de las etiquetas eficaces

> «Una buena etiqueta es tan obvia que... no te hace dudar (y nunca te hace pensar)».  
> — **Christina Wodtke** [6]

Una rotulación ambigua genera confusión, frustración, pérdida de confianza o abandono hacia la competencia. Las etiquetas eficaces deben reunir los siguientes atributos de calidad: [7, 8]

#### 1. Accesibles (*Accessible*)

> «El poder de la Web está en su universalidad. El acceso para todos, independientemente de la discapacidad, es un aspecto esencial».  
> — **Tim Berners-Lee** [9]

- **Tipografía y contraste**: Tamaños de fuente legibles y alto contraste tonal entre texto y fondo (evitar texto gris claro sobre fondo blanco).
- **Orientación espacial (*Wayfinding*)**: Jerarquía lógica, títulos de página inequívocos, encabezados estructurados y puntos de referencia o roles **ARIA** (*landmarks*) para tecnologías de asistencia.
- **Lectores de pantalla y síntesis de voz**: El software de voz intenta pronunciar acrónimos como palabras completas; se deben emplear etiquetas semánticas para desglosarlos:
```html
<abbr title="California">CA</abbr>
```
- **Estándares internacionales**: Cumplimiento de las pautas **WCAG 2.0 / 2.1 / 2.2 / 3.0**, **WAI-ARIA** y la guía **ARIA Authoring Practices Guide (APG)** bajo sus cuatro principios fundamentales:
  - *Perceptible*: Contenido visible, audible o táctil (braille); textos alternativos en imágenes/iconos y subtítulos en medios audiovisuales.
  - *Operable*: Navegación completa mediante teclado o voz; controles de pausa en carruseles; eliminación de parpadeos que provoquen convulsiones.
  - *Comprensible*: Lenguaje claro, lectura escaneable, ubicación consistente de controles y mecanismos de prevención y reversión de errores (*undo*).
  - *Robusto*: Compatibilidad con diversos navegadores, dispositivos y tecnologías de asistencia presentes y futuras. [10-16]

#### 2. Precisas (*Accurate*)
Uso de términos técnicamente correctos para cada concepto. El uso consistente de la terminología adecuada educa a los usuarios y optimiza sus consultas de búsqueda. [17]

#### 3. Apropiadas para la audiencia (*Appropriate for the audience*)
Alineación del vocabulario y el tono de voz con el nivel formativo y las expectativas de los usuarios objetivo (lenguaje cercano y cotidiano para el público general; terminología técnica y acrónimos para especialistas). [18, 19]

#### 4. Claras (*Clear*)
Evitar la jerga corporativa, el humor críptico o los juegos de palabras ingeniosos que desorientan al usuario o dificultan la comprensión a audiencias internacionales. El rótulo del enlace debe anticipar con total claridad el contenido de la página de destino. [20, 21]

#### 5. Concisas (*Concise*)
Máxima economía léxica para agilizar el escaneo visual y optimizar el espacio en pantalla. Se debe buscar un equilibrio: ni palabras de más ni palabras de menos. Los pronombres personales deben reservarse para casos donde aporten claridad diferenciadora (*Nuestro/Nosotros* para la organización; *Tu/Tus* para el usuario). [22-25]

#### 6. Consistentes (*Consistent*)
- *Consistencia en el uso*: Mantenimiento estricto de las formas ortográficas, puntuación y mayúsculas/minúsculas de los términos preferidos.
- *Consistencia en el sistema*: Uniformidad visual (fuentes, tamaños, colores, espaciado) y sintáctica (uso homogéneo de sustantivos, verbos o preguntas). Uso de **mayúsculas tipo título (*Title Case*)** en enlaces de navegación, botones y títulos, o **mayúsculas tipo frase (*Sentence Case*)** en subtítulos.
- *Consistencia entre sistemas*: Empleo de rótulos universales consolidados en el sector:
  - *Inicio / Home*
  - *Sobre nosotros / About Us*
  - *Productos / Products*
  - *Servicios / Services*
  - *Prensa / Noticias / News & Events*
  - *Publicaciones / Publications*
  - *Recursos / Resources*
  - *Perspectivas / Insights*
  - *Soporte / Ayuda / Support*
  - *Empleo / Únete / Careers*
  - *Contacto / Contact Us*
  - *Tu cuenta / Your Account*
  - *Búsqueda / Search*
  - *Mapa del sitio / Site Map* [26-30]

#### 7. Diferenciadas (*Differentiated*)

> «Mismo nombre, misma cosa; palabra diferente, cosa diferente».  
> — **Caroline Jarrett** [31]

Cada etiqueta de un grupo debe ser conceptualmente exclusiva y distinguible de las demás. Se debe evitar la repetición del mismo inicio léxico en listados de enlaces (por ejemplo, evitar anteponer «Cómo...» a cada enlace de una lista y trasladar dicho patrón al encabezado principal). [32, 33]

#### 8. Inclusivas (*Inclusive*)
Lenguaje accesible que prescinda de modismos, dobles sentidos o jerga que excluya a hablantes no nativos o personas en situaciones de vulnerabilidad, estrés o sobrecarga cognitiva. [34, 35]

#### 9. Legibles (*Legible*)
- **Fuentes sans-serif** para enlaces, botones y tamaños pequeños en pantalla; reservar fuentes con serifa para títulos principales de gran tamaño.
- **Evitar pesos ultrafinos** (*light weights*) que pierden definición en pantallas digitales.
- **Longitud de línea moderada** para reducir los saltos sacádicos del ojo y facilitar el seguimiento visual.
- **Interlineado adecuado (*leading*)** y alineación a la izquierda (evitar texto centrado o justificado en enlaces y listas).
- **Contraste de color riguroso** sobre fondos lisos y sólidos (evitar fondos con patrones o imágenes complejas tras el texto).
- **Evitar el uso excesivo de mayúsculas sostenidas (*ALL CAPS*)**, ya que reducen la velocidad de lectura en un 15 % y consumen un 30 % más de espacio al eliminar los rasgos ascendentes y descendentes de las letras minúsculas.
- **Minimizar las cursivas** y reservar el **subrayado exclusivamente para hipervínculos clicables**. [36-38]

#### 10. Paralelas (*Parallel*)
Estructura gramatical uniforme en cada conjunto de etiquetas (por ejemplo, todos sustantivos: *Facturación, Perfil, Configuración*; o todos verbos en imperativo: *Descargar, Actualizar, Pagar*). [39]

#### 11. Persuasivas (*Persuasive*)
Etiquetas de llamada a la acción (**Call to Action - CTA**) formuladas en modo imperativo o invitaciones activas (*Regístrate ahora, Suscríbete, Únete a nosotros*), orientadas a la conversión. [40]

#### 12. Comprensibles (*Readable*)

> «La gente lee de manera diferente en la Web. [...] Los usuarios deambulan de página en página recopilando fragmentos destacados de información de diversas fuentes. Necesitan poder determinar rápidamente el contenido de una página, obtener la información que buscan y continuar».  
> — **Patrick J. Lynch y Sarah Horton** [41]

Estructuración de textos escaneables mediante vocabulario sencillo y cotidiano que maximice la velocidad de asimilación léxica.

#### 13. Específicas (*Specific*)
Nivel de granularidad homogéneo y representativo. Se deben evitar etiquetas ambiguas o cajones de sastre como *Varios*, *Otros* o *Miscelánea*. [42]

#### 14. Centradas en tareas (*Task Focused*)
Vocabulario orientado a las metas y acciones reales del usuario, no a la arquitectura tecnológica interna o la estructura departamental de la organización. [43]

---

### Sección 3: Tipos de etiquetas

> «Desde la perspectiva del usuario, [...] las etiquetas de navegación son el contenido, la funcionalidad y la estructura [del espacio de información]. Si la navegación tiene un papel narrativo..., las etiquetas son las palabras que cuentan la historia».  
> — **Jim Kalbach** [44]

#### 1. Etiquetas para sistemas de navegación
Hipervínculos ubicados en barras de navegación, menús desplegables, megamenús, menús móviles (hamburguesa), pies de página, mapas del sitio e índices temáticos de la A a la Z. Los enlaces que conducen a la página de inicio y a las secciones principales constituyen las etiquetas más críticas de todo el sistema. [45, 46]

#### 2. Etiquetas para términos de indización
Palabras clave, categorías y etiquetas (*tags*) asignadas mediante el CMS para clasificar páginas o módulos reutilizables, alimentando la navegación temática y optimizando la recuperación en motores de búsqueda internos y externos. [47]

#### 3. Etiquetas para categorías de contenido o productos
Directorios y taxonomías jerárquicas que articulan catálogos y repositorios documentales, permitiendo el filtrado y la navegación exploratoria. [48, 49]

#### 4. Etiquetas para controles de filtrado
Rótulos que identifican casillas de verificación (*checkboxes*), selectores de opción (*radio buttons*), menús desplegables y controles deslizantes de rango (*sliders*), agrupados en facetas colapsables comprensibles. [50]

#### 5. Etiquetas para hipervínculos o botones contextuales
Enlaces insertados en el cuerpo del texto. Se distinguen dos modalidades:
- *Enlaces de acción complementaria*: Botones breves como *Leer más* o *Ver detalles*, válidos cuando el contexto del bloque circundante es claro.
- *Enlaces de referencia*: Enlaces que deben reproducir fielmente el **título real de la página de destino** para proporcionar un contexto inequívoco. [51]

#### 6. Etiquetas para agrupaciones de información adicional
Rótulos de mecanismos de divulgación progresiva (*progressive disclosure*) como pestañas (*tabs*), acordeones, tarjetas y paneles superpuestos.

#### 7. Etiquetas para estructurar el contenido
- **Títulos de página**: Elemento estático primordial situado en la cabecera del contenido principal para confirmar la llegada tras hacer clic en un enlace.
- **Subtítulos**: Jerarquía tipográfica (`<h2>`, `<h3>`, `<h4>`) que divide el contenido en bloques lógicos escaneables.
- **Prevención de redundancia en rutas de migas de pan (*Breadcrumbs*)**:
  - *Incorrecto (redundante)*:  
    `Artículos para mascotas › Gatos › Muebles › Camas`  
    `Camas`
  - *Correcto (integrado)*:  
    `Artículos para mascotas › Gatos › Muebles ›`  
    `Camas` [52-54]

---

### Sección 4: Facilitación de la navegación y búsqueda en la Web

#### Construcción de direcciones web óptimas (URLs)
- **Persistencia de enlaces**: Las URLs deben ser estables en el tiempo; si un recurso cambia de ubicación o se elimina, es obligatorio configurar redirecciones permanentes (301) o temporales hacia páginas equivalentes.
- **Legibilidad humana**: URLs concisas, escritas íntegramente en minúsculas, usando palabras descriptivas separadas por guiones medios (`-`) y reflejando la estructura de directorios del sitio.
- **Evitar caracteres ambiguos**: Evitar el uso simultáneo del número cero (`0`) y la letra `O` mayúscula en identificadores clave.
- **Navegabilidad manual**: Estructurar la URL para permitir que usuarios avanzados recorten segmentos de la dirección y accedan a niveles superiores de la jerarquía. [55, 56]

#### Selección de títulos de navegador eficaces (`<title>`)
Etiqueta clave mostrada en las pestañas del navegador, marcadores guardados y como titular de enlace en las páginas de resultados de los motores de búsqueda (SERP). Debe describir el contenido con máxima precisión para captar tráfico cualificado. [57]

---

### Sección 5: Creación de etiquetas icónicas frente a textuales

Los iconos poseen un vocabulario mucho más limitado y ambiguo que el texto. Su uso autónomo debe restringirse a conceptos físicos universales o aplicaciones dirigidas a la infancia temprana; en interfaces generales, **los iconos deben combinarse siempre con etiquetas textuales complementarias**.

*Figura 9.1: Ejemplo de navegación con iconos y texto en Booking.com.* [58]

---

### Sección 6: Traducción y localización de etiquetas textuales

- **Expansión léxica**: La traducción a otros idiomas puede incrementar la longitud del texto hasta en un 50 %, exigiendo plantillas flexibles.
- **Palabras compuestas**: En idiomas como el alemán, la unión de vocablos genera términos largos sin espacios intermedios que comprometen la maquetación.
- **Estructura gramatical y género**: Diferencias de concordancia y orden sintáctico obligan a evitar fórmulas textuales rígidas que no admitan traducción directa. [59]

---

### Sección 7: Descubrimiento y definición de etiquetas óptimas

> «Para la arquitectura de información, las etiquetas son fundamentales. Son los ingredientes que utilizamos para las categorías y los esquemas de clasificación. [...] La definición intencionada de cada componente y conexión dentro de un [...] sistema u organización requiere el uso de etiquetas».  
> — **Andrew Hinton** [65]

#### Fuentes para el descubrimiento de términos candidatos:
1. **Análisis del contenido existente**: Extracción de palabras clave de títulos, subtítulos y resúmenes.
2. **Evaluación del sistema de etiquetado previo**: Conservar lo que funciona y corregir incoherencias.
3. **Análisis competitivo**: Identificación de convenciones y patrones consolidados en el sector.
4. **Investigación de usuarios**: Pruebas de *card sorting* abierto y ejercicios de listado libre (*free-listing*).
5. **Tesauros y vocabularios de dominio**: Uso de normas y clasificaciones estándar del sector.
6. **Entrevistas con expertos temáticos (SMEs)** y personal de soporte al cliente.
7. **Etiquetado colaborativo con autores de contenido**: Asignación de categorías guiada por vocabularios controlados en el CMS.
8. **Analítica de registros de búsqueda interna (*Search Logs*)**: Identificación de los términos reales tecleados por los usuarios.
9. **Comparativa en motores de búsqueda web**: Comprobación de tendencias y frecuencias de búsqueda global. [60-64]

#### Definición y normalización de etiquetas:
- Consolidar términos en un listado unificado y seleccionar los **términos preferidos** (*Preferred Terms*).
- Identificar **términos variantes** (*Variant Terms*), sinónimos y erratas frecuentes para desaconsejar su uso editorial y enrutarlos internamente.
- Detectar vacíos conceptuales y definir categorías esenciales en el CMS sin sobrecargar la taxonomía.
- Resolver inconsistencias históricas mediante auditorías periódicas. [66]

#### Matriz de etiquetado para navegación y páginas:
Para documentar el sistema de navegación se recomienda construir una matriz con la siguiente estructura:

| Etiqueta del enlace (*Link Label*) | Etiqueta de destino (*Destination Label*) | Tipo de etiqueta de destino (*Label Type*) |
| :--- | :--- | :--- |
| **Navegación primaria** / Inicio | Portal de Bienvenida | Título de página |
| **Navegación secundaria** / Servicios | Catálogo de Soluciones Corporativas | Título de página |
| **Navegación contextual** / Más información | Especificaciones Técnicas del Producto | Encabezado de sección (`<h2>`) |

*Tabla 9.1: Estructura de la matriz de correspondencias de etiquetado.* [67]

---

### Sección 8: Evaluación y prueba de etiquetas con usuarios

La validación empírica garantiza que las etiquetas transmitan el rastro de información adecuado antes del lanzamiento:

- **Pruebas de usabilidad**: Pedir a los usuarios que anticipen el contenido de un enlace antes de pulsarlo.
- **Técnicas de *Card Sorting***: Métodos abiertos, cerrados o Delphi modificados para evaluar la correspondencia entre contenidos y rótulos categóricos.
- **Ejercicios de listado libre (*Free-listing*)**: Exploración del vocabulario espontáneo y la prominencia cognitiva de los conceptos del dominio. [68]

---

### Sección 9: Resumen

En este capítulo has aprendido las claves para diseñar sistemas de rotulación y etiquetado eficaces:
- La delimitación del **alcance** (contexto de negocio, audiencia y contenido).
- Los **14 atributos de las etiquetas de calidad** (accesibles, precisas, apropiadas, claras, concisas, consistentes, diferenciadas, inclusivas, legibles, paralelas, persuasivas, comprensibles, específicas y centradas en tareas).
- La **tipología de etiquetas** para navegación, indización, filtrado, enlaces contextuales y estructura interna de páginas.
- La optimización de **URLs legibles** y títulos de navegador (`<title>`).
- El uso complementario de **iconos y texto** y los desafíos de la **traducción multilingüe**.
- Las metodologías de **descubrimiento, normalización y prueba con usuarios** mediante matrices de correspondencias y pruebas de usabilidad.

En el **Capítulo 10, Diseño y mapeo de una arquitectura de información**, integraremos los sistemas de organización, clasificación y etiquetado para elaborar diagramas arquitectónicos completos, mapas de sitio (*site maps*) y esquemas de página (*wireframes*).
