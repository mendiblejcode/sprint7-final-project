# sprint7-final-project
# Análisis ConnectaTel

Proyecto académico del bootcamp de Análisis de Datos de TripleTen. Usé datasets que da el curso, así que es un trabajo de práctica y no experiencia en una empresa real.

## Objetivo del proyecto

ConnectaTel es una empresa de telecomunicaciones con operaciones en México y Colombia. El objetivo es entender cómo los clientes usan las llamadas y los mensajes, detectar valores atípicos y crear grupos de clientes para sugerir mejoras en los planes.

## Datasets utilizados

- `plans.csv`: los planes (precio, minutos, mensajes y GB incluidos).
- `users_latam.csv`: los clientes (edad, ciudad, fecha de registro, plan y fecha de baja).
- `usage.csv`: el uso real (llamadas con su duración y mensajes con su longitud).

## Etapas del análisis

1. Cargar y explorar los tres datasets.
2. Identificar problemas de calidad: valores nulos, valores inválidos (-999 en edad, "?" en ciudad) y fechas imposibles (año 2026).
3. Limpiar los datos: reemplazar los valores inválidos y corregir las fechas.
4. Calcular estadísticas de uso por usuario (mensajes, llamadas y minutos) y unirlas con los datos de clientes.
5. Hacer histogramas y boxplots para ver las distribuciones y los outliers.
6. Crear segmentos de clientes por nivel de uso y por edad.
7. Escribir las conclusiones y recomendaciones.

## Herramientas

Python, pandas, seaborn, matplotlib y Jupyter Notebook.

## Cómo ejecutar el notebook

1. Descarga el archivo `.ipynb` de este repositorio.
2. Entra a [Google Colab](https://colab.research.google.com), ve a **File → Upload notebook** y sube el archivo.
3. Sube los tres archivos CSV a Colab (panel de archivos de la izquierda).
4. Ejecuta las celdas en orden, de arriba hacia abajo.

## Guía de reproducción

- En el notebook los archivos se cargan desde la ruta `/datasets/`. Si los CSV están en otro lugar, cambia esas rutas en las celdas del Paso 1.
- Las librerías necesarias son `pandas`, `seaborn` y `matplotlib`. Colab ya las trae instaladas. Si lo corres en tu computadora, instálalas con:

```
pip install pandas seaborn matplotlib jupyter
```

- Ejecuta todas las celdas en orden para obtener los mismos resultados.

## Autor

Juan Fernando López Mendible - [LinkedIn](https://linkedin.com/in/jlopez-2a3a84243)
