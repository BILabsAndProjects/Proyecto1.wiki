# Proyecto 1: Clasificación de las opiniones de la ciudadanía con los Objetivos de Desarrollo Sostenible (ODS) 1, 3 y 4

### [Video Sustentación Etapa 1](https://youtu.be/w9kBvR1pvyc)

[Presentación utilizada en el video](https://www.canva.com/design/DAGy4IVe0c0/i0Y8J9Tf_fF6kObB9-FQDg/edit?utm_content=DAGy4IVe0c0&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## Trabajo en Grupo 

### Integrantes:
* Maria Alejandra Angulo Mejía
* Laura Sofía Murcia Carreño
* David Tobón Molina


**Líder de Proyecto y Negocio:** Maria Alejandra Angulo Mejia. Encargada de definir las fechas de reuniones, pre-entregables del grupo e interceder por la carga equitativa y la buena conviencia dentro del grupo. Asimismo, se encarga de subir la entrega y revisar la completitud del mismo. Bajo esta misma tarea, es responsable de resolver el problema identificado y ver que el desarrollo de la tarea está alineado con las necesidades del negocio. 

**Líder de datos:** David Tobón Molina. Encargado de gestionar los datos que se van a usar en el proyecto y de las asignaciones de tareas sobre datos. Deben estar disponibles para todo el grupo y garantizar la entrega en el repositorio. Debe dar el visto bueno final después del entendimiento y preparamiento de los datos, para empezar a manipularlos. 

**Líder de analítica:** Laura Sofia Murcia Carreño. Encargada de distribuir las tareas de analítica del grupo. Se encarga de verificar que los entregables cumplen con los estándares de análisis y que se tiene el mejor modelo posible según las restricciones existentes. 

## Canvas de aprendizaje automático

Para realizar un buen desarrollo del modelo, es necesario entender los principios del negocio y comprender cuales son las ventajas de incorporar dicho modelo en el negocio. Para esto se desarrolla el siguiente Canvas de aprendizaje automático

![¿Cuál es el tipo de aprendizaje ¿Si es aprendizaje supervisado, indicar qué se predice ¿Cuáles son los posibles resultados de la tarea de aprendizaje ¿Cuándo se observan los resultados de esta tar_page-0001](https://github.com/user-attachments/assets/d7011a4e-e378-4f86-9a77-c44734f3a7aa)
![¿Cuál es el tipo de aprendizaje ¿Si es aprendizaje supervisado, indicar qué se predice ¿Cuáles son los posibles resultados de la tarea de aprendizaje ¿Cuándo se observan los resultados de esta tar_page-0002](https://github.com/user-attachments/assets/5f355378-8caa-4fd8-8f4c-98d195bcc1aa)

Para ver en detalle el canvas se puede acceder a él desde este link: [Canvas Aprendizaje Automático](https://www.canva.com/design/DAGx8UBpTfA/b15j2-ID6HJ6A8Pn634UQg/view?utm_content=DAGx8UBpTfA&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hd719f057c6)

## Entendimiento y preparación de datos - Modelado y evaluación
En este caso, el entendimiento y preparación de los datos esta fuertemente correlacionado con el desarrollo de los modelos para la tarea de aprendizaje automático, por lo tanto todo su desarallo puede ser encontrado en el siguiente notebook dentro del repositorio. Cabe aclarar de que en caso que se desee ejecutar el notebook nuevamente, este debe estar en una carpeta con los datos para garantizar el funcionamiento correcto del notebook. 

[Notebook Entendimiento y Modelado ](https://github.com/BILabsAndProjects/Proyecto1/blob/756d000c2925e3ecbfbfbe455e339dd4d74d8e21/proyecto.ipynb)

De forma general, las conclusiones que se lograron extraer a partir del proceso de entendimiento de datos fueron las siguientes:
* Hay completitud en los datos. Los datos con los que se trabajó no tienen valores nulos, constan de 2424 filas y 2 columnas (textos y labels). En donde textos es de tipo objeto y labels de tipo entero. 
* No hay datos duplicados dentro del dataset. 
* Todas las opiniones están en español y cuentan con etiquetas 1, 3 o 4. 
* Hay outliers en los textos respecto a la cantidad de palabras con las que cuenta un comentario. Pero a partir de una prueba ANOVA se concluye que esto no introduce un sesgo significativo. 
* Las clases están desbalanceadas. La clase 4 consituye el 42% del dataset, la clase 3 el 37% y la clase 1 solo el 21%. 
* Hay repetición de palabras claves dependiendo de cada clase. 

En cuanto a los pasos que se realizaron para preparar los datos, estos se listan a continuación:
* Se eliminaron caracteres especiales 
* Se tokenizaron los documentos
* Se eliminaron stop word dentro de cada documento

## Resultados 
Los métodos de extracción de features utilizados fueron: N-M gramas (1-3, y 1-5), TF-IDF, document similarity y word2vec. De estos métodos, se utilizaron principalmente N-M gramas y TF-IDF debido a su facilidad de adaptarse a los modelos que se realizaron. Estos métodos se eligieron en parte por los resultados obtenidos dentro del entendimiento de datos en donde se puede ver que hay una diferencia clara entre las palabras más comunes que se utilizan en los comentarios de cada clase, lo que permite que estos métodos lleguen a ser muy bueno para un problema de este tipo. En la gráfica a continuación, se puede ver la distribución de las 20 palabras más comunes según cada clase. Como se puede ver, para la clase 1 la palabra pobreza es la más influyente, para el ODS 3 las palabras salud y atención son las más representativas y para el ODS 4 las palabras educación, estudiantes y escuelas son las que más aparecen. 
<img width="790" height="1190" alt="image" src="https://github.com/user-attachments/assets/0aa8acf5-cbd2-435a-ac69-381bb0838127" />

Como los métodos de extracción de features con N-M gramas y TF-IDF son los que más se utilizaron se incluyen gráficas en las que se ve como clasifican el valor de las palabras más comunes para cada clase. Como se puede ver dentro de las diferentes gráficas, las palabras más comunes por clase a partir de los valores de importancia con los que se extrajeron las features siguen siendo congruentes con el análisis general. Esto permite ver que estas características que pueden resultar altamente relevantes para la clasificación de texto se preservan mediante estos métodos. 
<img width="1489" height="397" alt="image" src="https://github.com/user-attachments/assets/f752b69e-6ff5-4a47-a853-682e01d2a0ad" />
<img width="1489" height="396" alt="image" src="https://github.com/user-attachments/assets/13ce54b7-e54f-49fa-9337-7502d400c5d8" />
<img width="989" height="1490" alt="image" src="https://github.com/user-attachments/assets/05cb8c2a-d23b-46ec-ae9b-cc439c78f846" />

Los 3 modelos elegidos para implementar fueron: Multinomial Naive Bayes, Regresión Logística y Arboles de Decisión. Sobre estos diferentes métodos de extracción de features y modelos, se eligió el que presentó el mejor desempeño. A continuación se comentan los resultados de cada modelo, para luego hacer enfasis en el escogido y sus resultados finales. 
### Multinomial Naive Bayes 
Este modelo se implementó con N-M gramas de (1,1), (1,3) y (1,5) y TF-IDF. Si bien las diferentes variaciones mantuvieron resultados muy altos, la mejor para este caso fue con n-m grama de (1,1), es decir con BoW, en donde se alcanzaron métricas de 96.8% en F1 score y de 96.9% y 96.7% en precisión y recall respectivamente. 

### Regresión logística
Para implementar este modelo se utilizó TF-IDF, Word2Vec y N-M gramas. Nuevamente, se lograron obtener resultados muy positivos. Al igual que con MNB, el mejor resultado se obtuvo al utilizar BoW. Este modelo permitió obtener métricas de F1 score 97.1%, precisión de 97.4% y recall de 96.9%. 

### Arboles de decisión 
Finalmente, al implementar el modelo de random forest se utilizó TF-IDF y N-M gramas. Este modelo obtuvo métricas un poco menores a los otros 2, sin embargo, estás siguen siendo altamente adecuadas. Este modelo obtuvo métricas de 94.1% como F1 Score, 95% de precisión y 93.5% de recall usando TF-IDF. A diferencia de los otros modelos, el uso de BoW presento valores menores a los obtenidos usando TF-IDF. 

### Selección y análsis del mejor modelo

A partir de los resultados de cada modelo, se generó una comparación entre sus diferentes métricas para determinar el modelo más adecuado para el problema. Este proceso se apoya de diversas gráficas. En primer lugar, dentro de la figura a continuación se puede ver la gráfica que compara los valores de F1 Score para los distintos modelos. Como se puede ver, el mejor modelo a partir de esta métrica es la regresión logística con unigramas. Se considera primordial el análisis sobre el F1-Score ya que este da el balance entre recall y precisión, lo que resulta útil en este caso en donde puede ser benefico para el negocio contar con este equilibrio de prioridades. 

<img width="689" height="490" alt="image" src="https://github.com/user-attachments/assets/508192f4-a4cd-4596-9f0a-3eb8c68c5956" />

Siguiendo así, para elegir adecuadamente el modelo se revisan los resultados que se obtiene para la clase 1, la cual como se mencionó previamente es de la que menos datos se tiene. Para esto, se hace uso de uan gráfica de precisión y recall enfocada en la clase minoritaria. 

<img width="689" height="490" alt="image" src="https://github.com/user-attachments/assets/d35f5b76-9990-4d4d-b7d7-d05e518354a6" />

A partir de esta gráfica, se puede analizar a detalle que sucede con esta clase en cada modelo. En cuanto a precisión, los mejores resultados se obtienen al usar regresión logística y arboles de decisión con unigramas. En cuanto a recall, el mejor modelo es multinomial naive bayes con unigramas. En general, la métrica que menos se favorece en todos los modelos es el recall, esto indica que se tiende a tener una menor relación entre todos los que se debían detectar y los que se detectaron. Al analizar la gráfica se puede ver que el modelo de regresión logística con unigramas es el que ofrece un mejor balance entre precisión y recall. Por lo que se puede seguir apoyando como el mejor modelo global. Este análisis especifico resultaba importante puesto que en caso de que las métricas para la clase en particular variaran demasiado, se podía llegar a considerar el uso de otro modelo que garantizará resultados más uniformes entre clases. 

Finalmente, se realizó una gráfica de comparación entre todos los modelos con las 3 métricas más relevantes: F1-score, precisión y recall. Al revisar todos los modelos, se puede ver que hay una ligera superioridad del modelo de regresión logística con unigramas, con respecto a los demás modelos. Esto permite definir que es el mejor modelo para este caso en particular. Sin embargo, otros modelos como Multinomial Naive Bayes con unigramas ofrecen resultados muy similares para este problema.  

### Mejor Modelo; Regresión Logística

<img width="1089" height="490" alt="image" src="https://github.com/user-attachments/assets/936bd487-fb56-4acc-89b0-b3ef84c67f47" />

Ya que se ha escogido el mejor modelo, se genera la matriz de confusión correspondiente a aplicar este modelo sobre los datos de prueba. Como se puede ver los resultados del modelo son muy buenos, en donde la gran mayoría de las predicciones son correctas. Dentro de la clase 1, se puede ver que solo hay 2 predicciones incorrectas, cada 1 perteneciente a una de las otras clases. La clase del ODS 3 obtuvo 124 predicciones correctas y 5 incorrectas, de las cuales 4 fueron asignadas a la clase 1 y 1 a la clase del ODS 4. Finalmente, la clase 3 logró 155 predicciones correctas y 2 incorrectas, las cuales ambas fueron asignadas a la clase 1. Los resultados son muy buenos para este modelo, pero dejan ver que el desbalance de clases si llega a tener ciertos efectos en cuanto la mayor cantidad de errores se genera al asignar erroneamente datos a la clase 1. Esto puede atribuirse a que es la clase con menor cantidad de datos lo que hace que sea más dificil diferenciar cuándo un documento pertenece o no a esta clase. 

![WhatsApp Image 2025-09-13 at 4 56 32 PM](https://github.com/user-attachments/assets/a154fe5f-c6c6-4697-9dd5-9a6f480106d9)

### Interpretabilidad

<img width="1189" height="790" alt="image" src="https://github.com/user-attachments/assets/4e8fc62f-1296-482c-b343-2a99ebd69c2b" />

Como se observa en la figura previa, las características con mayores coeficientes no son necesariamente las mismas que se observan durante el entendimiento de datos. Esto puede deberse a que estas características/palabras son más específicas y únicas de cada clase, por ejemplo *mackenbach* puede hacer referencia a Johan Mackenbach, un Catedrático de Salud Pública en el Departamento de Salud Pública del Centro Médico Universitario Erasmus MC en Rotterdam (Países Bajos) [2] que ha tenido puestos imporantes dirigiendo políticas de salud en su país, por lo que cuando este aparece en una instancia, se encuentra un fuerte indicio de que la opinión de la instancia sea sobre el ODS 3 (Salud y Bienestar). Asi mismo, la OCDE (Organización para la Cooperación y el Desarrollo Económico) es una organización internacional que reúne a países con economías de mercado y sistemas políticos democráticos para promover políticas que fomenten la prosperidad, la igualdad, las oportunidades y el bienestar [3], por lo que su presencia en una opinión seguramente indicará que esta es sobre el ODS 1 (Fin de la Pobreza). De todos modos, se encuentran varias caractarísticas con coeficientes grandes que pueden aparecer en opiniones de varios ODS, por ejemplo *perpetuado*, *muestras* y "abarca".

De todos modos, de este análisis de interpretabilidad del modelo, la organzición puede encontrar ciertos términos de importancia. Por ejemplo, al notar la alta relación entre el término *mackenbach*, Johan Mackenbach e invetigación y políticas de Salud Pública, se puede concluir que esta es una persona relevante para las acciones de la ONU sobre el ODS 3, sea para consultarle y tomar información de sus investigaciones.

# Conclusiones

Los resultados del modelo permitieron clasificar las opiniones en función de sus términos más relevantes. Entre ellos, se destacan principalmente términos genéricos como *educación* y *salud* que indican el ODS de la opinión, pero también términos como *mackenbach* u *ocde* que dan más información sobre personas u organziaciones relevantes para las opiniones y estos ODS.

Con base en ello, la organización puede plantear estrategias como:

* Investigar sobre políticas e investigaciones de personas importantes dado que sus términos son relavantes en las opiniones.
* Relacionarse y establecer comunicación con organizaciones relevantes dentro de las opiniones para obtener mayor calidad de información y zonas de gestión para lograr los ODS.
* **En relación a la labor de clasificación del modelo**: Emplear el uso del modelo para clasificar las opiniones de un mayor número de ODS y a partir de los términos relevantes, recopilar información brindada por estos. De este modo se logra una clasificacion eficiente y precisa de las opiniones, y se obtiene mayor guía sobre entidades y conceptos relevantes para estos. Además, con esta información se puede plantear clasificar opiniones por regiones, y encontrar las personas, conceptos y organizaciones importantes para los ODS en estas regiones en etapas previas a campañas de la ONU en estas zonas.


Aunque ODS como el ODS 1 (Fin de la Pobreza) tuvieron menor representación en el análisis, siguen siendo relevantes y no deben descartarse de futuras iniciativas.

Esta información es valiosa porque ofrece una visión clara de las necesidades y expectativas de la comunidad, lo que permite reservar recursos y acciones con los ODS más relevantes para los beneficiarios. Además, aporta perspectiva para justificar decisiones estratégicas ante aliados y financiadores.

No obstante, la organización debe validar que los datos de entrenamiento reflejen de manera fiel la opinión general. La desproporción observada en categorías como el ODS 1 respecto a otros ODS podría introducir sesgos en los resultados. Por ello, es recomendable realizar procesos de reentrenamiento con más datos equilibrados y actualizados, asegurando una representación justa de todas las categorías.

Conocer correctamente la distribución de los ODS en las opiniones no solo permite ahorrar recursos frente a métodos de estimación tradicionales, sino también lograr un mejor entendimiento de las prioridades percibidas por la comunidad, lo cual se traduce en decisiones más informadas y proyectos más sostenibles.

Las predicciones basadas en los datos de pruebas dados se encuentran en el siguiente link
[Datos de prueba proyecto con predicciones](https://github.com/BILabsAndProjects/Proyecto1/blob/8131a4440e82e464f808149faec2c8344071ca9c/Datos%20de%20prueba_proyecto_con_predicciones.xlsx)

## Reflexión del grupo 

Al inicio de esta Wiki se determinaron las responsabilidades de cada uno de los integrantes, a continuación se hace una reflexión del trabajo de cada uno 

**Líder de Proyecto y Negocio:** Maria Alejandra Angulo Mejia. 

Encargada de la revisión de las representaciones N-Gram y de Document Similarity, además de integrar el algoritmo Multinomial Naïve Bayes (MNB). También tuvo la responsabilidad de supervisar las preentregas del grupo y de verificar que el Canvas fuera coherente con el negocio descrito.

En promedio, dedicó 12 horas distribuidas en 2 semanas para realizar todas las tareas mencionadas, incluyendo su documentación y análisis. Uno de los principales retos fue comprender cómo probar diferentes representaciones del texto en el algoritmo MNB. Este desafío se resolvió mediante la consulta de la documentación de [CountVectorizer de scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.CountVectorizer.html) y [TfidfVectorizer de scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.feature_extraction.text.TfidfVectorizer.html), además de apoyarse en el libro Text Analytics with Python: A Practitioner's Guide to Natural Language Processing [1]. 

Finalmente, se utilizó inteligencia artificial para optimizar las visualizaciones, reduciendo el espacio dentro del notebook y mejorando su presentación para facilitar la lectura por parte del usuario. Asimismo, se aplicaron correcciones de estilo en los casos en que el mensaje no resultaba del todo claro.

**Líder de datos:** David Tobón Molina.

Tuvo la labor de realizar la etapa de entendimiento y pre-procesamiento de datos previo a la extracción de características, así como el análisis de las palabras con mayor importancia. Adicionalmente se encargó de implementar el modelo de **Árbol de Decisión** y posteriormente el *Random Forest**. Por último, estuvo a cargo del recopilado y visualización de resultados, así como de el entrenamiento final del modelo y generación de predicciones sobre los datos de prueba. Su desarrollo tomó alrededor de 8 horas distribuidas en 2 sesiones durante las 2 semanas. 

Por su parte, se sirvió de la IA Generativa para decorar las visualizaciones, y lograr un aspecto visual cohesivo y completo. Además, la utilizó para conocer los métodos actuales de comprobación del idioma de los textos en Python.

**Líder de analítica:** Laura Sofia Murcia Carreño.

En esta entrega la responsabilidad que asumió fue respecto a la implementación de TF-IDF y Word2Vec. Además de implementar el modelo de regresión logística para los diferentes métodos de extracción de features que se desarrollaron. Adicionalmente, tuvo como responsabilidad evaluar que las métricas que se utilizaron fueran las adecuadas, ayudar en la creación de una presentación adecuada para transmitir efectivamente los resultados y documentar resultados con su debido análisis. Dentro del desarrollo de este proyecto se invirtió alrededor de 8 horas distribuidas dentro de 2 semanas.
En cuanto al uso de inteligencia artificial generativa, esta se utilizo principalmente como mecanismo de refinamiento de estilos para la entrega. 

## Distribución de la carga 

| Integrante                   | Carga   |
|------------------------------|---------|
| Maria Alejandra Angulo Mejia | 33.33%  |
| David Tobón Molina           | 33.33%  |
| Laura Sofia Murcia Carreño   | 33.33%  |

## Bibliografía

[1] D. Sarkar, "Text Classification," in *Text Analytics with Python: A Practitioner's Guide to Natural Language Processing*, 2nd ed. Berkeley, CA, USA: Apress, 2019, ch. 4.
[2] BBVA, “Johan Mackenbach,” Fundación BBVA. Accessed: Sept. 13, 2025. [Online]. Available: https://www.fbbva.es/ponentes/johan-mackenbach/
[3] OECD, “The Organisation for Economic Co-operation and Development,” OECD. Accessed: Sept. 13, 2025. [Online]. Available: https://www.oecd.org/en.html


