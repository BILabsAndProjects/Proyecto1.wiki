## Video de sustentación

## Trabajo en Grupo 

### Integrantes:
* Maria Alejandra Angulo Mejía
* Laura Sofía Murcia Carreño
* David Tobón Molina


**Líder de Proyecto y Negocio:** Maria Alejandra Angulo Mejia. Encargada de definir las fechas de reuniones, pre-entregables del grupo e interceder por la carga equitativa y la buena conviencia dentro del grupo. Asimismo, se encarga de subir la entrega y revisar la completitud del mismo. Bajo esta misma tarea, es responsable de resolver el problema identificado y ver que el desarrollo de la tarea está alineado con las necesidades del negocio. 

**Ingeniera de datos:** Maria Alejandra Angulo Mejia. Encargado de gestionar los datos que se van a usar en el proyecto y la asignación de tareas relacionadas. Es la encargada del modelo análitico desarrollado. Adicionalmente, supervisa el correcto tratamiento de los datos al implementar procesos de aumentación y reentrenamiento. 

**Ingeniera de software responsable del diseño de la aplicación y resultados:** Laura Sofia Murcia Carreño. Encargada de desarrollar el diseño software de la aplicación. Esto incluye procesos de automatización, desarrollo de la aplicación, análisis de resultados y discusión del proyecto. 

**Ingeniero de software responsable de desarrollar la aplicación final:** David Tobon Molina. Encargado de desarrollo software de la aplicación en cuanto a su despliegue y desarrollo web. Adicionalmente, distribuye y realiza tareas asociadas al desarrollo de una aplicación completa y funcional. 

## Estructura del repositorio 
A continuación se detalla la estructura del repositorio con el fin de que este sea fácilmente navegable. 
### Carpetas:
* datos: contiene los archivos de datos de la entrega pasada
* datos_pruebas_sinteticos: contiene los archivos con los datos sintéticos adicionales para pruebas. Incluye datos etiquetados y no etiquetados.
* df_retrain: contiene los archivos con los datos que se utilizan para el reentrenamiento
* fastAPI: contiene los archivos de definición y funcionamiento del API
* frontend
### Archivos:
* proyecto_etapa1: archivo previo con el desarrollo del modelo presentado en la etapa 1
* proyecto_etapa2_aug: archivo detallado del proceso de aumentación de datos
* proyecto_etapa2_pipeline: archivo donde se detalla el desarrollo del pipeline para automatizar el proceso de entrenamiento y uso del modelo.
* WordTokenizer: archivo para almacenar la clase especial utilizada dentro del pipeline
* pipeline.cloudpkl: archivo generado sobre el pipeline del modelo
* proyecto_generar_pruebas
* docker_compose: archivo de definición del contenedor

# Desarrollo
## Aumentación de datos y reentrenamiento del modelo

## Proceso de automatización 
Para automatizar el proceso de entrenamiento y predicciones del modelo, se implementó una pipeline para manejar el proceso. Este pipeline se encarga de tokenizar los textos, generar los features con un CountVectorizer definido con unigramas debido a los resultados de la etapa prevía de este proyecto, y generar el modelo de clasificación a partir de una regresión logística con 1000 iteraciones como máximo definido. No se incluyen etapas adicionales de procesamiento de datos ya que se parte del análisis del dataset con el que se trabaja y se confirma que no se cuentan con problemas de calidad que se deban arreglar dentro del pipeline. 

Esta pipeline se realiza usando cloudpickle debido a las facilidades que permite para usar transformaciones especificas y poder exportarlas dentro del archivo del modelo. El pipeline que se implementa se encuentra definido dentro del archivo `pipeline.ipynb` y hace uso de la clase adicional definida en el archivo `WordTokenizer.py`. 

Dentro de `WordTokenizer.py` se define la clase `WordTokenizerTransformer` que hace uso de nltk para eliminar ciertos caracteres especiales de los textos y tokenizarlos de manera adecuada. Esto es útil para la implementación ya que hace que el modelo no se vea sesgado por stop words y reconozca patrones más fácilmente. 

Finalmente, para entrenar el modelo el pipeline recibe como entrada los datos X, y. En donde X hace referencia a la columna de textos y y hace referencia a los labels asociados a cada texto. Con el fin de poder obtener métricas sobre este modelo al entrenarlo, se genera la división de datos entre train y test antes de entrenar el modelo. Con los datos de test se obtienen las métricas correspondientes.
## Construcción del API
Se utilizó FastAPI para este numeral. Con esto, dentro de la carpeta FastAPI del proyecto se encuentra el código que incluye la definición de los 2 endpoints requeridos. Esto se puede ver dentro del archivo `main.py`.
Para poder utilizar el API es necesario ubicarse sobre la carpeta correspondiente y utilizar el comando `uvicorn main:app --reload`.
### Primer endpoint
El primer endpoint se encuentra con la ruta `predict`. Como 

## Desarrollo de la aplicación

## Resultados

## Conclusiones

## Distribución de la carga 

| Integrante                   | Carga   |
|------------------------------|---------|
| Maria Alejandra Angulo Mejia | 33.33%  |
| David Tobón Molina           | 33.33%  |
| Laura Sofia Murcia Carreño   | 33.33%  |

 
