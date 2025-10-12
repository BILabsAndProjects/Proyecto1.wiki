### Proceso de automatización 
Para automatizar el proceso de entrenamiento y predicciones del modelo, se implementó una pipeline para manejar el proceso. Este pipeline se encarga de tokenizar los textos, generar los features con un CountVectorizer definido con unigramas debido a los resultados de la etapa prevía de este proyecto, y generar el modelo de clasificación a partir de una regresión logística con 1000 iteraciones como máximo definido. No se incluyen etapas adicionales de procesamiento de datos ya que se parte del análisis del dataset con el que se trabaja y se confirma que no se cuentan con problemas de calidad que se deban arreglar dentro del pipeline. 

Esta pipeline se realiza usando cloudpickle debido a las facilidades que permite para usar transformaciones especificas y poder exportarlas dentro del archivo del modelo. El pipeline que se implementa se encuentra definido dentro del archivo `pipeline.ipynb` y hace uso de la clase adicional definida en el archivo `WordTokenizer.py`. 

Dentro de `WordTokenizer.py` se define la clase `WordTokenizerTransformer` que hace uso de nltk para eliminar ciertos caracteres especiales de los textos y tokenizarlos de manera adecuada. Esto es útil para la implementación ya que hace que el modelo no se vea sesgado por stop words y reconozca patrones más fácilmente. 

Finalmente, para entrenar el modelo el pipeline recibe como entrada los datos X, y. En donde X hace referencia a la columna de textos y y hace referencia a los labels asociados a cada texto. Con el fin de poder obtener métricas sobre este modelo al entrenarlo, se genera la división de datos entre train y test antes de entrenar el modelo. Con los datos de test se obtienen las métricas correspondientes.
### Construcción del API
Se utilizó FastAPI para este numeral. Con esto, dentro de la carpeta FastAPI del proyecto se encuentra el código que incluye la definición de los 2 endpoints requeridos. Esto se puede ver dentro del archivo `main.py`.
Para poder utilizar el API es necesario ubicarse sobre la carpeta correspondiente y utilizar el comando `uvicorn main:app --reload`.
#### Primer endpoint
El primer endpoint se encuentra con la ruta `predict`. Como 
 
