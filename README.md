# Alura Store - Análisis de datos

Este repositorio contiene el análisis exploratorio y visualizaciones realizadas sobre las ventas de varias tiendas (Alura Store). El objetivo es explorar facturación, ventas por categoría, productos más/menos vendidos, calificaciones y costos de envío para extraer insights accionables.

## Contenido y estructura del proyecto

- **AluraStoreLatam.ipynb**: Notebook principal con todo el análisis, código y visualizaciones.
- **base-de-datos-challenge1-latam/**: Carpeta con los CSV de entrada de cada tienda:
  - `tienda_1 .csv`
  - `tienda_2.csv`
  - `tienda_3.csv`
  - `tienda_4.csv`

## Propósito del análisis

- Unificar los datos de varias tiendas y validar su calidad.
- Obtener métricas clave: facturación total, ticket promedio, ingresos por categoría y por producto.
- Visualizar distribuciones y tendencias (calificaciones, envío, productos más/menos vendidos).
- Derivar recomendaciones basadas en ventas e ingresos.

## Ejemplos de gráficos e insights

- Gráficos de barras de `Ingresos totales por categoría` y `Cantidad de ventas por categoría`.
- Top 10 productos por cantidad vendida y por ingresos.
- Histogramas y boxplots para la `Distribución de calificaciones` y `Costos de envío`.

Insights típicos (dependen de los datos):

- Identificar categorías que generan mayor ingreso aunque no sean las que más unidades venden.
- Productos con alta rotación pero bajo margen (o viceversa).
- Tiendas o vendedores con calificaciones consistentemente bajas que podrían requerir intervención.

## Requisitos

- Python 3.8+ (probado con Python 3.10+)
- Paquetes principales: `pandas`, `plotly`, `jupyter` (o `notebook` / `jupyterlab`).

Puedes instalar las dependencias con pip:

```bash
python -m pip install --upgrade pip
pip install pandas plotly jupyter
```

Si prefieres usar un entorno virtual (recomendado):

```bash
python -m venv .venv
.venv\Scripts\activate    # Windows
pip install --upgrade pip
pip install pandas plotly jupyter
```

## Cómo ejecutar el notebook

1. Abrir una terminal en la carpeta del proyecto.
2. (Opcional) Activar el entorno virtual.
3. Iniciar Jupyter Notebook o JupyterLab:

```bash
jupyter notebook
# o
jupyter lab
```

4. Abrir y ejecutar las celdas del notebook `AluraStoreLatam.ipynb` en orden. Si falta alguna dependencia, instala la librería indicada y vuelve a ejecutar la celda.

Nota: el notebook descarga datos desde la carpeta `base-de-datos-challenge1-latam/` si ejecutas localmente, o desde URLs remotas si dejaste las rutas por defecto.

## Buenas prácticas y siguientes pasos sugeridos

- Añadir un `requirements.txt` con versiones fijas si quieres reproducibilidad.
- Exportar las visualizaciones a PNG/HTML para informes.
- Documentar hipótesis y conclusiones en el notebook o en un archivo `REPORT.md`.

---

Si quieres, puedo:

- añadir un `requirements.txt` automático,
- ejecutar el notebook y capturar los errores restantes,
- o generar un `REPORT.md` con los principales gráficos e insights.
