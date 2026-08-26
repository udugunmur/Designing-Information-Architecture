# Parte III: Diseño de arquitecturas de información para espacios digitales

## Capítulo 12: Diseño de la navegación

> «Los sistemas de navegación deben diseñarse con esmero para complementar y reforzar la jerarquía, proporcionando contexto añadido y flexibilidad».  
> — **Peter Morville y Lou Rosenfeld** [1]

El diseño de un sistema de navegación eficaz para un espacio de información digital depende primordialmente de la creación de hipervínculos bien organizados y rotulados que posean un fuerte **rastro de información (*information scent*)** y generen una alta localizabilidad (*findability*), capacitando a los usuarios para identificar con precisión los enlaces que conducen a la información buscada. Los rótulos de los hipervínculos de navegación adquieren su significado a partir de su propio contexto: la jerarquía de navegación.

Al explorar un entorno digital, los usuarios escanean rápidamente las agrupaciones de hipervínculos buscando rótulos coincidentes con sus objetivos. Hacer clic en un enlace muestra una página diferente o despliega información dentro de la misma pantalla. La navegación puede convertirse en una experiencia altamente interactiva y atractiva que permite descubrir contenidos imprevistos.

El diseño de navegación se sitúa en la intersección de tres disciplinas:
- **Arquitectura de Información (AI)**: Determina la estructura y el etiquetado.
- **Diseño Visual de Interfaces de Usuario**: Determina la distribución visual (*layout*) y la estética (*look*).
- **Diseño de Interacción (IxD)**: Determina el comportamiento dinámico y la interactividad (*feel*).

En equipos multidisciplinares, los arquitectos de información estructuran y rotulan el sistema; los diseñadores visuales crean la disposición estética; y los diseñadores de interacción definen la respuesta a los eventos del usuario, especialmente en componentes complejos como megamenús o cajones deslizables. En equipos reducidos, un único diseñador de experiencia de usuario (UX Designer) puede asumir la totalidad de estas responsabilidades.

Este capítulo cubre los siguientes temas fundamentales:
- Patrones de diseño de navegación
- Visualización del diseño de navegación
- Evaluación y pruebas del diseño de navegación

---

### Sección 1: Patrones de diseño de navegación

> «Los patrones se derivan de principios y heurísticas basados en la fisiología humana y la psicología cognitiva».  
> — **Steven Hoober** [2]

Los patrones de diseño de navegación describen métodos estandarizados para organizar y representar grupos de enlaces e hipervínculos individuales. Los enlaces pertenecientes a un mismo patrón comparten una apariencia coherente, funciones análogas y los mismos estados visuales e interactivos.

Al diseñar el sistema de navegación, es indispensable seleccionar aquellos patrones que mejor representen la estructura del contenido y satisfagan las necesidades del usuario. [3]

#### Elementos de navegación fundamentales

Los bloques constructivos esenciales de cualquier sistema de navegación son los hipervínculos y los botones de acción:

##### 1. Hipervínculos
- **Enlaces de texto (Hipertexto)**: Pueden ser enlaces estructurales (globales, locales o contextuales) o enlaces asociativos embebidos en el cuerpo del texto. Sus ventajas principales residen en su velocidad de carga y su accesibilidad universal mediante lectores de pantalla.
- **Iconos**: Suelen acompañar al texto para acelerar el reconocimiento visual, aunque iconos estandarizados pueden funcionar de forma autónoma si su significado es universal (*Inicio*, *Buscar*, *Compartir*, *Ayuda*, *Reproducir*, *Pausa*, *Sonido*, *Anterior*, *Siguiente*).
- **Logotipos organizacionales**: El logotipo institucional ubicado en la esquina superior izquierda de la cabecera debe enlazar siempre con la página de inicio (*Home*). Según investigaciones del **Nielsen Norman Group (NN/g)**, los usuarios tienen seis veces más probabilidades de regresar con éxito a la página principal cuando el logotipo está en la esquina superior izquierda que cuando está centrado en la pantalla. [4]
- **Imágenes en carruseles**: Fotografías o ilustraciones de gran formato que actúan como enlaces asociativos hacia contenidos destacados; deben incorporar texto identificativo explícito para garantizar su comprensión.
- **Zonas activas (*Hot spots*)**: Áreas interactivas delimitadas sobre mapas, ilustraciones o entornos 3D/VR (Figura 12.1). En experiencias inmersivas, adoptan la forma de sutiles anillos blancos; en flujos de incorporación (*onboarding*) o llamadas a la acción, se presentan como círculos pulsantes que desaparecen tras la interacción. [5, 6]

###### Estados de los hipervínculos (Figura 12.2):
- **Disponible (*Available*)**: Estado inicial interactivo (por defecto, texto azul `#0000EE` y subrayado en enlaces asociativos en línea; los enlaces estructurales no requieren subrayado si su tipografía y posición ya transmiten interactividad).
- **Al pasar el cursor (*Hover*)**: Exclusivo de navegadores de escritorio; transforma el cursor en mano interactiva y altera el color o subrayado del texto para confirmar la interactividad.
- **Activo (*Active*)**: Se activa en el instante del clic (color rojo `#EE0000` por defecto).
- **Seleccionado (*Selected*)**: Identifica la página o sección actual dentro de la jerarquía estructural (resaltado mediante tipografía en negrita, colores de fondo contrastantes y supresión del hipervínculo activo).
- **Visitado (*Visited*)**: Indica páginas visitadas con anterioridad durante la sesión (típicamente púrpura `#551A8B` o variantes atenuadas de la paleta corporativa).
- **Enfocado (*Focus*)**: Activado mediante navegación por teclado (tecla `Tab` u `Option + Tab` en Mac); muestra un anillo o contorno exterior contrastado indispensable para la accesibilidad. [7]

##### 2. Botones de acción
Un botón de acción combina:
- Un elemento visual: elemento HTML `<button>` estilizado mediante CSS.
- Un elemento de texto: rótulo verbal centrado en negrita (máximo tres palabras, idealmente una).
- Código funcional: disparador de eventos y procesamiento de transacciones.

###### Estados de los botones de acción (Figura 12.3):
- **Disponible (*Available*)**: Habilitado para pulsación instantánea.
- **No disponible (*Unavailable / Disabled*)**: Atenuado visualmente cuando la acción depende de condiciones previas no cumplidas.
- **Hover y Clic (*Hover & Click*)**: Estados combinados de retroalimentación visual al apuntar o pulsar.
- **Procesando (*Processing / Loading*)**: Indicador animado de espera insertado junto al rótulo mientras se ejecuta la transacción en el servidor. [8-10]

###### Tipos de botones de acción:
- *Finalización de procesos*: `Iniciar sesión`, `Enviar`, `Guardar`, `Buscar`, `Eliminar`, `Tramitar pedido`.
- *Llamadas a la acción (CTA)*: `Registrarse`, `Añadir al carrito`, `Comprar ahora`.
- *Navegacionales*: `Leer más`, `Ver detalles`.
- *Divulgación progresiva*: `Ver más` (expande contenido o activa carga diferida) y `Ver menos` (contrae el bloque).

---

### Sección 2: Patrones de navegación para escritorio

> «El diseñador de navegación debe dominar las herramientas y elementos de la navegación web y comprender que, para un mismo problema, existen diversos mecanismos de solución».  
> — **Jim Kalbach** [11]

#### 1. Barras de navegación horizontal
Ubicadas bajo la cabecera, representan la navegación global o apilan barras secundarias para la navegación local (entre 5 y 12 enlaces de media). En portales informativos extensos pueden albergar un volumen superior: *The New York Times* presenta 20 enlaces en su barra global (Figura 12.4), mientras que *The Washington Post* en iPad recurre a un carrusel horizontal con panel de preferencias de menú (Figura 12.5). [12-15]

#### 2. Menús expansibles y desplegables

##### Menús desplegables (*Drop-down menus*)
Ocultan opciones locales para ahorrar espacio (Figura 12.6: NN/g). Deben desplegarse mediante clic (no al pasar el cursor) para evitar las «trampas de ratón» (*mouse traps*), donde un menú se abre accidentalmente tapando el contenido de la página. [16-22]

##### Submenús en cascada (*Cascading menus*)
Descienden hacia la derecha indicados por un triángulo lateral (Figura 12.7: Yosemite.org). Cuando se activan por hover, deben implementar un **retraso de 500 milisegundos** para evitar cierres involuntarios. Se debe limitar su profundidad a un único subnivel. [23, 24]

##### Megamenús (*Megamenus*)
Paneles rectangulares horizontales estructurados en columnas que muestran simultáneamente una gran cantidad de enlaces organizados bajo **etiquetas de grupo no clicables** (Figuras 12.8 y 12.9: NPR, Nashville Zoo). Pueden incorporar fotografías, iconos y notas de alcance explicativas (Figura 12.10: HubSpot). [25-31]

#### 3. Menús de navegación vertical
Ubicados a la izquierda en idiomas occidentales LTR (o a la derecha en RTL). Ideales para jerarquías profundas, arquitecturas en constante crecimiento o rótulos textuales extensos (Figura 12.11: Apple Developer):
- **Acordeones en menús verticales**: Paneles que se expanden verticalmente desplazando el resto de opciones hacia abajo mediante iconos de intercalación (`▼` / `▲`, Figura 12.12). [32-36]
- **Vistas en árbol (*Tree views*)**: Jerarquías anidadas con controles de expansión mediante iconos más/menos (`+` / `-`) o flechas indicadoras (Figura 12.13). [37]

#### 4. Cajones de navegación (*Navigation Drawers*) y barras laterales (*Sidebars*)
- **Material Design Navigation Drawers**: Estándar de 360 dp de anchura. Se dividen en *Standard* (visibles permanentemente en pantallas grandes, Figura 12.14) y *Modal* (superpuestos sobre un fondo semitransparente oscuro o *scrim* para bloquear la interacción de fondo). [38, 39]
- **macOS / iPadOS Sidebars**: Paneles verticales de altura completa integrados en vistas divididas (*split views*, Figura 12.15). Permiten paneles secundarios contiguos para subniveles jerárquicos o acordeones internos (Figura 12.16). [40]

#### 5. Rieles de navegación (*Navigation Rails*)
Componente compacto de 80 dp de anchura fija en Material Design compuesto por 3 a 7 iconos con rótulo textual inferior que no hace scroll (Figura 12.17). [41]

---

### Sección 3: Distribuciones de navegación para escritorio (*Desktop Navigation Layouts*)

En entornos de escritorio, la navegación estructural adopta cinco distribuciones principales (Figura 12.18):

```
1. Barra horizontal global
   ┌────────────────────────┐
   │ [Global Nav Bar]       │
   ├────────────────────────┤
   │ Contenido              │
   └────────────────────────┘

2. Barras horizontales global y local apiladas
   ┌────────────────────────┐
   │ [Global Nav Bar]       │
   │ [Local Nav Bar]        │
   ├────────────────────────┤
   │ Contenido              │
   └────────────────────────┘

3. Navegación en L (Global horizontal + Local vertical)
   ┌────────────────────────┐
   │ [Global Nav Bar]       │
   ├──────────┬─────────────┤
   │ [Local]  │ Contenido   │
   │ [Nav]    │             │
   └──────────┴─────────────┘

4. Navegación global vertical
   ┌──────────┬─────────────┐
   │ [Global] │ Contenido   │
   │ [Nav]    │             │
   └──────────┴─────────────┘

5. Navegación global y local vertical jerárquica
   ┌──────────┬─────────────┐
   │ [Global/ │ Contenido   │
   │  Local]  │             │
   │ [Tree]   │             │
   └──────────┴─────────────┘
```

1. **Barra de navegación horizontal global**: Óptima para espacios planos y compactos. Permite posicionamiento fijo (*sticky*) en la parte superior.
2. **Barras horizontales para navegación global y local**: Soporta hasta 3 niveles apilados destacando la ruta activa (Figura 12.19: UXmatters).
3. **Navegación global horizontal con navegación local vertical (Diseño en L)**: Patrón estándar en portales complejos (Figura 12.20: NN/g).
4. **Navegación global vertical**: Permite acomodar listados extensos alineados a la izquierda por encima del pliegue de pantalla (Figura 12.21: NOAA).
5. **Navegación global y local vertical jerárquica**: Lista anidada con sangrías progresivas que muestra la totalidad del árbol de contenidos (Figura 12.22: U.S. Web Design System). [42-49]

---

### Sección 4: Patrones de navegación móvil

> «La navegación móvil debe ser detectable, accesible y consumir poco espacio en pantalla. Exponer la navegación u ocultarla en una hamburguesa tiene pros y contras».  
> — **Raluca Budiu** [50]

El diseño móvil requiere equilibrar la visibilidad de los controles y la economía del espacio en pantalla. [51, 52]

#### 1. Barras de navegación horizontal y barras de pestañas (*Tab Bars*)
- *Web móvil*: Barras horizontales compactas con un máximo de 4 a 5 enlaces cortos (Figura 12.23: The Guardian).
- *Material Design*: Barra de navegación inferior con 3 a 5 iconos rotulados.
- *iOS Tab Bar*: Barra inferior con hasta 5 pestañas en iPhone y 6 en iPad (Figura 12.24).

#### 2. Menú de navegación o Menú hamburguesa
Icono de tres líneas horizontales ubicado en la esquina superior que despliega un menú vertical superpuesto (Figura 12.25: NPS.gov). Ahorra espacio visual a expensas de reducir la detectabilidad espontánea. Debe complementarse con páginas principales que actúen como nodos centrales (*hubs*) con enlaces destacados. [53-60]

#### 3. Acordeones móviles
- **Acordeones en menús**: Permiten acceder a subcategorías en dos toques sin recargar la página (Figura 12.26: San Francisco Chronicle).
- **Acordeones estructurales de página**: Convierten los encabezados de una página larga en paneles desplegables (Figura 12.27: Wikipedia móvil). Al abrir una sección, deben cerrarse automáticamente las demás para prevenir desplazamientos kilométricos. [61-63]

#### 4. Cajones de navegación y menús secuenciales (*Sequential Menus*)
Menús multinivel que reemplazan la pantalla actual por el siguiente nivel jerárquico mediante transiciones horizontales, incorporando un botón `< Volver` en la cabecera (Figuras 12.28 y 12.29: UXmatters, Material Design 3). [64-66]

#### 5. Navegación en estrella o radial (*Hub-and-Spoke*)
La página de inicio actúa como distribuidor central (*hub*) que enlaza a páginas secundarias (*spokes*), obligando al usuario a retornar al centro para iniciar una nueva ruta (Figura 12.30: Portada de UXmatters). Adecuado para jerarquías muy poco profundas o tareas atómicas. [67, 68]

#### 6. Divulgación progresiva (*Progressive Disclosure*) y controles de estado
Mecanismos visuales para indicar la expansión de niveles:
- **Signos de intercalación y triángulos (`▼`, `▲`, `►`)**: Colocados a la izquierda o derecha del enlace (Figuras 12.31 y 12.32).
- **Flechas hacia la derecha (`>`)**: Indican apertura de paneles secundarios o avance en apps móviles (Figura 12.33: SiriusXM).
- **Controles más/menos (`+` / `-`)**: Clásicos en árboles de directorios (Figuras 12.34 y 12.35: Business Insider, Univ. of the Pacific). [69, 70]

---

### Sección 5: Visualización del diseño de navegación

> «La maquetación de página y el diseño gráfico dan a la navegación su forma definitiva. [...] Aspectos como el orden de las opciones, su disposición en la página, la tipografía, el tamaño y el color pueden hacer triunfar o fracasar el sistema de navegación».  
> — **Jim Kalbach** [71]

#### 1. Bocetado preliminar y estructuración colaborativa
- Sesiones de co-diseño sobre pizarras y papel (Figura 12.36).
- Mapeo de navegación con notas adhesivas (*Post-it notes*) para reordenar enlaces en equipo (Figura 12.37). [72-77]

#### 2. Creación de *Wireframes*
Representaciones estructurales que definen la jerarquía y contenido de las pantallas clave y plantillas reutilizables. [78-83]

##### Proceso de elaboración de wireframes:
1. Seleccionar la página o plantilla a diseñar.
2. Aplicar la plantilla base con componentes globales preexistentes.
3. Incorporar nuevos componentes de navegación reutilizables.
4. Añadir elementos interactivos específicos y contenido real.
5. Insertar llamadas numéricas (*callouts*) en círculos o cuadrados contrastados.
6. Redactar anotaciones explicativas en la barra lateral derecha. [84, 85]

##### Convenciones de nomenclatura y plantillas (Figura 12.38):
- Cabecera con nombre del proyecto, diseñador, código identificador único y fecha de revisión.
- Códigos estandarizados: Plantillas de página (`PT-1`, `PT-2`), Componentes globales (`GC-1`, `GC-2`) y Componentes de navegación (`NC-1`, `NC-2`). [86-90]

#### 3. Niveles de fidelidad
- **Baja fidelidad**: Escala de grises, cajas rectangulares y rectángulos tachados con una `X` para representar imágenes.
- **Alta fidelidad**: Tipografías reales, pesos visuales exactos, colores corporativos y textos finales para validar que los rótulos no se desborden ni rompan la maquetación (Figura 12.39: UXmatters). [91-96]

#### 4. Creación de *Mockups* y especificaciones de líneas rojas (*Redlines*)
Diseños visuales de alta resolución que muestran la apariencia final exacta (Figuras 12.40 y 12.41: Wireframes anotados de UXmatters con llamadas numéricas). Incluyen especificaciones de espaciado y dimensiones en píxeles. [97-104]

#### 5. Creación de Prototipos interactivos
Modelos interactivos en HTML/CSS/JavaScript o herramientas de prototipado que emulan el comportamiento dinámico (*feel*), los flujos de tareas y la adaptabilidad responsiva. [105-108]

---

### Sección 6: Especificaciones del diseño de navegación

> «Crear especificaciones de diseño de interacción detalladas que comuniquen claramente su intención de diseño hace posible que los desarrolladores conviertan su diseño en realidad».  
> — **Pabini Gabriel-Petit** [109]

#### Plantilla estandarizada de especificaciones técnicas:
1. **Página de título**: Autores, colaboradores y datos de contacto.
2. **Resumen ejecutivo**: Alcance, valor para el usuario y decisiones clave para directivos.
3. **Convenciones**: Reglas de notación y formato del documento.
4. **Tabla de contenido**: Índice numerado con hipervínculos internos.
5. **Historial de versiones y Registro de cambios (*Change log*)**: Tabla cronológica y detalle de modificaciones por sección.
6. **Aprobaciones**: Firmas y fechas de validación de stakeholders.
7. **Glosario de términos**: Definiciones de conceptos técnicos y de negocio.
8. **Arquetipos de personas y Escenarios de uso**: Justificación de decisiones basada en necesidades de usuario.
9. **Plantillas de página y Componentes reutilizables**: Reglas de comportamiento y variantes.
10. **Especificaciones detalladas de componentes de navegación**: Estados, destinos, fuentes de datos, lógica de negocio, marca y accesibilidad.
11. **Especificaciones de páginas individuales**: Título, URL canónica, metadatos y elementos funcionales.
12. **Guías de estilo visual**: Paleta de colores (códigos hexadecimales), tipografía (`H1`-`H6`, cuerpo, enlaces) y catálogo de iconos. [110-125]

#### Adaptación de las especificaciones a los destinatarios:
- *Desarrolladores*: Instrucciones inequívocas de comportamiento y arquitectura técnica.
- *Ingenieros de QA / Pruebas*: Casos de uso y criterios de aceptación para planes de prueba.
- *Stakeholders de negocio*: Verificación de requisitos y viabilidad operativa.
- *Estrategas de contenido*: Requisitos editoriales y taxonomías de etiquetado.
- *Redactores de documentación técnica*: Manuales de usuario y guías de ayuda.
- *Futuros miembros del equipo*: Registro histórico de decisiones de diseño. [126, 127]

---

### Sección 7: Presentación y evaluación de entregables de diseño

> «Una vez que esté seguro de que sus diseños cumplen los objetivos de negocio y de usuario, es hora de recopilar comentarios del equipo. [...] Tomar el control del proceso de retroalimentación es uno de sus mayores desafíos».  
> — **Cennydd Bowles y James Box** [128]

#### 1. Preparación de la reunión de revisión de diseño
- Convocatoria reducida: Entre 4 y 8 participantes clave (Product Manager, Líder Técnico, Diseñadores UX, Líder de QA y Contenidos).
- Duración recomendada: 2 a 3 horas (reservando la sala 1 hora antes para montaje y 1 hora después para recopilar notas).
- Distribución previa de entregables con 24-48 horas de antelación. [129-137]

#### 2. Estructura de la agenda y reglas de juego
- **Presentación estructurada (60-90 min)**: Recorrido por los flujos principales antes de abrir el turno de preguntas.
- **Reglas de crítica constructiva (Traci Lepore)**: Evaluar en función de los principios de diseño y requisitos, erradicando opiniones subjetivas del tipo *«me gusta»* o *«no me gusta»*. [138-145]

#### 3. Facilitación y gestión del debate
- **Pizarra dividida en tres áreas funcionales**:
  - *Asuntos clave*: Decisiones críticas a resolver durante la sesión.
  - *Aparcamiento de ideas (*Parking Lot*)**: Comentarios relevantes fuera del alcance inmediato.
  - *Asuntos abiertos*: Temas no resueltos asignados a un responsable con fecha límite. [146-152]

#### 4. Directrices de crítica constructiva (Atul Handa):
- **Enfoque en objetivos**: Medir el cumplimiento de necesidades del usuario y negocio.
- **Respeto mutuo**: Criticar las ideas y soluciones de diseño, nunca a las personas.
- **Escucha activa**: Comprender el razonamiento del diseñador antes de intervenir.
- **Mentalidad abierta y colaborativa**: Construir sobre las propuestas ajenas.
- **Enfoque centrado en el usuario**: Evaluar desde la perspectiva de las personas representadas. [153-157]

#### 5. Respuesta a las sugerencias de los stakeholders:
- *Rechazar de plano*: Cuando la propuesta provoque aumento incontrolado del alcance (*scope creep*) o degrade la usabilidad (aportando una justificación objetiva).
- *Tomar en consideración*: Registrar una tarea de investigación adicional para validar la sugerencia.
- *Aceptar*: Integrar la propuesta acordando el ajuste en el diseño. [158-160]

---

### Sección 8: Evaluación y pruebas del diseño de navegación

> «Cree prototipos en papel o HTML para que los usuarios naveguen. [...] Piense detenidamente en lo que desea evaluar y cómo construir la prueba para obtener resultados fiables».  
> — **Peter Morville y Lou Rosenfeld** [161]

#### 1. Pruebas de *wireframes* con usuarios (*Paper Prototyping*)
Los participantes se muestran más dispuestos a aportar críticas sinceras ante diseños inacabados en papel que frente a interfaces visualmente pulidas (Jim Ross). Es imprescindible utilizar rótulos de texto y títulos reales. [162-165]

#### 2. Pruebas de prototipos interactivos
Permiten detectar problemas imprevistos en flujos dinámicos complejos antes de escribir código de producción. [166, 167]

#### 3. La prueba de esfuerzo de navegación (*Navigation Stress Test* de Keith Instone)
Metodología de diagnóstico rápido para evaluar la capacidad de orientación de páginas interiores:
1. Seleccionar una página de nivel profundo (nunca la portada ni páginas principales de sección).
2. Imprimir la página en blanco y negro para los participantes.
3. Pedir a los usuarios que imaginen que han aterrizado directamente en esa pantalla desde un buscador externo y respondan a cinco preguntas clave:
   - *¿En qué espacio de información / sitio web me encuentro?*
   - *¿Dónde estoy dentro del espacio? ¿Cuál es la sección superior y cuál es la página padre?*
   - *¿De qué trata esta página y cuál es su contenido principal?*
   - *¿Adónde puedo ir desde aquí? ¿Son claros los enlaces asociativos para saber a qué destino conducen? ¿Cómo vuelvo a la sección principal o a la página de inicio?*
   - *¿Cuál es la ruta jerárquica exacta para llegar a esta página desde la portada?*
4. Marcar las respuestas sobre el papel, comparar discrepancias y aplicar mejoras en la rotulación y las migas de pan. [168]

---

### Sección 9: Resumen

En este capítulo has aprendido a diseñar, documentar y evaluar sistemas de navegación integrales:
- Los **patrones de diseño fundamentales** (hipervínculos, estados interactivos y botones de acción).
- Los **patrones de navegación para escritorio** (barras horizontales, menús desplegables, submenús, megamenús en columnas, menús verticales, acordeones, vistas en árbol, cajones deslizables, barras laterales y rieles).
- Las **distribuciones visuales de escritorio** (global horizontal, multinivel apilada, diseño en L, vertical global y jerárquica multinivel).
- Los **patrones móviles** (barras inferiores de pestañas, menú hamburguesa, acordeones en página, menús secuenciales, esquemas *hub-and-spoke* y controles de divulgación progresiva).
- La **visualización y especificación del diseño** (bocetos en pizarra, wireframes de baja/alta fidelidad, mockups con líneas rojas, prototipos y plantillas exhaustivas de especificaciones técnicas).
- Las **técnicas de presentación y crítica de diseño** en reuniones interdisciplinares.
- Los **métodos de evaluación con usuarios** mediante prototipado en papel y la prueba de esfuerzo de navegación de Keith Instone.

En el **Capítulo 13, Diseño de la búsqueda**, exploraremos el diseño de sistemas de búsqueda interna, interfaces de consulta, páginas de resultados (SERP), sistemas de filtrado facetado y patrones avanzados de interacción para la recuperación de información.
