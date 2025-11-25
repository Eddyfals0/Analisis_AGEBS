# 📊 Análisis de Datos Geográficos con Algoritmos de Clustering

## 📋 Descripción del Proyecto

Este proyecto implementa análisis de clustering (agrupamiento) sobre datos geográficos de la zona metropolitana de México y Toluca. Utiliza tanto algoritmos jerárquicos como no jerárquicos para identificar patrones espaciales y agrupar puntos geográficos similares.

## 📁 Archivos del Proyecto

### Datos de Entrada

- **`gdataMexico.txt`**: 5,087 puntos con coordenadas geográficas en la zona metropolitana de México
- **`gdataToluca.txt`**: 469 puntos con coordenadas geográficas en la zona de Toluca
- **`disimilitudMexico.txt`**: Matriz de distancias entre todos los puntos geográficos

### Scripts de Análisis

- **`analizar_matriz.py`**: Análisis completo de la matriz de disimilitud y ejemplos de clustering
- **`analizar_matriz_disimilitud.py`**: Análisis detallado de la estructura de la matriz
- **`resumen_explicacion.py`**: Explicación completa de conceptos y metodología
- **`grafica.py`**: Visualización de datos geográficos con matplotlib

## 🗺️ ¿Qué son las Coordenadas Geográficas?

### Definición
Las coordenadas geográficas son un sistema de referencia que permite ubicar cualquier punto en la superficie de la Tierra mediante dos valores:

- **Longitud (Longitude)**: Posición este-oeste
  - Rango: -180° a +180°
  - Valores negativos = Oeste (como México)
  - Valores positivos = Este

- **Latitud (Latitude)**: Posición norte-sur
  - Rango: -90° a +90°
  - Valores positivos = Norte (como México)
  - Valores negativos = Sur

### En este Proyecto
- **gdataMexico.txt**: Puntos en la Ciudad de México y área metropolitana
- **gdataToluca.txt**: Puntos en Toluca y alrededores
- Estas coordenadas se utilizaron para calcular las distancias en la matriz de disimilitud

## 📊 ¿Qué es una Matriz de Distancia/Disimilitud?

### Definición
Una matriz de distancia es una tabla cuadrada donde cada elemento representa la distancia entre dos puntos de datos.

### Propiedades
- **Simétrica**: `distancia(i,j) = distancia(j,i)`
- **Diagonal cero**: `distancia(i,i) = 0`
- **Desigualdad triangular**: `distancia(i,j) ≤ distancia(i,k) + distancia(k,j)`

### Ejemplo Visual
```
    A    B    C
A   0    5    8
B   5    0    3
C   8    3    0
```

**Interpretación:**
- Distancia de A a B = 5 unidades
- Distancia de A a C = 8 unidades
- Distancia de B a C = 3 unidades

### Estructura de la Matriz en el Proyecto
- **Dimensiones**: 5,087 × 5,087 puntos
- **Total de elementos**: 25,883,569 distancias
- **Formato**: Primera fila contiene índices, resto contiene distancias
- **Unidades**: Probablemente en kilómetros o metros

## 🤖 ¿Qué es Clustering (Agrupamiento)?

### Definición
El clustering es una técnica de aprendizaje no supervisado que agrupa datos similares en clusters (grupos) basándose en sus características comunes.

### Objetivo
- Identificar patrones ocultos en los datos
- Agrupar elementos similares
- Reducir la complejidad de grandes conjuntos de datos
- Descubrir estructura inherente en los datos

### Aplicaciones en Geografía
- **Análisis urbano**: Identificar barrios o zonas con características similares
- **Planificación territorial**: Agrupar áreas por tipo de uso de suelo
- **Epidemiología**: Identificar clusters de enfermedades
- **Marketing**: Segmentar mercados geográficos

## 🌳 Algoritmos Jerárquicos

### Características
- Crean un árbol de agrupaciones (dendrograma)
- No requieren especificar el número de clusters de antemano
- Proporcionan una jerarquía completa de agrupaciones
- Permiten "cortar" el árbol en cualquier nivel

### Tipos

#### 1. Aglomerativo (Bottom-up)
- **Inicio**: Cada punto es un cluster individual
- **Proceso**: Combina iterativamente los clusters más cercanos
- **Final**: Todos los puntos en un solo cluster

#### 2. Divisivo (Top-down)
- **Inicio**: Todos los puntos en un cluster
- **Proceso**: Divide recursivamente los clusters
- **Final**: Cada punto es un cluster individual

### Métodos de Enlace

#### Single Linkage
- **Distancia**: Mínima entre cualquier par de puntos de dos clusters
- **Ventaja**: Puede detectar clusters de formas irregulares
- **Desventaja**: Sensible al ruido y outliers

#### Complete Linkage
- **Distancia**: Máxima entre cualquier par de puntos de dos clusters
- **Ventaja**: Produce clusters compactos y esféricos
- **Desventaja**: Sensible a outliers

#### Average Linkage
- **Distancia**: Promedio de todas las distancias entre puntos de dos clusters
- **Ventaja**: Balance entre single y complete linkage
- **Desventaja**: Computacionalmente más costoso

#### Ward Linkage
- **Criterio**: Minimiza la varianza dentro de los clusters
- **Ventaja**: Produce clusters de tamaño similar
- **Desventaja**: Asume clusters esféricos

### Ventajas
- ✅ No requiere especificar el número de clusters
- ✅ Proporciona jerarquía completa
- ✅ Visualización clara con dendrogramas
- ✅ Determinístico (mismos resultados con mismos datos)

### Desventajas
- ❌ Computacionalmente costoso O(n³)
- ❌ Sensible a outliers
- ❌ No es reversible
- ❌ Difícil de escalar a grandes datasets

## 🎯 Algoritmos No Jerárquicos

### Características
- Asignan cada punto a un cluster específico
- Requieren especificar el número de clusters (k)
- Más eficientes computacionalmente
- No proporcionan jerarquía

### Algoritmos Principales

#### K-Means
**Funcionamiento:**
1. Inicializa k centroides aleatoriamente
2. Asigna cada punto al centroide más cercano
3. Recalcula centroides como promedio de puntos asignados
4. Repite hasta convergencia

**Ventajas:**
- ✅ Rápido y eficiente O(nkt)
- ✅ Funciona bien con grandes datasets
- ✅ Simple de implementar

**Desventajas:**
- ❌ Requiere especificar k
- ❌ Sensible a inicialización
- ❌ Asume clusters esféricos
- ❌ Sensible a outliers

#### K-Medoids (PAM)
**Funcionamiento:**
- Similar a K-Means pero usa puntos reales (medoids) como centroides
- Minimiza suma de distancias a medoids

**Ventajas:**
- ✅ Menos sensible a outliers que K-Means
- ✅ Funciona con cualquier métrica de distancia

**Desventajas:**
- ❌ Más costoso computacionalmente
- ❌ Requiere especificar k

#### DBSCAN
**Funcionamiento:**
- Agrupa puntos densos
- Identifica outliers como ruido
- No requiere especificar número de clusters

**Parámetros:**
- **eps**: Distancia máxima entre puntos
- **minPts**: Número mínimo de puntos para formar cluster

**Ventajas:**
- ✅ No requiere especificar número de clusters
- ✅ Identifica outliers
- ✅ Puede encontrar clusters de forma irregular

**Desventajas:**
- ❌ Sensible a parámetros eps y minPts
- ❌ Dificultad con clusters de densidad variable

### Ventajas Generales
- ✅ Eficientes computacionalmente
- ✅ Escalables a grandes datasets
- ✅ Menos sensibles a outliers (excepto K-Means)

### Desventajas Generales
- ❌ Requieren especificar número de clusters (excepto DBSCAN)
- ❌ Pueden quedar atrapados en mínimos locales
- ❌ Asumen formas específicas de clusters

## 🔧 Implementación en el Proyecto

### Algoritmo Jerárquico
```python
# Usando la matriz de disimilitud
from scipy.cluster.hierarchy import linkage, dendrogram
from scipy.spatial.distance import squareform

# Convertir matriz a formato condensado
distances = squareform(matriz_disimilitud)
linkage_matrix = linkage(distances, method='ward')
dendrogram(linkage_matrix)
```

### Algoritmo No Jerárquico
```python
# Usando coordenadas geográficas
from sklearn.cluster import KMeans
from sklearn.preprocessing import StandardScaler

# Preparar datos
X = coordenadas[['Longitude', 'Latitude']].values
scaler = StandardScaler()
X_scaled = scaler.fit_transform(X)

# Aplicar K-Means
kmeans = KMeans(n_clusters=5, random_state=42)
clusters = kmeans.fit_predict(X_scaled)
```

## 📈 Métricas de Evaluación

### Para Clustering Jerárquico
- **Cophenetic Correlation**: Mide qué tan bien el dendrograma preserva las distancias originales
- **Silhouette Analysis**: Evalúa calidad de clusters en diferentes niveles de corte

### Para Clustering No Jerárquico
- **Inertia**: Suma de cuadrados de distancias a centroides
- **Silhouette Score**: Mide cohesión intra-cluster y separación inter-cluster
- **Davies-Bouldin Index**: Relación entre dispersión intra-cluster y separación

## 🚀 Instalación y Uso

### Requisitos
```bash
pip install numpy pandas matplotlib scikit-learn scipy seaborn
```

### Ejecución
```bash
# Análisis completo
python analizar_matriz.py

# Análisis detallado de matriz
python analizar_matriz_disimilitud.py

# Explicación de conceptos
python resumen_explicacion.py

# Visualización
python grafica.py
```

## 📊 Resultados Esperados

### Clustering Jerárquico
- **Dendrogramas**: Visualización de jerarquía de agrupaciones
- **Corte óptimo**: Número de clusters recomendado
- **Interpretación**: Patrones de agrupación geográfica

### Clustering No Jerárquico
- **Mapas de clusters**: Visualización de grupos en espacio geográfico
- **Centroides**: Ubicaciones centrales de cada cluster
- **Análisis comparativo**: Rendimiento con diferentes valores de k

## 🎯 Objetivos del Análisis

1. **Identificar patrones espaciales** en la distribución de puntos
2. **Agrupar ubicaciones similares** por proximidad geográfica
3. **Comparar métodos** jerárquicos vs no jerárquicos
4. **Interpretar resultados** en contexto geográfico y urbano
5. **Evaluar calidad** de las agrupaciones obtenidas

## 📚 Referencias

- [Scikit-learn Clustering](https://scikit-learn.org/stable/modules/clustering.html)
- [SciPy Hierarchical Clustering](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html)
- [Geographic Data Analysis](https://geopandas.org/)
- [Spatial Analysis Techniques](https://www.esri.com/en-us/what-is-gis/spatial-analysis)

## 👥 Contribuciones

Este proyecto es parte de un análisis académico de datos geográficos. Para contribuciones o mejoras, por favor contactar al autor.

## 📄 Licencia

Este proyecto es para fines educativos y de investigación académica.

---

**Nota**: Este análisis utiliza datos geográficos reales de México y Toluca para demostrar técnicas de clustering espacial en un contexto urbano real.

