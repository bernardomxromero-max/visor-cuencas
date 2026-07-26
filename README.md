# Mapa Interactivo de Cuencas Hidrográficas de El Salvador

Plataforma interactiva de libre acceso diseñada para la visualización de límites geográficos de regiones, cuencas, subcuencas y microcuencas de El Salvador, así como de su red hídrica, el cálculo de parámetros morfométricos en tiempo real, y la generación de reportes técnicos oficiales exportables en formato PDF.

Desarrollada bajo estándares de ingeniería de software y cartografía digital por un **Especialista en Cuencas Hidrográficas y Programación R**.

---

## 🚀 Enlace de Acceso Libre y Gratuito
Una vez que despliegues este proyecto en tu cuenta de GitHub, estará disponible públicamente en el siguiente enlace:
`https://<tu-usuario-de-github>.github.io/mapa-cuencas-hidrograficas/`

*(Reemplaza `<tu-usuario-de-github>` por tu nombre de usuario real en GitHub).*

---

## 🌟 Características de la Plataforma

1. **Jerarquía Hidrográfica Dinámica**:
   - Visualización y superposición independiente de polígonos de **Regiones Hidrográficas, Cuencas, Subcuencas y Microcuencas**.
   - Redes hídricas detalladas con simbología diferenciada por espesor según su **Orden de Corriente de Strahler** (desde arroyos de cabecera Orden 1 hasta ríos principales Orden 4).

2. **Filtros e Interactividad en Tiempo Real**:
   - Modificación instantánea de capas geográficas desde el panel de control.
   - Filtrado dinámico de ríos según su orden de corriente (Strahler).
   - Eventos de hover (resaltado de contorno y tooltip rápido) y eventos de clic (zoom automático y carga de estadísticas).

3. **Morfometría Avanzada**:
   - Cálculo automático de **Área** (en $km^2$ y Hectáreas) y **Perímetro** ($km$) de las cuencas.
   - Cálculo de la longitud total acumulada de la red fluvial dentro de la cuenca seleccionada.
   - Estimación y visualización del coeficiente de **Densidad de Drenaje** ($D_d$) para diagnóstico de permeabilidad y susceptibilidad a la erosión.

4. **Gráficos Estadísticos Dinámicos**:
   - Gráfico de Barras (Chart.js) de longitudes acumuladas de corrientes fluviales agrupadas por orden de Strahler.
   - Gráfico de Dona (Chart.js) de distribución porcentual de área de las sub-unidades que componen la unidad seleccionada.

5. **Mapas Base (Basemaps)**:
   - *Tema Oscuro* (CartoDB Dark Matter) para optimizar el contraste de los ríos y polígonos.
   - *Satélite* (Esri World Imagery) para visualización de relieve y coberturas reales.
   - *Topográfico* (OpenTopoMap) para análisis de curvas de nivel y pendientes.
   - *Calles/Estándar* (OpenStreetMap) para ubicaciones de referencia.

6. **Exportación de Reportes Técnicos**:
   - Generador automático de reportes profesionales en formato PDF.
   - Incluye membrete oficial, fecha y hora de generación, un código de verificación único generado procedimentalmente, tablas completas de parámetros hidrométricos, capturas vectoriales de los gráficos dinámicos activos y una sección de conclusiones con un diagnóstico hidrológico automatizado basado en el valor de la densidad de drenaje.

---

## 📁 Estructura del Workspace

```text
├── index.html                  # Interfaz y estructura HTML5
├── css/
│   └── styles.css              # Hoja de estilos premium (glassmorphism y modo oscuro)
├── js/
│   ├── data.js                 # Generador procedimental en memoria de los GeoJSON (evita problemas de CORS)
│   ├── charts.js               # Control de gráficos interactivos de Chart.js
│   ├── report.js               # Compilación y exportación de reportes PDF con html2pdf.js
│   └── map.js                  # Control del mapa interactivo de Leaflet
├── scripts/
│   ├── analisis_cuencas.R      # Script de R para procesamiento espacial real en consola de R (sf, dplyr)
│   └── generar_datos.js        # Script opcional en Node.js que ilustra cómo generar las capas geográficas
└── README.md                   # Documentación y guía de despliegue
```

---

## 🛠️ Código en R para Procesamiento de Cuencas (`scripts/analisis_cuencas.R`)

Como programador especialista en R, se incluye en el directorio `scripts/` un código de R estructurado y comentado para realizar el procesamiento espacial de shapefiles reales en tu máquina. El script hace uso del ecosistema espacial de vanguardia de R (`sf` y `tidyverse`):

- **Reproyección Geográfica**: Convierte datos crudos de coordenadas geográficas a proyectadas (ej: UTM EPSG:32618) para asegurar mediciones exactas en metros de área y perímetro.
- **Cálculo de Gravelius**: Calcula el coeficiente de compacidad de Gravelius ($K_c$) para medir la circularidad de la cuenca.
- **Densidad de Drenaje**: Cruza espacialmente la red de ríos con los polígonos de cuencas, sumando las longitudes de los ríos contenidos en cada polígono para calcular la densidad de drenaje.
- **Exportación**: Exporta las capas resultantes a formato GeoJSON en WGS84 (EPSG:4326), listas para ser consumidas en la web.

*Para ejecutar el script, abre tu consola de R o RStudio y corre:*
```R
source("scripts/analisis_cuencas.R")
# Llama a la función principal con tus archivos locales:
resultado <- procesar_datos_hidrograficos("tus_cuencas.geojson", "tus_rios.geojson")
```

---

## 💻 Ejecución Local

Una de las principales ventajas de esta implementación (al almacenar y computar la topología de la cuenca directamente en memoria en `js/data.js`) es que **no requiere un servidor web local para ejecutarse**.
- Simplemente haz **doble clic en el archivo `index.html`** de tu computadora y la aplicación se abrirá en cualquier navegador web moderno con todas sus funciones de mapas, gráficos y reportes funcionando al 100%.

Si prefieres abrirlo desde un servidor web de desarrollo local (por ejemplo, usando VS Code Live Server o Python):
```bash
# Con Python 3
python -m http.server 8000
# Abre en tu navegador: http://localhost:8000
```

---

## ☁️ Guía de Despliegue en GitHub Pages (Paso a Paso)

Para alojar el mapa de forma **gratuita, libre y permanente**:

1. **Crear una cuenta en GitHub** si no posees una (en [github.com](https://github.com)).
2. **Crear un nuevo repositorio público**:
   - Nombre recomendado: `mapa-cuencas-hidrograficas`
   - Déjalo como **Público**.
   - No es necesario inicializarlo con un README, .gitignore o licencia (ya los tienes creados).
3. **Subir los archivos del proyecto**:
   - Si usas la terminal git en tu computadora:
     ```bash
     git init
     git add .
     git commit -m "Initial commit: Mapa de Cuencas Hidrográficas"
     git branch -M main
     git remote add origin https://github.com/<tu-usuario>/mapa-cuencas-hidrograficas.git
     git push -u origin main
     ```
   - *Alternativa rápida sin terminal*: En la página web de tu repositorio recién creado en GitHub, haz clic en el enlace que dice **"uploading an existing file"** (subir un archivo existente), arrastra y suelta todos los archivos y carpetas de este directorio y confirma los cambios (commit).
4. **Habilitar GitHub Pages**:
   - En la interfaz web de tu repositorio en GitHub, ve a la pestaña **Settings** (Configuración) en el menú superior.
   - En el menú lateral izquierdo, en la sección *Code and automation*, haz clic en **Pages**.
   - En la sección *Build and deployment*, bajo la opción *Source*, asegúrate de que esté seleccionado **Deploy from a branch**.
   - Bajo la opción *Branch*, selecciona la rama **main** (o `master`) y la carpeta raíz **`/ (root)`**, luego haz clic en **Save** (Guardar).
5. **Acceder a la Aplicación**:
   - GitHub tardará entre 1 y 2 minutos en compilar la página.
   - Refresca la pestaña de *Pages* en Settings y verás un recuadro verde que dice: *"Your site is live at: https://<tu-usuario>.github.io/mapa-cuencas-hidrograficas/"*.
   - ¡Listo! Copia ese enlace y compártelo de forma libre y gratuita.
