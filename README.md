# Análisis de Clientes y Uso — ConnectaTel

## Objetivo del proyecto
Analizar los datos de clientes y uso de **ConnectaTel** (mensajes, llamadas y minutos) para limpiar errores en los datos, ver cómo se reparten los usuarios por plan, edad y nivel de uso, y dar recomendaciones sencillas para el negocio[cite: 13, 20, 31, 36].

## Datasets utilizados
* `plans.csv`
* `users_latam.csv` / `users.csv`
* `usage.csv`

## Etapas del análisis realizadas
1. **Carga y exploración:** revisión inicial de las tablas y tipos de datos.
2. **Limpieza de datos:** cambio de `-999` en `age` por la mediana (`48.0`), paso de `'?'` en `city` a nulo (`NaN`), marcado de fechas de `2026` en `reg_date` como nulas (`NaT`), y revisión de nulos en `duration` y `length` según `type` (`call` y `text`)[cite: 1, 2, 4, 12].
3. **Resumen por usuario:** agrupación por `user_id` (`cant_mensajes`, `cant_llamadas`, `cant_minutos_llamada`), unión con `users` en `user_profile`, estadística descriptiva y porcentajes por plan[cite: 5, 6, 10, 12].
4. **Visualizaciones y outliers:** histogramas por plan (`Basico` y `Premium`), *boxplots* en bucle y cálculo de límite superior con el método IQR[cite: 13, 20, 21].
5. **Segmentación y conclusión:** creación de `grupo_uso` y `grupo_edad`, gráficos de conteo y análisis ejecutivo[cite: 29, 31, 33, 36].

## Cómo ejecutar el notebook (por ejemplo, en Google Colab)
1. Abre el archivo `.ipynb` del repositorio en **Google Colab**[cite: 38, 39].
2. Ten disponibles los archivos CSV (`plans.csv`, `users_latam.csv` o `users.csv`, y `usage.csv`) en el entorno o ruta que usa el notebook.
3. Ejecuta las celdas en orden (o ve a **Entorno de ejecución** -> **Ejecutar todas**).

## Guía rápida de reproducción
* Verifica que `pandas`, `matplotlib` y `seaborn` estén importados desde el inicio.
* Ejecuta las celdas de limpieza, agrupación, gráficos y segmentación para reproducir los mismos resultados.
