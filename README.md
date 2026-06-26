# Case Study: Plan de Pruebas y Suite de QA Manual para Landing Page B2B

Este documento presenta un caso de estudio práctico de aseguramiento de calidad (QA Manual) para una Landing Page de un producto de software comercial (SaaS). El objetivo es demostrar el diseño de estrategias de prueba orientadas a la optimización visual, conversión, rendimiento y accesibilidad digital bajo normativas WCAG.

*Nota: Por motivos de confidencialidad, el nombre de la marca, los activos gráficos comerciales y las URLs específicas han sido anonimizados o reemplazados por componentes genéricos.*

---

## 📊 Resumen Ejecutivo de la Suite

La suite de pruebas contiene **22 casos de prueba** diseñados para validar el comportamiento del frontend en entornos controlados de desarrollo local:

*   **UI / Visual:** 8 casos de prueba.
*   **Funcionalidad:** 4 casos de prueba.
*   **Performance:** 2 casos de prueba.
*   **Compatibilidad (Cross-Browser):** 3 casos de prueba.
*   **Accesibilidad (WCAG):** 5 casos de prueba.

---

## 🛠️ Especificaciones del Entorno de Pruebas
*   **Entorno de Validación:** Local (`Local Environment`)
*   **Artefacto bajo Prueba:** Estructura de maquetación HTML/CSS/JS (`index.html`)
*   **Herramientas:** DevTools del navegador, Extensión WAVE (Web Accessibility Evaluation Tool), Lectores de pantalla estándares.

---

## 📝 Matriz de Casos de Prueba (Anonimizada)

### 🎨 1. Interfaz de Usuario y Aspectos Visuales (UI / Visual)

| ID | Sección | Descripción | Objetivo del Test | Pasos de Ejecución | Resultado Esperado | Prioridad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-001** | Header | Validación de Botones de Navegación | Verificar que los botones principales de conversión redirijan a sus respectivas secciones. | 1. Abrir `index.html`. <br>2. Ir al Header. <br>3. Hacer clic en los botones de anclaje de navegación. | La página realiza un desplazamiento suave (*smooth-scroll*) hacia las secciones correspondientes. | Media |
| **CP-002** | Header | Verificación de Asset de Marca | Validar la correcta carga del logotipo institucional en la barra superior. | 1. Abrir `index.html`. <br>2. Observar la esquina superior izquierda de la barra de navegación. | Se despliega el elemento gráfico del logo real de la marca en lugar de texto plano temporal. | Alta |
| **CP-003** | Header | Superposición de Elementos en Viewport Mínimo (320px) | Verificar la adaptabilidad del menú en la resolución móvil más baja del mercado. | 1. Abrir `index.html`. <br>2. Reducir la resolución a 320px de ancho usando DevTools. | Los elementos del menú de navegación se adaptan fluidamente sin colapsar ni superponerse. | Alta |
| **CP-004** | Header | Menú Colapsable Responsivo | Validar el comportamiento del menú tipo hamburguesa en dispositivos móviles y tablets. | 1. Abrir `index.html` en vista Mobile. <br>2. Accionar el menú desplegable. | Todos los enlaces de navegación se muestran ordenados dentro del componente adaptado. | Alta |
| **CP-005** | Main | Alineación de Contenedor Hero | Validar la correcta alineación del bloque de texto principal de la propuesta de valor. | 1. Ir a la sección principal superior (Hero). <br>2. Inspeccionar visualmente el bloque de texto. | El título, subtítulo y botón de acción principal mantienen una alineación homogénea a la izquierda en Desktop. | Alta |
| **CP-006** | Main | Consistencia en Bloques de Contenido | Verificar la coherencia tipográfica y de contenido en las tarjetas informativas de beneficios. | 1. Ir a la sección de Tarjetas informativas. <br>2. Validar la consistencia del texto. | Los títulos y cuerpos de texto coinciden exactamente con los criterios de diseño estipulados. | Media |
| **CP-007** | Main | Maquetación de Sección Informativa Intermedia | Validar la disposición de elementos gráficos e informativos en secciones de soporte. | 1. Ir a la sección informativa de procesos. <br>2. Inspeccionar la visualización de recursos. | Los elementos se muestran alineados, limpios y con el orden jerárquico correcto. | Media |
| **CP-011** | Main | Adaptabilidad de Imágenes y Media | Verificar que el escalado de imágenes no rompa la estructura visual en Tablet y Mobile. | 1. Recorrer la sección central de la página. <br>2. Escalar el ancho de pantalla a resoluciones móviles. | Las imágenes reducen su tamaño de forma proporcional sin desbordar los límites de la pantalla. | Alta |

---

### ⚙️ 2. Funcionalidad (Functional)

| ID | Sección | Descripción | Objetivo del Test | Pasos de Ejecución | Resultado Esperado | Prioridad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-008** | Main | Acordeón FAQ - Comportamiento Ítem 1 | Verificar la expansión y colapso del primer componente de preguntas frecuentes. | 1. Ir a la sección FAQ. <br>2. Hacer clic sobre la primera pregunta del acordeón. | El contenedor de la respuesta se despliega de forma fluida mediante transiciones nativas. | Alta |
| **CP-009** | Main | Acordeón FAQ - Robustez de Atributos | Validar el comportamiento del conmutador cuando se interactúa de forma continua o con atributos mínimos. | 1. Ir a la sección FAQ. <br>2. Hacer clic sobre la segunda pregunta del acordeón. | La sección oculta y muestra el contenido de manera limpia y sin errores de renderizado. | Alta |
| **CP-010** | Main | Acordeón FAQ - Comportamiento Ítem 3 | Validar la interactividad de elementos adicionales dentro del componente FAQ. | 1. Ir a la sección FAQ. <br>2. Accionar la tercera pregunta disponible. | La interfaz responde al estímulo del usuario alternando la visibilidad de la respuesta ágilmente. | Alta |
| **CP-012** | Footer | Direccionamiento de Íconos Sociales | Verificar que los accesos a canales externos apunten a los destinos correctos. | 1. Ir al Footer. <br>2. Hacer clic en los íconos de redes sociales configurados. | El navegador abre las URLs de los perfiles externos correspondientes en pestañas nuevas. | Media |
| **CP-013** | Footer | Componente de Enlaces Legales y Estructura | Validar la disposición de columnas y el acceso a los enlaces institucionales del pie de página. | 1. Ir al Footer. <br>2. Analizar la alineación de las columnas de enlaces legales y derechos reservados. | Las columnas mantienen una alineación simétrica y el enlace legal responde a la interacción. | Alta |

---

### ⚡ 3. Rendimiento y Optimización (Performance)

| ID | Sección | Descripción | Objetivo del Test | Pasos de Ejecución | Resultado Esperado | Prioridad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-014** | General | Monitoreo de Excepciones en Tiempo de Ejecución | Asegurar la ausencia de errores de código o recursos caídos durante la carga inicial del sitio. | 1. Abrir la consola de desarrollo (F12, pestaña Console). <br>2. Recargar y navegar el sitio web. | La consola se mantiene limpia, sin registrar errores críticos, excepciones de scripts o estados HTTP 404. | Alta |
| **CP-015** | General | Auditoría de Carga de Recursos Gráficos | Validar que los pesos de las imágenes principales cumplan con estándares de optimización web. | 1. Inspeccionar el directorio de recursos estáticos (`/img`). <br>2. Verificar el peso de las imágenes clave. | Los archivos multimedia se encuentran optimizados por debajo del umbral recomendado (< 200kb) o utilizan formatos modernos como `.webp`. | Media |

---

### 🌐 4. Compatibilidad (Cross-Browser)

| ID | Sección | Descripción | Objetivo del Test | Pasos de Ejecución | Resultado Esperado | Prioridad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-016** | General | Renderizado en Motor Blink (Google Chrome) | Validar la consistencia estructural del layout y alineación en Chrome. | 1. Ejecutar el sitio web en Google Chrome. <br>2. Realizar una inspección de la interfaz. | La aplicación escala, distribuye sus grillas y renderiza componentes visuales de manera óptima. | Alta |
| **CP-017** | General | Renderizado en Motor Gecko (Mozilla Firefox) | Validar que las transiciones CSS y scripts de colapso funcionen correctamente en Firefox. | 1. Ejecutar el sitio web en Mozilla Firefox. <br>2. Interactuar con las preguntas frecuentes y componentes activos. | Las animaciones y comportamientos dinámicos se ejecutan de manera nativa y fluida. | Alta |
| **CP-018** | General | Renderizado en Motor WebKit (Apple Safari) | Asegurar la correcta interpretación de sombras, bordes y flexbox en Safari. | 1. Ejecutar el sitio web en entorno Safari. <br>2. Revisar estilos avanzados de la landing. | Las propiedades de diseño CSS se mantienen uniformes y sin rupturas estructurales en las cajas de contenido. | Alta |

---

### ♿ 5. Accesibilidad (Accessibility - WCAG)

| ID | Sección | Descripción | Objetivo del Test | Pasos de Ejecución | Resultado Esperado | Prioridad |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **CP-019** | Header | Accesibilidad en Identidad Visual | Asegurar que herramientas de asistencia técnica identifiquen de manera correcta el logo del sitio. | 1. Activar un lector de pantalla (ej. NVDA). <br>2. Situar el foco sobre el componente de marca del header. | El lector procesa e interpreta una etiqueta de texto descriptiva coherente (evitando reproducir nombres de archivo de imagen). | Alta |
| **CP-020** | General | Auditoría Automatizada de Accesibilidad | Evaluar el apego general a pautas WCAG utilizando herramientas de diagnóstico automatizado. | 1. Ejecutar la extensión de evaluación de accesibilidad (ej. WAVE). <br>2. Analizar el reporte generado. | La interfaz presenta una estructura limpia, con un índice de errores críticos o de contraste igual a cero. | Alta |
| **CP-021** | General | Navegación Secuencial por Teclado | Validar que el sitio sea completamente navegable sin la asistencia de un puntero físico o mouse. | 1. Desconectar el mouse del equipo. <br>2. Recorrer el sitio utilizando estrictamente la tecla `Tab` y `Shift + Tab`. | El foco del sistema se desplaza secuencialmente por todos los elementos interactivos en un orden lógico superior-inferior. | Alta |
| **CP-022** | General | Indicador de Foco Activo (*Focus Outline*) | Garantizar la presencia de señales visuales claras para usuarios de navegación por teclado. | 1. Navegar mediante el teclado hasta los botones principales de llamada a la acción. | Un contorno visual explícito (*outline*) encierra al componente interactivo que posee el foco en ese instante. | Alta |
| **CP-024** | General | Textos Alternativos en Media Crítica | Verificar la correcta implementación del atributo `alt` en imágenes esenciales para el contexto del sitio. | 1. Inspeccionar el código fuente de las etiquetas `<img>` decorativas e informativas. | Las imágenes con valor contextual cuentan con descripciones explícitas, permitiendo la accesibilidad universal. | Alta |
