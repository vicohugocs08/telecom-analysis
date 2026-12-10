# Análisis de uso de clientes de ConnectaTel

Proyecto de análisis de datos para ConnectaTel, empresa de telecomunicaciones con operaciones en México y Colombia. El objetivo es entender cómo usan los clientes los servicios móviles (llamadas y mensajes), detectar comportamientos atípicos y definir segmentos accionables para mejorar la oferta comercial.

## Objetivo

Responder cuatro preguntas de negocio:

1. ¿Qué segmentos de clientes muestran mayor o menor uso de llamadas y mensajes?
2. ¿Qué usuarios presentan valores atípicos (posible fraude o error de registro)?
3. ¿Cómo varía el uso según la edad y el tipo de plan?
4. ¿Qué patrones ayudan a diseñar mejores planes y mejorar la experiencia del cliente?

## Datasets

| Archivo | Contenido | Filas |
|---|---|---|
| `plans.csv` | Catálogo de planes: precio, minutos, mensajes y GB incluidos, costo por extra | 2 |
| `users_latam.csv` | Clientes: edad, ciudad, fecha de registro, plan y fecha de baja (churn) | 4,000 |
| `usage.csv` | Uso real entre el 1 de enero y el 30 de junio de 2024: llamadas (duración) y mensajes (longitud) | 40,000 |

Los archivos pertenecen al curso de TripleTen y no se incluyen en este repositorio.

## Etapas del análisis

1. **Carga y exploración:** estructura, tipos de datos y primeras filas de los tres datasets.
2. **Problemas de calidad:** nulos, valores centinela (-999 en edad, "?" en ciudad), fechas fuera de rango y valores imposibles por tipo de registro.
3. **Limpieza:** centinelas reemplazados (mediana en edad, nulo en ciudad), fechas de 2026 marcadas como nulas y valores imposibles de `usage` convertidos a nulo. Los nulos de `duration` y `length` se dejan porque dependen del tipo de registro (MAR).
4. **Estadísticas por usuario:** agregación de mensajes, llamadas y minutos por usuario y unión con los datos de clientes.
5. **Visualización y outliers:** histogramas por plan, boxplots y límites por método IQR.
6. **Segmentación:** grupos de uso (Bajo, Medio, Alto) y de edad (Joven, Adulto, Adulto Mayor), con gráficas de conteo.
7. **Insight ejecutivo:** conclusiones y recomendaciones comerciales.

## Hallazgos principales

- 55 edades con centinela -999 (1.38%), 565 usuarios sin ciudad (14.13%) y 40 fechas de registro en 2026 (1.0%).
- El uso es bajo y parecido entre grupos: mediana de 5 mensajes y 4 llamadas (alrededor de 20 minutos) en seis meses.
- Edad y plan no explican el nivel de uso. Distribución por uso: Bajo 19.5%, Medio 73.6%, Alto 7.0%.
- 96 usuarios (2.4%) con minutos atípicos; 14 de ellos tienen una llamada de exactamente 120 minutos, que conviene revisar como posible error o fraude.
- Recomendaciones: redimensionar los planes, justificar Premium con consumo de GB, atender al segmento de Alto uso y reforzar la validación de datos.

## Cómo ejecutar el notebook

**En la plataforma de TripleTen:** abre el notebook y ejecuta `Kernel > Restart & Run All`. Los archivos se leen de `/datasets/`.

**En otro entorno (por ejemplo Google Colab o local):**

1. Instala las dependencias: `pip install pandas numpy seaborn matplotlib`.
2. Crea una carpeta `datasets/` junto al notebook y copia ahí los tres CSV.
3. Cambia las rutas `'/datasets/archivo.csv'` por `'datasets/archivo.csv'` (en Colab, sube los archivos y usa su ruta).
4. Ejecuta todas las celdas en orden.

## Tecnologías

Python, pandas, numpy, seaborn, matplotlib, Jupyter Notebook.

## Limitaciones

El análisis cubre solo enero a junio de 2024 y solo llamadas y mensajes; no incluye consumo de datos móviles (GB). La columna `churn_date` no se analiza porque viene como texto en notación científica.
