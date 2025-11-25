# 🗺️ Geo-Analyzer: Smart Interaction
## Herramienta Avanzada de Análisis Geográfico y Clustering

**Proyecto de Inteligencia Artificial - Análisis de Datos Espaciales**
📚 **Materia**: Inteligencia Artificial | **Semestre**: 7 | **Año**: 2025

### 👥 Equipo de Desarrollo
- **Eduardo Guerra Bedolla**
- **Angélica Alejandra Arias Santos**
- **Alan Andrey Niño Ramírez**

---

## 📋 Índice de Contenidos

1. [Descripción General](#descripción-general)
2. [Características Principales](#características-principales)
3. [Interfaz de Usuario](#interfaz-de-usuario)
4. [Componentes Técnicos](#componentes-técnicos)
5. [Algoritmos de Clustering](#algoritmos-de-clustering)
6. [Cómo Usar](#cómo-usar)
7. [Especificaciones Técnicas](#especificaciones-técnicas)
8. [Referencias y Dependencias](#referencias-y-dependencias)

---

## 🎯 Descripción General

**Geo-Analyzer** es una herramienta web interactiva para el análisis de datos geográficos mediante algoritmos de clustering. Está diseñada específicamente para trabajar con datos de **AGEBs (Áreas Geoestadísticas Básicas)** de México y permite:

- 🗺️ Visualización de puntos geográficos en un mapa interactivo
- 🤖 Aplicación de 3 algoritmos de clustering diferentes
- 📊 Análisis estadístico detallado de grupos
- 🔍 Exploración interactiva de variables
- 💾 Guardado de zonas y análisis
- 🎨 Visualización mediante polígonos de Voronoi y envolventes convexas

### 🎓 Caso de Uso Principal

Analizar y agrupar puntos geográficos de AGEBs por proximidad y similitud de variables socioeconómicas (población, vivienda, educación, etc.) para identificar zonas con características similares.

---

## ✨ Características Principales

### 1. 📂 Carga de Datos Flexible
- **Carga de Puntos**: Archivo CSV con columnas de Latitud/Longitud y variables
- **Carga de Metadatos**: CSV opcional con nombres descriptivos de variables
- **Detección automática** de columnas geográficas
- Soporte para variables múltiples (X, Z, P)

### 2. 🤖 Tres Algoritmos de Clustering
- **K-Means**: Algoritmo clásico y rápido
- **K-Medoids**: Usa puntos reales como centros (más resistente a outliers)
- **PAM**: Partitioning Around Medoids (variante optimizada)

### 3. 🗺️ Visualización Avanzada
- **Mapa base oscuro** (CartoDB) con Leaflet.js
- **Circulos de puntos** con codificación por color por cluster
- **Polígonos de Voronoi** para delimitar zonas
- **Envolventes convexas** para precisión en bordes
- **Iconos especiales** para puntos con datos faltantes (rojo)
- **Capas desmontables** para controlar visibilidad

### 4. 📊 Análisis Estadístico
- **Inspector de puntos**: Detalles completos de cada punto
- **Ranking de variables**: Ordenamiento por valor agregado
- **Estadísticas de grupos**: Promedio, total y % global
- **Identificación de características dominantes**: Top 3 variables por grupo

### 5. 🎯 Selección y Filtrado
- **Selección múltiple de grupos**: Click en cards para seleccionar/deseleccionar
- **Previsualización (Hover)**: Revelar grupos al pasar el mouse
- **Dimming inteligente**: Oscurece grupos no seleccionados
- **Filtrado de datos faltantes**: Opción para incluir/excluir datos incompletos

### 6. 💾 Gestión de Capas
- **Guardar zonas**: Almacenar grupos como capas personalizadas
- **Biblioteca de capas**: Acceso rápido a análisis guardados
- **Persistencia**: LocalStorage para mantener datos entre sesiones
- **Toggle de visibilidad**: Mostrar/ocultar capas guardadas

---

## 🖥️ Interfaz de Usuario

### Diseño General
```
┌─────────────────────────────────────────────────────┐
│                   Geo-Analyzer                      │
├──────────────────────┬──────────────────────────────┤
│                      │                              │
│   PANEL IZQUIERDO    │       MAPA INTERACTIVO      │
│   (Controles)        │       (Leaflet)              │
│                      │                              │
│  1. Carga de datos   │    • Zoom/Pan               │
│  2. Capas/Vis        │    • Puntos coloreados      │
│  3. Algoritmos       │    • Polígonos/Voronoi      │
│  4. Variables        │    • Leyenda                │
│  5. Resultados       │    • PopUps                 │
│  6. Guardados        │                              │
│                      │                              │
└──────────────────────┴──────────────────────────────┘

Modales flotantes (superpuestos):
├─ Detail Modal (Detalles de puntos) - Top Right
├─ Ranking Modal (Variables) - Top Center-Left
└─ Stats Modal (Estadísticas) - Top Center
```

### Secciones del Panel Izquierdo

#### 1️⃣ **Datos de Origen**
- Input para cargar CSV de puntos
- Input para cargar CSV de metadatos (variables)
- Estados visuales de carga

#### 2️⃣ **Capas y Visualización**
Checkboxes para controlar:
- ✅ Mostrar Puntos
- ✅ Mostrar Zonas
- ✅ Puntos Incompletos (rojo)

#### 3️⃣ **Configuración de Algoritmos**
- Selector de método (K-Means, K-Medoids, PAM)
- Slider para cantidad de grupos (K: 2-20)
- Botón "Ejecutar Análisis" con loader

#### 4️⃣ **Explorador de Variables**
- Lista de variables disponibles
- Click para ver ranking por variable
- Aparece después del análisis

#### 5️⃣ **Resultados / Grupos**
- Cards para cada grupo
- Mostrando: ID, cantidad de puntos, características dominantes
- Botones para estadísticas y guardado
- Multi-selección mediante click

#### 6️⃣ **Biblioteca (Guardados)**
- Listado de zonas guardadas
- Toggle de visibilidad (ojo)
- Botón de eliminación
- Fecha de guardado

---

## 🔧 Componentes Técnicos

### Frontend Stack
```
HTML5 + Tailwind CSS (Estilos)
├─ Leaflet.js (Mapas)
├─ Turf.js (Geometría)
├─ React 19.2 (Opcional, en package.json)
└─ Vanilla JS (Lógica principal)
```

### Librerías Externas

| Librería | Versión | Propósito |
|----------|---------|----------|
| **Leaflet** | 1.9.4 | Rendering de mapas interactivos |
| **Turf.js** | 6 | Cálculos geométricos (Voronoi, buffer, intersect) |
| **Tailwind CSS** | Latest | Framework de estilos |
| **CartoDB** | - | Tiles del mapa base oscuro |

### Estructura de Datos

#### Punto (Point Object)
```javascript
{
  id: "1",                    // ID único
  lat: 19.4326,              // Latitud
  lng: -99.1332,             // Longitud
  features: [123, 456, ...], // Array de variables numéricas
  featureData: {             // Objeto con nombres de variables
    "X000": 123,
    "Z045": 456,
    ...
  },
  cluster: 0,                // ID de cluster (-1 si sin asignar)
  hasMissing: false          // ¿Tiene datos faltantes?
}
```

#### Grupo (Group Object)
```javascript
{
  id: 0,                     // ID del grupo
  count: 42,                 // Cantidad de puntos
  vars: { "X000": 123, ... }, // Variables agregadas
  dominant: [                // Top 3 características
    {
      key: "X000",
      val: 123,
      diff: 0.45,            // % de diferencia respecto al promedio
      name: "Población"
    },
    ...
  ]
}
```

#### Capa Guardada (SavedLayer)
```javascript
{
  id: 1732396800000,         // Timestamp
  name: "Zona Centro",       // Nombre descriptivo
  date: "24/11/2025 14:30",  // Fecha de creación
  count: 42,                 // Cantidad de puntos
  points: [                  // Puntos que componen la zona
    { id: "1", lat, lng },
    ...
  ]
}
```

---

## 🤖 Algoritmos de Clustering

### 1️⃣ K-Means (Estándar)

**Descripción**: Algoritmo clásico no jerárquico que divide los datos en K grupos minimizando la varianza.

**Proceso**:
1. Inicializa K centroides aleatoriamente (usando k-means++)
2. Asigna cada punto al centroide más cercano
3. Recalcula centroides como promedio de puntos asignados
4. Repite hasta convergencia o máximo de iteraciones (30)

**Ventajas**:
- ✅ Muy rápido y eficiente
- ✅ Funciona bien con espacios grandes
- ✅ Determinístico

**Desventajas**:
- ❌ Sensible a outliers
- ❌ Asume clusters esféricos
- ❌ Requiere especificar K

**Complejidad**: O(n*k*t) donde t=iteraciones

```javascript
// En código:
const kMeans = (data, k, maxIterations = 30) => {
  // Inicializa centroides
  let centroids = [data[Math.floor(Math.random() * data.length)].features];
  for (let i = 1; i < k; i++) {
    // k-means++ para inicialización mejor
    ...
  }
  // Itera hasta convergencia
  while (changed && iter < maxIterations) {
    // Asigna puntos al centroide más cercano
    // Recalcula centroides
    ...
  }
  return { assignments };
}
```

### 2️⃣ K-Medoids (Centros Reales)

**Descripción**: Similar a K-Means pero usa puntos reales (medoids) como centros en lugar de promedios.

**Proceso**:
1. Selecciona K puntos aleatorios como medoids iniciales
2. Asigna cada punto al medoid más cercano
3. Para cada cluster, encuentra el punto que minimiza distancia total
4. Repite hasta convergencia (máximo 20 iteraciones)

**Ventajas**:
- ✅ Menos sensible a outliers
- ✅ Usa puntos reales (interpretable)
- ✅ Mejor con datos no métricos

**Desventajas**:
- ❌ Más lento que K-Means
- ❌ Computacionalmente costoso

**Complejidad**: O(n²*t)

```javascript
const kMedoids = (data, k, maxIterations = 20) => {
  // Selecciona K puntos aleatorios como medoids
  let medoids = [];
  while(medoids.length < k) {
    let r = Math.floor(Math.random() * data.length);
    if(!medoids.includes(r)) medoids.push(r);
  }
  // Itera optimizando
  while(changed && iter < maxIterations) {
    // Asigna a medoid más cercano
    // Busca mejor medoid por cluster
    ...
  }
  return { assignments };
}
```

### 3️⃣ PAM (Partitioning Around Medoids)

**Descripción**: Variante optimizada de K-Medoids con búsqueda local más eficiente.

**Proceso**:
1. Ejecuta K-Medoids con 5 iteraciones
2. Realiza búsqueda local (examina candidatos)
3. Mantiene las mejores soluciones

**Ventajas**:
- ✅ Balance entre precisión y velocidad
- ✅ Mejor que K-Medoids puro para datasets grandes

**Desventajas**:
- ❌ Puede quedar en mínimos locales

```javascript
const pamAlgorithm = (data, k) => {
  let res = kMedoids(data, k, 5);  // K-Medoids optimizado
  return res;
}
```

### Normalización de Datos

Para hacer comparables variables con diferentes escalas:

```javascript
// Normalización Z-score (estandarización)
const means = [];    // Promedio de cada variable
const stds = [];     // Desv. estándar de cada variable

// Normaliza: (valor - promedio) / desv_est
const normData = data.map(d => {
  const fNorm = features.map((v, i) => 
    (v - means[i]) / stds[i]
  );
  // Multiplica coordenadas geográficas por factor
  // Para dar más peso a la proximidad geográfica
  fNorm[latIdx] *= geoMultiplier;   // 1000x
  fNorm[lngIdx] *= geoMultiplier;
  return fNorm;
});
```

**Factor Geográfico**: Las coordenadas se multiplican por 1000 para dar más peso a la proximidad espacial que a las variables socioeconómicas.

---

## 📊 Análisis Estadístico

### Generación de Estadísticas

```javascript
const generateStats = (data, k) => {
  // Crea grupos vacíos
  const groups = Array.from({length: k}, (_, i) => ({
    id: i,
    count: 0,           // Cantidad de puntos
    vars: {},           // Variables agregadas (suma)
    dominant: []        // Top 3 características
  }));

  // Agrupa datos
  data.forEach(p => {
    if(p.cluster !== -1) {
      groups[p.cluster].count++;
      // Suma variables
      Object.entries(p.featureData).forEach(([key, val]) => {
        groups[p.cluster].vars[key] += val;
      });
    }
  });

  // Calcula promedios por grupo
  groups.forEach(g => {
    if(g.count > 0) {
      Object.keys(g.vars).forEach(k => {
        g.vars[k] /= g.count;  // Promedio
      });
    }
  });

  // Identifica características dominantes (Top 3)
  groups.forEach(g => {
    g.dominant = Object.entries(g.vars).map(([key, val]) => {
      const globalAvg = globalAvg[key] || 1;
      const diff = (val - globalAvg) / globalAvg;  // % de diferencia
      return { key, val, diff, name: state.metaData[key] || key };
    }).sort((a,b) => b.diff - a.diff).slice(0, 3);
  });

  return { groups, total };
}
```

### Métricas Calculadas

| Métrica | Descripción | Fórmula |
|---------|-------------|---------|
| **Conteo** | Puntos en el grupo | COUNT(puntos) |
| **Promedio** | Media de cada variable | SUM(var) / COUNT |
| **% Global** | Proporción del total | (SUM_grupo / SUM_global) * 100 |
| **Diferencia** | Desviación vs promedio | (val_grupo - val_global) / val_global |

---

## 🗺️ Visualización Geométrica

### Poligonos y Envolventes

#### Envolvente Convexa (Convex Hull)
```javascript
const shape = turf.convex(featureCollection);
// Polígono convexo que contiene todos los puntos
```

#### Cóncava (Concave Hull)
```javascript
const shape = turf.concave(featureCollection, {
  units: 'kilometers',
  maxEdge: variableDepth
});
// Polígono más ajustado a la forma real de los datos
```

#### Buffer (Área de Influencia)
```javascript
const buffered = turf.buffer(points, 0.1, {
  units: 'kilometers'
});
// Crea un área circular alrededor de los puntos
```

#### Voronoi (Polígonos de Proximidad)
```javascript
const voronoi = turf.voronoi(centroids, {
  bbox: [minLng, minLat, maxLng, maxLat]
});
// Divide el espacio en polígonos de proximidad
```

#### Intersección (Combinación)
```javascript
const intersection = turf.intersect(hull, voronoiPoly);
// Combina envolvente + Voronoi para mejor precisión
```

### Lógica de Renderización

```javascript
if (state.view.zones && state.clusters.length > 0) {
  // 1. Calcula envolvente convexa/cóncava
  let shape = calculatePreciseHull(turfPoints);
  
  // 2. Calcula polígonos de Voronoi
  const voronoiPolys = {};
  const voronoi = turf.voronoi(centroids, {bbox: bbox});
  
  // 3. Intersecta envolvente + Voronoi
  const finalShape = turf.intersect(shape, voronoiPoly);
  
  // 4. Renderiza en mapa
  L.geoJSON(finalShape, {
    style: {
      color: clusterColor,
      fillOpacity: isDimmed ? 0.05 : 0.4
    }
  }).addTo(state.zonesLayer);
}
```

---

## 🎯 Cómo Usar

### Paso 1: Cargar Datos

1. Abre `index.html` en un navegador web
2. En la sección **"Datos de Origen"**:
   - Click en **"Cargar Puntos (.csv)"**
   - Selecciona tu archivo CSV con:
     - Columnas `Latitude` y `Longitude` (o variaciones)
     - Variables numéricas (X000, Z045, etc.)

### Paso 2: (Opcional) Cargar Metadatos

3. Click en **"Variables (Opcional)"**
4. Selecciona CSV con formato:
   ```
   Código,Descripción
   X000,Población Total
   Z045,Viviendas Particulares
   ...
   ```

### Paso 3: Configurar Análisis

5. En **"Algoritmos"**:
   - Elige método: K-Means, K-Medoids, o PAM
   - Ajusta **K** (cantidad de grupos): slider 2-20
   - Lee descripción de precisión

### Paso 4: Ejecutar Análisis

6. Click en **"Ejecutar Análisis"**
   - Espera a que se complete
   - Se mostrarán los resultados

### Paso 5: Explorar Resultados

7. **Cards de Grupos**: Muestra cada grupo con características
8. **Botón de Estadísticas** (📊): Ver detalle del grupo
9. **Botón de Guardar** (💾): Almacenar zona
10. **Click en Card**: Seleccionar/deseleccionar grupo
11. **Hover en Card**: Previsualizar sin seleccionar

### Paso 6: Explorar Variables

12. Abre **"Ranking por Variable"**
13. Click en variable para ver top grupos
14. Los números muestran suma total en cada grupo
15. % Global muestra su importancia

### Paso 7: Guardar y Comparar

16. Las zonas guardadas aparecen en **"Guardados"**
17. Toggle del ojo para mostrar/ocultar
18. Botón X para eliminar
19. Se guardan en LocalStorage del navegador

---

## 🔍 Caracteristicas Avanzadas

### Selección Múltiple de Grupos

**Lógica de Visibilidad (Dimming)**:

```
Estado 1: Sin selección
├─ Todos los grupos visibles
├─ Hover en grupo → Se destaca
└─ Resto dimmed

Estado 2: Con selección (1+ grupos)
├─ Solo seleccionados visibles
├─ El resto dimmed al 5% de opacidad
└─ Hover en ranking → Previsualiza sin seleccionar
```

### Datos Faltantes

- **Rojo**: Puntos con datos incompletos
- **Checkbox**: Mostrar/ocultar
- **Opción en análisis**: Incluir o excluir en clustering

### Persistencia Local

Datos guardados en **LocalStorage** del navegador:
- `geo_meta`: Metadatos de variables
- `geo_layers`: Zonas guardadas

```javascript
// Guardar
localStorage.setItem('geo_layers', JSON.stringify(state.savedLayers));

// Cargar
const saved = localStorage.getItem('geo_layers');
if(saved) state.savedLayers = JSON.parse(saved);
```

---

## 🎨 Paleta de Colores

```javascript
const clusterColors = [
  '#EF4444',  // Rojo (datos faltantes)
  '#3B82F6',  // Azul
  '#10B981',  // Verde
  '#F59E0B',  // Ámbar
  '#8B5CF6',  // Púrpura
  '#EC4899',  // Rosa
  '#6366F1',  // Índigo
  '#14B8A6',  // Verde Teal
  '#F97316',  // Naranja
  '#84CC16'   // Lima
];
```

Cicla entre estos colores: `clusterColors[clusterId % 10]`

---

## 📐 Especificaciones Técnicas

### Requerimientos del Navegador

- **Moderno**: ES6+, LocalStorage, FileReader
- **Soporte**: Chrome, Firefox, Safari, Edge (últimas versiones)
- **Resolución recomendada**: 1920x1080 o superior
- **RAM**: 100-500MB según tamaño de dataset

### Límites y Performance

| Parámetro | Límite | Notas |
|-----------|--------|-------|
| Puntos | < 10,000 | Rendimiento óptimo ~5000 |
| Clusters (K) | 2-20 | Slider configurable |
| Variables | < 100 | Sin límite estricto |
| Iteraciones K-Means | 30 | Fijo en código |
| Iteraciones K-Medoids | 20 | Fijo en código |

### Distancia Euclidiana

```javascript
const euclideanDistance = (a, b) => 
  Math.sqrt(
    a.reduce((sum, val, i) => 
      sum + Math.pow(val - b[i], 2), 0
    )
  );
```

Usado en todos los algoritmos para medir proximidad.

---

## 📚 Referencias y Dependencias

### Librerías CDN

```html
<!-- Tailwind CSS -->
<script src="https://cdn.tailwindcss.com"></script>

<!-- Leaflet (Mapas) -->
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>

<!-- Turf.js (Geometría) -->
<script src="https://unpkg.com/@turf/turf@6/turf.min.js"></script>
```

### Recursos Externos

- **CartoDB**: Tiles del mapa `https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png`
- **Leaflet Docs**: https://leafletjs.com/
- **Turf.js Docs**: https://turfjs.org/

### Tecnologías Core

| Tecnología | Versión | Uso |
|------------|---------|-----|
| HTML5 | - | Estructura |
| CSS3 | - | Estilos base |
| Tailwind | Latest | Framework CSS |
| Vanilla JS | ES6+ | Lógica principal |
| Leaflet | 1.9.4 | Mapas |
| Turf.js | 6 | Cálculos geo |

---

## 🚀 Mejoras Futuras

### Posibles Enhancements

1. **Exportación**
   - Descargar resultados como GeoJSON
   - Exportar clusters como shapefile
   - Generar reportes PDF

2. **Algoritmos Adicionales**
   - DBSCAN (clustering por densidad)
   - Hierarchical clustering (dendrogramas)
   - Fuzzy C-Means (clustering difuso)

3. **Análisis Avanzados**
   - PCA (Análisis de Componentes Principales)
   - Correlación espacial
   - Interpolación kriging

4. **UI/UX**
   - Drag-and-drop de archivos
   - Atajos de teclado
   - Temas día/noche
   - Responsive mobile

5. **Performance**
   - Web Workers para cálculos
   - Clustering de tiles para mapas grandes
   - Cache de resultados

---

## 📞 Soporte y Documentación

### Formato de Archivo CSV Esperado

**Puntos**:
```csv
ID,Latitude,Longitude,X000,X002,Z045,Z048,...
1,19.4326,-99.1332,123,456,789,012,...
2,19.4327,-99.1333,124,457,790,013,...
```

**Metadatos** (opcional):
```csv
Código,Descripción
X000,Población Total
X002,Población Hombres
Z045,Viviendas Particulares
```

### Troubleshooting

**¿No carga mi archivo?**
- ✅ Verifica que tenga columnas `Latitude` y `Longitude`
- ✅ Usa comas como separador
- ✅ Sin caracteres especiales en nombres

**¿Lento el análisis?**
- ✅ Reduce cantidad de puntos
- ✅ Filtra datos faltantes
- ✅ Aumenta K moderadamente

**¿No se guardan datos?**
- ✅ Activa LocalStorage en navegador
- ✅ Borra cache si hay problemas
- ✅ Intenta en modo normal (no privado)

---

## 📝 Notas de Versión

**Versión 1.0** - 24/11/2025
- ✅ Tres algoritmos de clustering
- ✅ Visualización con Voronoi + Hull
- ✅ Multi-selección de grupos
- ✅ Explorador de variables
- ✅ Persistencia en LocalStorage
- ✅ Interfaz de 3 modales

---

## 👨‍💻 Equipo de Desarrollo

**Desarrolladores**:
- 🔹 **Eduardo Guerra Bedolla**
- 🔹 **Angélica Alejandra Arias Santos**
- 🔹 **Alan Andrey Niño Ramírez**

Desarrollado como herramienta de análisis de AGEBs para **Análisis Espacial y Clustering mediante Inteligencia Artificial** - Proyecto académico de la materia **Inteligencia Artificial - Semestre 7**

**Última actualización**: 24 de noviembre de 2025

---

## 📄 Licencia

Proyecto educativo de análisis geográfico. Libre para uso académico.

© 2025 - Equipo de Análisis de Datos Espaciales

---

## 🎓 Conceptos Clave

### AGEBs (Áreas Geoestadísticas Básicas)
Unidades territoriales del INEGI para recopilación estadística en México.

### Clustering
Técnica de ML no supervisada para agrupar datos similares.

### Voronoi
Diagrama de proximidad: cada región asignada al punto más cercano.

### K-Means / K-Medoids
Algoritmos de partición que dividen datos en K clusters.

### Normalización
Escalar variables para que estén en rango comparable.

---

**¡Usa Geo-Analyzer para descubrir patrones espaciales en tus datos geográficos!** 🗺️✨
