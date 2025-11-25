# 📁 Estructura del Proyecto - Análisis de AGEBs de México

## 🎯 Descripción General

Proyecto de análisis de datos geográficos con algoritmos de clustering (jerárquico y no jerárquico) sobre datos de AGEBs (Áreas Geoestadísticas Básicas) de México y Toluca.

---

## 📂 Estructura de Carpetas

```
Analisis_AGEBS/
│
├── 📁 docs/                           # 📚 Documentación
│   ├── README.md                      # Guía completa del proyecto
│   └── resumen_analisis_datos.md      # Análisis detallado de datos
│
├── 📁 data/                           # 📊 Datos
│   ├── raw/                           # Datos originales sin procesar
│   │   ├── CodigosAGEBsMexico/        # Mapeo de IDs a códigos AGEB (5,087)
│   │   ├── CtablaMex_Entero/          # Tabla alternativa de variables (58 cols)
│   │   ├── gdataMexico.txt            # Coordenadas geográficas México (5,087)
│   │   └── gdataToluca.txt            # Coordenadas geográficas Toluca (469)
│   │
│   └── processed/                     # Datos procesados y análisis
│       ├── tablaMexicoVar/            # Variables socioeconómicas (57 variables)
│       ├── informacion_censal/        # Información censal procesada
│       ├── puntos_con_variables.csv   # Puntos geográficos + variables
│       ├── puntos_geograficos_con_codigos.csv  # Coordenadas con códigos AGEB
│       ├── coords_hier_k8.csv         # Resultados clustering jerárquico (k=8)
│       ├── tabla-completa-toluca-coordenadas-y-variables.csv  # Toluca completa
│       └── puntos_faltantes_tablaMexicoVar.csv  # Análisis de datos faltantes
│
├── 📁 results/                        # 📈 Resultados y Reportes
│   ├── jerarquico_k8_all.png          # Dendrograma clustering jerárquico
│   ├── kmeans_clusters_K8.png         # Mapa de clusters K-Means (k=8)
│   └── reporte_datos_faltantes.txt    # Informe de valores faltantes
│
├── 📁 src/                            # 🔧 Configuración y Frontend
│   ├── index.html                     # Página web principal
│   ├── package.json                   # Dependencias Node.js (React)
│   ├── package-lock.json              # Lock file de dependencias
│   └── requirements.txt               # Dependencias Python
│
├── .git/                              # Control de versiones Git
├── .gitignore                         # Archivos ignorados por Git
├── __pycache__/                       # Cache de Python (autogenerado)
├── node_modules/                      # Paquetes Node.js (autogenerado)
└── INDEX.md                           # Este archivo 👈
```

---

## 📋 Descripción de Carpetas

### 📚 `docs/` - Documentación
- **README.md**: Guía completa del proyecto con conceptos de clustering, algoritmos, implementación
- **resumen_analisis_datos.md**: Análisis profundo de los datos, relaciones entre archivos, variables, correlaciones

### 📊 `data/raw/` - Datos Crudos
Datos geográficos originales sin procesar:
- **CodigosAGEBsMexico**: 5,087 códigos AGEB con IDs numéricos
- **CtablaMex_Entero**: Tabla de 58 variables por AGEB (formato alternativo)
- **gdataMexico.txt**: 5,087 puntos con coordenadas (Longitude, Latitude)
- **gdataToluca.txt**: 469 puntos de Toluca con coordenadas

### 📈 `data/processed/` - Datos Procesados
Resultados de transformaciones y análisis:
- **tablaMexicoVar**: 57 variables socioeconómicas por AGEB
- **informacion_censal**: Información procesada del censo
- **puntos_con_variables.csv**: Datos fusionados (coordenadas + variables)
- **coords_hier_k8.csv**: Resultados del clustering jerárquico con 8 clusters
- **Archivos CSV**: Múltiples formatos de datos procesados

### 📊 `results/` - Resultados
Imágenes y reportes del análisis:
- **jerarquico_k8_all.png**: Dendrograma del clustering jerárquico
- **kmeans_clusters_K8.png**: Visualización de clusters K-Means
- **reporte_datos_faltantes.txt**: Informe de datos faltantes

### 🔧 `src/` - Configuración
- **index.html**: Interfaz web
- **package.json**: Dependencias de Node.js (React 19.2)
- **requirements.txt**: Dependencias de Python (numpy, pandas, scipy, matplotlib, scikit-learn, etc.)

---

## 🔗 Relaciones entre Datos

```
CodigosAGEBsMexico (5,087 AGEBs)
       ↓ (ID numérico)
   gdataMexico.txt (5,087 coordenadas)
       ↓ (mapeo por código)
   tablaMexicoVar (4,925 AGEBs con 57 variables)
       ↓ (alternativa)
   CtablaMex_Entero (4,924 registros con 58 variables)
```

**Notas:**
- ✅ 4,924 AGEBs tienen datos completos (código + variables + coordenadas)
- ⚠️ 163 AGEBs sin variables asociadas
- ⚠️ Algunos valores faltantes en variables avanzadas (Z103-Z164)

---

## 🚀 Cómo Usar Este Proyecto

### 1. Instalar Dependencias
```bash
# Python
pip install -r src/requirements.txt

# Node.js
npm install  # Si necesitas React
```

### 2. Acceder a los Datos
```python
import pandas as pd

# Cargar coordenadas
coords = pd.read_csv('data/raw/gdataMexico.txt', header=None)

# Cargar variables
variables = pd.read_csv('data/processed/tablaMexicoVar/tablaMexicoVar.csv')

# Cargar datos procesados
datos_completos = pd.read_csv('data/processed/puntos_con_variables.csv')
```

### 3. Revisar Resultados
- 📊 Ver imágenes en `results/` para visualizar clustering
- 📋 Leer reportes en `results/reporte_datos_faltantes.txt`
- 📈 Analizar datos en `data/processed/` para detalles

---

## 📚 Variables Clave

### Códigos AGEB
Formato: `090020001001-0`
- **09**: Estado (Ciudad de México)
- **002**: Municipio
- **0001**: Localidad
- **001**: AGEB
- **0**: Tipo (0=urbana)

### Variables Principales
- **X000-X034**: Población y demografía
- **Z045-Z083**: Características de vivienda y servicios
- **Z103-Z164**: Indicadores socioeconómicos avanzados

---

## ✅ Checklist de Organización

- ✅ Documentación centralizada en `docs/`
- ✅ Datos crudos en `data/raw/`
- ✅ Datos procesados en `data/processed/`
- ✅ Resultados en `results/`
- ✅ Configuración en `src/`
- ✅ Git, node_modules, __pycache__ en raíz (ignorados)

---

## 💡 Sugerencias para Próximos Análisis

1. **Clustering Multivariado**: Usar todas las 57 variables
2. **Reducción Dimensional**: Aplicar PCA antes del clustering
3. **Análisis Espacial**: Evaluar autocorrelación de variables
4. **Segmentación**: Identificar tipos de zonas (ricas, pobres, etc.)
5. **Validación**: Usar Silhouette, Davies-Bouldin, etc.

---

**Última actualización**: 24 de noviembre de 2025
