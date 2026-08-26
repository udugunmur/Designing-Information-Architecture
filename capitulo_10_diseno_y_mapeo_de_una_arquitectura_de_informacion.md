# Parte III: Diseño de arquitecturas de información para espacios digitales

## Capítulo 10: Diseño y mapeo de una arquitectura de información

> «Es difícil escribir sobre diseño porque el trabajo en esta fase está fuertemente condicionado por el contexto e influenciado por el conocimiento tácito. [...] Las decisiones de diseño que tomes y los entregables que elabores estarán fundamentados en la suma total de tu experiencia».  
> — **Peter Morville y Louis Rosenfeld** [1]

La excelencia en el diseño surge de la síntesis entre los conocimientos fundamentales de arquitectura de información (AI), el diseño de experiencia de usuario (UX), los hallazgos de la investigación con usuarios y la experiencia previa en proyectos complejos.

Tras haber establecido la estrategia de AI a partir de los requisitos de negocio, las necesidades del usuario y la clasificación del contenido, este capítulo aborda el núcleo operativo de la disciplina: el **diseño y mapeo formal de una arquitectura de información**. La elaboración de entregables detallados permite cristalizar el pensamiento arquitectónico, hacer tangibles las soluciones, comunicar la estructura a partes interesadas y desarrolladores, y detectar problemas antes de la fase de desarrollo.

El proceso de diseño de una arquitectura de información comprende cuatro fases esenciales:
1. Evaluación de cualquier estructura organizativa preexistente
2. Selección del modelo organizativo óptimo
3. Categorización y etiquetado del contenido
4. Diagramación y mapeo visual de la arquitectura [2]

---

### Sección 1: Evaluación de una arquitectura de información existente

Antes de abordar el rediseño o ampliación de un espacio de información, se debe evaluar su modelo organizativo, su estructura, su rotulación y la localizabilidad (*findability*) resultante mediante métodos de investigación evaluativa:

- **Clasificación de tarjetas cerrada (*Closed card sorting*)**: Determina si las categorías preexistentes se ajustan al modelo mental de los usuarios y revela lagunas estructurales donde deben crearse nuevas categorías.
- **Clasificación de tarjetas inversa (*Reverse card sorting*)**: Proporciona métricas cuantitativas sobre la facilidad de localización para establecer una línea base (*baseline*) antes de aplicar cambios estructurales.
- **Evaluación de clasificación basada en tarjetas (*Card-based classification evaluation*)**: Evalúa la jerarquía taxonómica de forma aislada de la interfaz gráfica mediante escenarios de búsqueda realistas.
- **Pruebas de árbol (*Tree testing*)**: Evalúa de manera interactiva la eficacia del árbol taxonómico y de las etiquetas despojadas de elementos visuales, identificando cuellos de botella en la navegación.
- **Analítica de datos de uso y registros de búsqueda (*Search logs*)**: El análisis del flujo de clics (*clickstream*), tasas de rebote, conversiones y términos más buscados revela los puntos de fricción (*painpoints*) y las categorías que los usuarios no logran localizar. [3-8]

---

### Sección 2: Selección de un modelo organizativo

> «El modelo organizativo es la expresión más concreta de cómo encaja [...] tu contenido».  
> — **Bob Baxley** [9]

El modelo organizativo articula la combinación entre el **patrón estructural** y el **esquema de organización** que articulará el espacio digital. [10]

#### 1. Selección del patrón estructural
Define las relaciones estructurales entre grupos de objetos de contenido:
- **Jerarquía**: Estructura arbórea de relaciones padre-hijo; el patrón más intuitivo y universal.
- **Base de datos relacional**: Estructuración basada en atributos y metadatos; ideal para catálogos y colecciones dinámicas homogéneas.
- **Hipertexto**: Red de conexiones no lineales mediante hipervínculos contextuales.
- **Secuencia lineal**: Flujo paso a paso unidireccional (procesos de compra, asistentes de configuración).
- **Eje y radios (*Hub and spoke*)**: Núcleo central desde el que se ramifican rutas independientes a las que siempre se regresa.
- **Matriz**: Navegación multidimensional a lo largo de dos o más ejes independientes.
- **Estructuras híbridas**: Combinación de varios patrones (la más común es la unión de **jerarquía + base de datos**). [11-13]

#### 2. Selección del esquema de organización

> «Hay una razón simple por la cual las personas encuentran tan útiles los esquemas de organización ambiguos: no siempre sabemos lo que estamos buscando».  
> — **Peter Morville y Louis Rosenfeld** [14]

- **Esquemas exactos**: Agrupaciones objetivas y mutuamente excluyentes (alfabético, cronológico, numérico, geográfico, estructural/departamental).
- **Esquemas ambiguos**: Agrupaciones subjetivas que favorecen el descubrimiento casual (*serendipia*) y responden a modelos mentales (temático, por tipo de usuario/audiencia, orientado a tareas, secuencial o metafórico).
- **Esquemas híbridos**: Integración de múltiples esquemas complementarios para ofrecer diversas vías de acceso al mismo contenido. [15]

---

### Sección 3: Categorización y etiquetado del contenido del espacio de información

> «Categorizar contenido web... es un proceso de trazar fronteras, de decidir qué incluir y qué excluir. Es un proceso cargado de subjetividad, sesgos, política, errores y memoria cultural e histórica. Es todo menos simple».  
> — **Lisa Maria Martin** [16]

El proceso sistemático para categorizar y rotular el contenido comprende 9 pasos iterativos:

1. **Realizar un *card sorting* abierto**: Descubrir cómo agrupan e identifican espontáneamente el contenido los usuarios reales.
2. **Seleccionar las categorías de nivel superior**: Definir entre 5 y 10 categorías discretas que delimiten el alcance global y conformen la navegación primaria.
3. **Definir las subcategorías taxonómicas**: Estructurar las ramas intermedias y profundas, equilibrando amplitud y profundidad (*breadth vs. depth*) y recurriendo a **polijerarquías** cuando un concepto pertenezca legítimamente a múltiples ramas.
4. **Crear un sistema organizativo coherente**: Diseñar la jerarquía general y definir los esquemas de metadatos requeridos para las bases de datos.
5. **Establecer criterios de asignación categórica**: Documentar las reglas formales de inclusión/exclusión para orientar a los gestores de contenido.
6. **Asociar los objetos de contenido a las categorías**: Indizar y etiquetar los recursos en el CMS.
7. **Probar y refinar iterativamente la taxonomía**: Validar la estructura mediante pruebas de árbol y analítica antes y después del lanzamiento.
8. **Especificar hipervínculos intrapágina, internos y externos**: Definir enlaces de salto interno, enlaces contextuales entre páginas afines y conexiones a recursos externos.
9. **Mantener y gobernar la taxonomía y los metadatos**: Crear un protocolo editorial para incorporar nuevos términos y purgar categorías obsoletas sin degradar el sistema. [17-22]

#### Enfoque descendente (*Top-Down*) frente a ascendente (*Bottom-Up*)

> «Al crear la estructura, identificamos los aspectos específicos de esa información que estarán en primer plano en la mente de los usuarios».  
> — **Jesse James Garrett** [23]

- **Enfoque descendente (*Top-down*)**: Deriva las categorías desde la estrategia de negocio y las necesidades globales del usuario.
- **Enfoque ascendente (*Bottom-up*)**: Deriva las categorías a partir del análisis minucioso del contenido existente y sus componentes modulares.
- **Equilibrio arquitectónico**: Una AI robusta sintetiza ambos enfoques, asegurando alineación estratégica y viabilidad en el contenido granular. [24]

#### Definición de principios organizativos
- *Niveles superiores*: Objetivos estratégicos, necesidades primarias de los usuarios y segmentación por audiencias o geografías.
- *Niveles inferiores*: Conceptos específicos, facetas de producto, cronología reciente y especificaciones técnicas detalladas. [25]

---

### Sección 4: Diagramación y mapeo de una arquitectura de información

> «Los sitios web deben visualizarse para facilitar su planificación y análisis... Los diagramas condensan muchas capas de información en el plano gráfico bidimensional. [...] Los sitios web son inherentemente multidimensionales».  
> — **Paul Kahn y Krzysztof Lenk** [26]

#### Tipos de diagramas de AI:
1. **Mapas de estructura (*Structure Maps*)**: Representaciones visuales de la jerarquía de páginas, relaciones padre-hijo y componentes modulares.
2. **Mapas de recorrido del usuario (*User-Journey Maps*)**: Rutas paso a paso que sigue una persona para satisfacer una meta informativa concreta.
3. **Bocetos (*Sketches*)**: Dibujos preliminares de modelos de contenido y navegación elaborados en pizarra.
4. **Esquemas de página (*Wireframes*)**: Planos bidimensionales que definen la distribución y jerarquía de componentes en una plantilla. [27-30]

#### Plantillas y convenciones para la documentación de AI
Para garantizar la trazabilidad en entornos profesionales y ágiles, cada documento debe incluir un encabezado estandarizado con:
- **Autor y correo electrónico** de contacto.
- **Nombre del proyecto** y **Encabezado de sección** específico.
- **Número de página**, **Versión**, **Fecha** y **Responsable de aprobación (*Approver*)**.
- Tipografía legible y formato compatible con impresión en blanco y negro o visualización digital. [33]

#### Documentación de la justificación del diseño (*Design Rationale*)
Se deben registrar en notas y anotaciones no solo las decisiones aprobadas, sino también las alternativas descartadas y los motivos de su rechazo, preservando la memoria histórica del proyecto y evitando discusiones recurrentes. [34-36]

#### Esquemas textuales (*Outlines*) y hojas de cálculo
En entornos ágiles/Lean, los diagramas gráficos complejos pueden sustituirse o complementarse con esquemas jerárquicos sangrados o tablas de inventario en hojas de cálculo. Para plantillas dinámicas, se utilizan variables entre corchetes como `[Nombre del Perfil]` o `[Título del Artículo]`. [37-41]

---

### Sección 5: Creación de mapas de estructura (*Structure Maps*)

> «Mapear un sitio web requiere varios pasos. Primero, se debe definir el tipo de información a representar. [...] A continuación viene catalogar el contenido del sitio de acuerdo con estos tipos de información. En tercer lugar, la información debe organizarse en un patrón visual».  
> — **Paul Kahn y Krzysztof Lenk** [42]

Los mapas de estructura proporcionan una vista panorámica de la jerarquía del espacio digital:
- *Mapas de navegación de alto nivel*: Representan el sistema de navegación global y enlaces de cabecera y pie de página (Figura 10.1).
- *Mapas de navegación de dos niveles*: Detallan categorías y subcategorías principales (Figura 10.2).
- *Mapas de páginas clave*: Representan los títulos reales de las páginas principales del espacio (Figura 10.3).

El uso sistemático de notas adhesivas (*Post-its*) de diferentes colores permite prototipar la estructura en pizarras antes de generar el entregable vectorial definitivo. [43-50]

---

#### Simbología y leyenda estándar para mapas de estructura

```
                  ┌───────────────────────────────┐
                  │      [0.0] Página de Inicio   │
                  └───────────────┬───────────────┘
                                  │ (Línea jerárquica)
                  ┌───────────────┴───────────────┐
                  │    [1.0] Sección Principal    │
                  └───────────────┬───────────────┘
          ┌───────────────────────┴───────────────────────┐
          │                                               │
┌─────────┴─────────┐                           ┌─────────┴─────────┐
│ [1.1] Subpágina   │                           │ [1.2] Pila        │
│                   │                           │ ┌───────────────┐ │
└───────────────────┘                           │ │ [1.2.1]       │ │
                                                │ │ [Artículo]    │ │
                                                │ └───────────────┘ │
                                                └───────────────────┘
```

##### 1. Objetos de contenido individuales:
- **Página de inicio**: Símbolo de página única (nodo raíz).
- **Páginas principales de sección**: Símbolos de páginas de nivel 1.
- **Páginas subordinadas**: Símbolos de páginas en niveles inferiores.
- **Otros objetos individuales**: Símbolos específicos para PDFs, documentos ofimáticos o imágenes.

##### 2. Grupos de páginas:
- **Colecciones de páginas similares**: Pila de páginas superpuestas para tipos de contenido repetitivo (`[Nombre del Perfil]`, `[Título del Artículo]`).
- **Agrupaciones de páginas relacionadas**: Cajas delimitadoras que encierran un conjunto funcional coherente.

##### 3. Componentes de página:
- **Componentes de contenido** (`C1`, `C2`): Bloques modulares dentro de una página.
- **Medios integrados**: Vídeos, galerías de audio, infografías.
- **Funcionalidad integrada**: Formularios de búsqueda, autenticación, filtrado o pago.
- **Grupos de componentes**: Módulos compuestos (por ejemplo, ficha técnica + precio + opiniones en comercio electrónico).

##### 4. Conectores:
- **Líneas continuas**: Relaciones jerárquicas directas padre-hijo.
- **Flechas de flujo**: Secuencia operativa y flujo de trabajo.
- **Flechas de hipervínculo**: Enlaces navegables unidireccionales o bidireccionales.

*Figura 10.4: Leyenda estándar para mapas de estructura.* [51-53]

---

#### Sistemas de codificación e identificadores únicos (IDs)

Para eliminar cualquier ambigüedad técnica en bases de datos y especificaciones de desarrollo, se asigna un identificador jerárquico unívoco a cada nodo y componente:

##### Identificación jerárquica de páginas:
- `0.0`: Página de inicio (*Home*).
- `1.0`, `2.0`, `3.0`: Páginas principales de sección.
- `1.1`, `1.2`, `1.3`: Subpáginas de la sección 1.0.
- `1.1.1`, `1.1.2`: Páginas subordinadas de tercer nivel.
*(Figura 10.5: Mapa de estructura de UXmatters con identificadores de página).*

##### Identificación de componentes modulares:
- `C1`, `C2`, `C3`: Componentes individuales de una plantilla.
- `P2.4–C4`: Componente número 4 ubicado en la página `2.4`.
- `C1` a `C214`: Identificadores globales para componentes transversales reutilizables.
*(Figura 10.6: Página de artículo de UXmatters con identificadores de componentes).* [54-56]

---

### Sección 6: Creación de mapas de recorrido del usuario (*User-Journey Maps*)

Un mapa de recorrido del usuario representa la secuencia de pasos que sigue un arquetipo (*persona*) para alcanzar un objetivo de búsqueda específico, evidenciando puntos de fricción, decisiones intermedias y oportunidades de optimización en la navegación. [59-62]

#### Interrogantes clave para optimizar un recorrido:
- ¿Cuántos pasos son estrictamente necesarios para completar la tarea?
- ¿Qué contenido requiere el usuario en cada pantalla para decidir el siguiente paso?
- ¿Se producen rebotes continuos entre páginas (*ping-pong*) que podrían resolverse integrando la información en una sola vista?
- ¿Dónde se producen desvíos erróneos o abandonos definitivos del sitio?
- ¿Se pueden habilitar atajos directos para usuarios avanzados? [63]

---

#### Elementos visuales de un mapa de recorrido:

```
[ Inicio ] ──► [ Paso 1: Buscar ] ──► { ¿Encuentra producto? }
                                             │
                                     ┌───────┴───────┐
                                (Sí) │               │ (No)
                                     ▼               ▼
                           [ Paso 2: Ficha ]   [ Paso Alternativo: Filtro ]
                                     │               │
                                     └───────┬───────┘
                                             ▼
                                     [ Fin: Comprar ]
```

- **Título formal**: Formato estandarizado `Meta: [Descripción de la necesidad informativa]`.
- **Pasos (Rectángulos)**: Acciones concretas y observables del usuario.
- **Agrupaciones (Rectángulos redondeados grises)**: Múltiples pasos que ocurren dentro de una misma página o fase del proceso.
- **Punto de partida y Paso final (Rectángulos redondeados)**: Estados inicial y terminal del flujo.
- **Puntos de decisión (Rombos)**: Bifurcaciones donde el recorrido se divide según las elecciones del usuario.
- **Flechas de flujo**: Conectores unidireccionales, bidireccionales o bucles iterativos.

*Figura 10.7: Mapa de recorrido de compra repetida en la app de Amazon para iPad.*  
*Figura 10.8: Mapa de recorrido superpuesto sobre un mapa de estructura.* [64-68]

#### Anotaciones y validación de recorridos
- **Anotaciones analíticas**: Métricas de tráfico, tiempos de permanencia y tasas de abandono en pasos críticos.
- **Puntos de dolor (*Painpoints*)**: Registro de fricciones cognitivas y propuestas de rediseño.
- **Validación empírica**: Pruebas de usabilidad con prototipos interactivos, pruebas A/B y pruebas multivariantes para comparar flujos alternativos. [69-72]

---

### Sección 7: Resumen

En este capítulo has aprendido el núcleo práctico del diseño y mapeo de arquitecturas de información:
- Los métodos de **evaluación previa** (card sorting cerrado e inverso, evaluación basada en tarjetas, tree testing y analítica de registros de búsqueda).
- La selección de **modelos organizativos**, integrando patrones estructurales (jerárquicos, relacionales, secuenciales, hipertextuales) y esquemas de organización (exactos, ambiguos e híbridos).
- El proceso en 9 pasos para **categorizar y rotular contenido**, combinando principios descendentes (*Top-down*) y ascendentes (*Bottom-up*).
- La elaboración de **mapas de estructura (*Structure Maps*)**, con simbología normalizada, leyendas claras y sistemas de numeración unívoca de páginas (`0.0`, `1.1.1`) y componentes (`P2.4–C4`).
- El diseño y optimización de **mapas de recorrido del usuario (*User-Journey Maps*)** para garantizar caminos fluidos hacia las metas de información.

En el **Capítulo 11, Fundamentos del diseño de navegación**, profundizaremos en los objetivos esenciales de la navegación, sus principios directores y las tipologías de navegación que sustentan la interacción en entornos digitales.
