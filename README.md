# ConnectaTel-analysis-nhoc
# Understanding Telecom Customers: Data-Driven Insights for Retention and Growth


Este repositorio contiene el análisis de clientes de **ConnectaTel**, una empresa de telecomunicaciones en Latinoamérica. A partir de datos de planes, usuarios y uso real del servicio registrados hasta 2024, se construye un perfil estadístico de los clientes, se detectan comportamientos atípicos y se proponen segmentos y mejoras para la oferta de planes.

## 🧠 Objetivo del análisis

- Identificar y corregir problemas de calidad en los datos (nulos, valores centinela y fechas imposibles).
- Construir un perfil de uso por cliente: mensajes, llamadas y minutos en 2024.
- Analizar distribuciones y outliers del consumo y de la edad de los clientes.
- Segmentar a los clientes por nivel de uso y por edad.
- Generar recomendaciones para mejorar los planes y diseñar estrategias de retención.

## 🗂️ Datasets

| Archivo | Filas × columnas | Contenido |
|---|---|---|
| `plans.csv` | 2 × 8 | Planes Básico y Premium: precio mensual, minutos, mensajes y GB incluidos, y costo por consumo extra. |
| `users_latam.csv` | 4.000 × 8 | Clientes: edad, ciudad, fecha de registro, plan y fecha de cancelación (`churn_date`). |
| `usage.csv` | 40.000 × 6 | Detalle de cada llamada y mensaje de 2024: tipo, fecha, duración (minutos) y largo (caracteres). |

## 📂 Contenido del repositorio

```
├── notebooks/
│   └── connectatel_analysis.ipynb   → Notebook principal: limpieza, EDA, outliers, segmentación y conclusiones
├── data/                            → Archivos CSV usados en el análisis
└── README.md
```

## 🔎 Etapas del análisis

1. **Carga y exploración:** estructura, tipos de datos y vista previa de los tres datasets.
2. **Calidad de datos:** revisión de nulos, detección de valores centinela e inválidos, y estandarización de fechas.
3. **Limpieza:** corrección de centinelas (`age = -999`, `city = "?"`), fechas futuras y verificación de que los nulos de `duration` y `length` son MAR (dependen del tipo de registro).
4. **Perfil por usuario:** agregación del uso por cliente (cantidad de mensajes, llamadas y minutos) y unión con la tabla de usuarios.
5. **Distribuciones y outliers:** histogramas por plan, boxplots y límites con el método IQR.
6. **Segmentación:** grupos por nivel de uso (bajo, medio, alto) y por edad (joven, adulto, adulto mayor).
7. **Insight ejecutivo:** hallazgos y recomendaciones para el negocio.

## 📊 Hallazgos principales

**Calidad de datos**
- `age`: 55 usuarios (1,4 %) con el valor centinela -999, reemplazado por la mediana (47 años).
- `city`: 565 usuarios (14,1 %) sin ciudad, incluidos 96 registrados con el centinela `"?"`.
- `reg_date`: 40 usuarios (1 %) con fecha de registro en 2026, fuera del periodo de los datos; se marcaron como nulas.
- `duration`: 30 llamadas registradas con exactamente 120 minutos y ninguna entre 60 y 120, lo que indica un posible tope del sistema o valor centinela.
- Los nulos de `duration` (55,2 %) y `length` (44,7 %) son estructurales: la duración solo aplica a llamadas y el largo solo a mensajes.

**Segmentos**
- **Por uso:** 73,6 % uso medio, 19,5 % bajo uso y 7,0 % alto uso.
- **Por edad:** 50,5 % adultos (30–59), 30,6 % adultos mayores (60+) y 19,0 % jóvenes (menos de 30).
- La edad influye poco en el consumo: en todos los grupos de edad cerca del 73 % tiene uso medio.
- Los planes Básico (64,9 %) y Premium (35,1 %) muestran patrones de consumo similares.
- El consumo real está muy por debajo de lo incluido en los planes: el cliente con más minutos suma unos 156 en todo el año, frente a 100 minutos mensuales del plan Básico.

## 💡 Recomendaciones

- Redimensionar los planes según el consumo real y crear una opción más económica para el segmento de uso medio.
- Impulsar la captación con referidos y promociones de los nuevos planes.
- Revisar la propuesta de valor del plan Premium, cuyos clientes consumen de forma similar a los del Básico.
- Diseñar acciones de retención para el segmento de bajo uso.
- Cruzar los segmentos con `churn_date` y validar con la fuente los problemas de calidad detectados.

## ▶ Cómo abrir el notebook en Google Colab

Haz clic en el siguiente botón:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1SYrYtio1g04zZsZRIBvqguE5bJiLODH6?usp=sharing)

O:

1. Abre el archivo `S7_Version_NHOC_Project_ConnectaTel.ipynb` en GitHub.
2. Haz clic en **Open in Colab**.

## 📘 Cómo reproducir el análisis

1. Abre `S7_Version_NHOC_Project_ConnectaTel.ipynb` en Google Colab o en Jupyter.
2. Verifica que los archivos CSV estén disponibles. El notebook los carga desde `/datasets/`; si los usas desde la carpeta `data/` de este repositorio, ajusta las rutas de la celda de carga, por ejemplo:
   ```python
   plans = pd.read_csv('data/plans.csv')
   users = pd.read_csv('data/users_latam.csv')
   usage = pd.read_csv('data/usage.csv')
   ```
3. Ejecuta las celdas en orden, de arriba hacia abajo, para que la limpieza se aplique una sola vez.

## 🛠️ Herramientas

Python · pandas · seaborn · Matplotlib · Jupyter / Google Colab
