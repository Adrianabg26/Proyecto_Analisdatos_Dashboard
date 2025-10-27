
# Proyecto: Análisis del uso de asistentes de IA en la vida estudiantil

# Descripción del Proyecto
Este proyecto analiza el uso de inteligencia artificial en contextos académicos, utilizando un conjunto de datos que registra sesiones de estudiantes. El objetivo es comprender cómo interactúan con la IA, identificar patrones de uso por disciplina y tipo de tarea , qué nivel de satisfacción expresan, cómo varían los resultados según el número de prompts utilizados y si vuelven a utilizar el servicio.

# La herramienta principal utilizada para el análisis, limpieza y visualización fue Microsoft Excel, mediante tablas dinámicas, segmentadores y KPI personalizados.

# Estructura del Proyecto
Proyecto - DataProject Dashboard & Análisis de Datos /

ai_assistant_usage_student_life.csv	Dataset original

AI_Assistant_Dashboard.xlsx	Archivo principal con limpieza, análisis y dashboard

AI Assistant Usage in Student Life.pdf	Documento explicativo con resultados clave

README.md	Este archivo, con contexto y guía del proyecto

# Transformación y limpieza de datos
Para garantizar un análisis correcto y homogéneo de los datos, se aplicaron las siguientes transformaciones:
1.	SatisfactionRating: normalizado en una escala 1–5.
2.	UsedAgain: convertido a variable booleana (True/False).
3.	SessionLengthMin: corregido, algunos registros estaban en segundos. Se normalizó a minutos.
4.	AI_AssistanceLevel: recodificado a categorías Low, Medium, High, Very High. 
5.	SessionDate: desglosado en meses, creando una nueva columna nombrada “mes”.

# Análisis descriptivo realizado
•	Promedios de duración por nivel educativo y disciplina.

•	Satisfacción media por tipo de resultado (FinalOutcome).

•	Relación entre número de prompts y éxito de la sesión.

•	Asociación entre satisfacción y reutilización del asistente.

# Elementos del Dashboard
El dashboard en Excel contiene:

•	KPIs generales (Duración promedio, satisfacción, tareas completadas, reutilización).

•	Gráficos de barras que nos ayudan a ver la distribución por disciplinas, nivel de estudios, tareas y nivel de asistencia,. Gráfico de anillos para el resultado final de la tarea, y tabla que relaciona estos resultados con el número de prompts.

•	Segmentadores por meses, nivel de estudiante y tarea.

•	Gráfico de tendencias: evolución mensual del uso.
________________________________________
# Conclusiones
•	Las sesiones más exitosas tienden a tener menos de 10 prompts.

•	Los estudiantes utilizan la IA, principalmente, para redacción y apoyo académico.

•	No siempre más duración implica mejor resultado.

•	El nivel académico y la disciplina influyen en la forma en que se utiliza la IA.

•   La satisfacción no es un factor determinante en el rehúso, por ejemplo, algunos estudiantes que abandonaron la tarea, repitieron.
________________________________________
# Fuentes
•	Dataset en Kaggle: AI Assistant Usage in Student Life
