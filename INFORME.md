# Informe del proyecto

## 1. Introducción

Este proyecto toma información de clientes desde dos lugares distintos en Google Colab: un archivo CSV con el historial de pedidos y un archivo SQL con datos de fidelidad. Con eso armamos una sola tabla limpia (`dataset_final.csv`), exploramos los datos de forma visual y entrenamos un modelo de Random Forest para predecir qué clientes son de alto valor.

## 2. Marco teórico de las tecnologías y librerías usadas

- **Python, `pathlib` y `os`**: Es el lenguaje principal del proyecto. Nos sirve para organizar las rutas de los archivos sin importar dónde corra el código y para ajustar variables del entorno antes de ejecutar ciertas librerías.
- **SQLite (`sqlite3`) y SQL**: Es un motor de base de datos ligero que nos permite cargar el script SQL en memoria (o leer una base local) y traer los datos usando consultas `SELECT` de forma sencilla.
- **Pandas (`pandas`)**: Es la herramienta principal para trabajar con tablas de datos. Nos ayuda a leer el CSV, traer los resultados de SQL, cruzar ambas tablas por el ID del cliente, crear nuevas columnas y guardar el archivo final.
- **Matplotlib**: Es la librería clásica para hacer gráficos estáticos y rápidos, como el gráfico de dispersión que usamos para mirar la relación entre frecuencia y gasto.
- **Bokeh**: Sirve para crear gráficos interactivos que se pueden mover, acercar y consultar al pasar el cursor encima, ideales para revisar detalles puntuales.
- **PyGWalker**: Es una herramienta visual interactiva que se abre sobre la tabla de datos y permite armar gráficos y explorar variables arrastrando campos, sin tener que escribir código para cada prueba.
- **Scikit-learn**: Es la librería de machine learning que usamos para separar los datos en entrenamiento y prueba, entrenar el modelo de Random Forest y medir qué tan bien acierta.

## 3. Descripción del dataset usado

Trabajamos con **500 clientes** que se cruzan entre ambas fuentes usando `cliente_id`, dejando una tabla final de **500 filas y 11 columnas**, sin datos vacíos:

- **Archivo CSV (`pedidos_inicial.csv`)**: Trae la información de compra de cada cliente, como qué tan seguido compra al mes, cuánto gasta en promedio, cuántos días pasaron desde su última compra, si usa cupones y si está marcado como cliente de alto valor (`alto_valor`).
- **Archivo SQL (`metricas_clientes.sql` / tabla `fidelidad_clientes`)**: Aporta datos de relación y fidelidad, como su calificación promedio, cuántas órdenes históricas tiene y su nivel de membresía (`Bronce`, `Plata` u `Oro`).
- **Columnas nuevas que calculamos (`dataset_final.csv`)**:
  - `nivel_membresia_cod`: Convierte la membresía a un número (`1` para Bronce, `2` para Plata y `3` para Oro) para que el modelo pueda usarla fácilmente.
  - `indice_compromiso`: Es un puntaje que combina qué tan seguido compra el cliente y qué tan bien califica, restando peso si lleva muchos días sin comprar.

## 4. Descripción de los pasos realizados en el proyecto

1. **Instalar librerías**: Instalamos `pygwalker`, `bokeh` y `scikit-learn` en Google Colab para tener listas las herramientas de gráficos y de machine learning.
2. **Preparar el entorno**: Importamos las librerías, evitamos que PyGWalker revise actualizaciones en segundo plano y activamos la vista de Bokeh dentro del notebook.
3. **Leer los datos desde `/content/data`**: Cargamos el CSV y ejecutamos el SQL directamente desde la carpeta `data` dentro de `/content` (y si no está ahí, lo busca en `/content`), para obtener ambas tablas listas.
4. **Unir, transformar y guardar**: Cruzamos ambas tablas por el ID del cliente, calculamos el código de membresía y el índice de compromiso, y guardamos el resultado en `dataset_final.csv`.
5. **Explorar con gráficos**: Generamos distintas vistas visuales para entender mejor cómo se comportan los clientes y cuáles destacan más.
6. **Entrenar y probar el modelo**: Elegimos las variables de entrada y la variable objetivo (`alto_valor`), dividimos los datos en entrenamiento (`75%`) y prueba (`25%`) manteniendo la proporción de clases, entrenamos un Random Forest de 100 árboles y revisamos su exactitud y métricas en prueba (logrando un `98.4%` de exactitud).

### 4.1. Descripción de las visualizaciones generadas

- **Gráfico de dispersión en Matplotlib**: Muestra en un plano la frecuencia mensual de compra frente al gasto promedio, diferenciando por color a los clientes de alto valor de los que no lo son para ver si forman grupos claros.
- **Gráfico de barras interactivo en Bokeh**: Presenta los 25 clientes con mayor índice de compromiso y permite pasar el cursor sobre cada barra para ver el ID del cliente y su puntaje exacto.
- **Explorador visual con PyGWalker**: Abre un tablero interactivo sobre los datos finales para revisar cruces de variables, filtros y patrones visuales al instante.

## 5. Conclusiones

- Cruzar los datos de pedidos y de fidelidad por el ID del cliente, junto con variables calculadas como el índice de compromiso, permite tener una base sólida y completa de 500 registros listos para analizar y modelar.
- Combinar gráficos estáticos, interactivos y exploratorios ayuda a entender el comportamiento de los clientes desde distintos ángulos, tanto a nivel general como en los casos de mayor compromiso.
- El modelo de Random Forest logra un buen rendimiento en los datos de prueba (`0.9840` de exactitud), mostrando que la frecuencia, el gasto, la fidelidad y el compromiso aportan señales útiles para identificar clientes de alto valor.

## 6. Bibliografía

- Breiman, L. (2001). Random Forests. *Machine Learning*, 45(1), 5–32.
- McKinney, W. (2010). Data Structures for Statistical Computing in Python. *Proceedings of the 9th Python in Science Conference*, 56–61.
- Pedregosa, F., et al. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.
- Hunter, J. D. (2007). Matplotlib: A 2D Graphics Environment. *Computing in Science & Engineering*, 9(3), 90–95.
- Bokeh Development Team. (2024). *Bokeh: Python library for interactive visualization*. https://docs.bokeh.org/
- SQLite Consortium. (2024). *SQLite Documentation*. https://www.sqlite.org/docs.html
- Kanaries / PyGWalker Contributors. (2024). *PyGWalker: Turn your Pandas DataFrame into a Tableau-style UI*. https://github.com/Kanaries/pygwalker