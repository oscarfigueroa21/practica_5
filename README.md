# Práctica 6: Reglas de Asociación (Soporte, Confianza, Lift, Apriori y FP-Growth) sobre Consumo Eléctrico Doméstico

## Objetivo del Proyecto
El objetivo de esta práctica es y aplicar la minería de reglas de asociación. Para ello, se calculara e interpretara las medidas de soporte, confianza y lift. Ademas ejecutar paso a paso los algoritmos Apriori y FP-Growth. 

## Fuente de los Datos
Los datos utilizados para la elaboración de esta práctica, se pueden encontrar y descargar desde la página: [Individual Household Electric Power Consumption](https://archive.ics.uci.edu/dataset/235/individual+household+electric+power+consumption)
Una vez descargado el dataset, este debe colocarse en la carpeta `data/data-raw/` para su reproducción. 

* *Nota:* Por políticas de tamaño de Git, el archivo original txt contenido en `data/data-raw/` no se incluye en el repositorio.

## Estructura de Carpetas
Esta práctica posee una estructura de carpetas idéntica a las realizadas en las tres prácticas anteriores. 


## Dataset Procesado
El dataset preparado final se guardó en `data/data-processed/reglas_asociacion.cvs` y `data/data-processed/input_reglas_asociacion.cvs`.

## Cómo instalar el entorno
Este proyecto utiliza Python 3.10+ y los frameworks `pandas`, `matplotlib`, `sckit-learn`, `stremlit`.

1. Clonar el repositorio y entrar a la carpeta del proyecto.
2. Crear un entorno virtual:
   ```bash
   python -m venv venv
   ```
3. Activar el entorno virtual (Linux/Mac: `source venv/bin/activate` | Windows: `venv\Scripts\activate`)
4. Instalar las dependencias:
   ```bash
   pip install -r requirements.txt

## Cómo ejecutar el pipeline
La limpieza, creacion de transacciones, y los análisis de las medidas de soporte, confianza y lift estan dividido por temáticas en las carpetas correspondientes, según la rúbrica de la práctica:

1. **Construcción de las transacciones y los ítems:** Ejecutar `notebooks/construccionTransaccion.ipynb` (Deriva items temporales y de zonas. ).
2. **Ejecución de Apriori y FP-Growth/ Generación de reglas y cálculo del lift:** Ejecutar `notebooks/algoritmos.ipynb` (Ejecucion de algoritmos, generacion de reglas e interpretacion de resultados).

