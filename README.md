# Análisis de clientes de ConnectaTel

Proyecto del Sprint 6 de TripleTen (Data Analyst).

ConnectaTel es una empresa de telecomunicaciones con clientes en México y Colombia. En este proyecto analizo cómo usan los clientes las llamadas y los mensajes. Busco patrones de uso, valores atípicos y segmentos de clientes que ayuden a mejorar los planes.

## Abrir en Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/jv651563-ctrl/connectatel-analysis/blob/main/notebooks/connectatel_analysis.ipynb)

## Contenido del repositorio

```
connectatel-analysis/
├── notebooks/
│   └── connectatel_analysis.ipynb   # análisis completo
└── README.md
```

## Datasets

- `plans.csv`: los 2 planes (Básico y Premium) con precio, minutos, mensajes y GB incluidos.
- `users_latam.csv`: 4000 clientes con edad, ciudad, fecha de registro, plan y fecha de baja.
- `usage.csv`: 40000 registros de uso en 2024 (llamadas con duración y mensajes con longitud).

Los datos los dio TripleTen y no están en este repositorio.

## Etapas del análisis

1. **Carga y exploración**: forma, columnas y tipos de datos de cada tabla.
2. **Calidad de datos**: nulos, sentinels (`-999` en edad, `"?"` en ciudad) y fechas imposibles (registros en 2026).
3. **Limpieza**: reemplazo de sentinels, fechas fuera de rango a nulo y revisión de nulos MAR en `duration` y `length`.
4. **Resumen por usuario**: total de mensajes, llamadas y minutos de cada cliente.
5. **Distribuciones y outliers**: histogramas por plan, boxplots y límites con el método IQR.
6. **Segmentación**: grupos por nivel de uso (bajo, medio, alto) y por edad (joven, adulto, adulto mayor).
7. **Conclusiones**: hallazgos y recomendaciones para los planes.

## Hallazgos principales

- Premium y Básico consumen casi lo mismo, y los dos están muy lejos de lo que incluye su plan.
- El 73.6% de los clientes tiene uso medio, el 19.5% uso bajo y solo el 7% uso alto.
- La edad casi no cambia la forma de usar el servicio.
- Los 30 clientes con una llamada de exactamente 120 minutos son todos outliers de minutos. Parece un error del sistema y hay que revisarlo.

## Cómo reproducir el análisis

1. Abre el notebook con el botón de Colab o descárgalo y ábrelo en Jupyter.
2. Consigue los tres CSV y ponlos en una carpeta. En el notebook se cargan desde `/datasets/`. Si los guardas en otro lugar, cambia la ruta en la celda de carga.
3. Ejecuta todas las celdas en orden (en Colab: *Entorno de ejecución → Ejecutar todas*).

Librerías: `pandas`, `numpy`, `seaborn`, `matplotlib`.
