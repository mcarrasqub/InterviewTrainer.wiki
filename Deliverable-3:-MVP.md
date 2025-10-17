# 1. Architecture & Data

## 1.1. Deployment Diagram


![Imagen de WhatsApp 2025-10-16 a las 18 32 22_65dd0d6f](https://github.com/user-attachments/assets/b399d3a1-651c-4be2-b8e4-f740247a2802)
## Nuevos componentes o detalles añadidos:

Más librerías listadas dentro de la sección Installed from the project → Libraries:

•	google-generative-ai

•	numpy

•	pandas

•	matplotlib

•	pillow

•	tabulate

•	python-decouple

## Nueva base de datos con tablas adicionales:

Se agregan UserAnalytics y una segunda caja de FeedbackReport.



## 1.2. Component Diagram
![Imagen de WhatsApp 2025-10-16 a las 18 51 14_3095a2d2](https://github.com/user-attachments/assets/c2dd1bdb-87f8-46c2-bb66-1f0dcba44bd4)

## Nuevos elementos agregados en el nuevo diagrama 
### 1. Separación por componentes lógicos más clara

Se introduce un nuevo componente central llamado Lumo Project Core, que antes no existía.
Este componente actúa como núcleo del sistema dentro del Servidor Django, encargado de la configuración y de la comunicación entre las apps y los artefactos.

### 2. Nuevos artefactos representados

Se agregan explícitamente dos artefactos:

•	.env → Archivo de configuración de entorno.

•	db.sqlite3 → Base de datos local.


### 3. Nuevas interfaces definidas

•	IHttpRequest: Define la interacción entre el cliente web y el servidor.

•	IWeb_Response: Especifica el canal de respuesta del servidor hacia el cliente.

•	IGeminiService: Representa la conexión hacia el servicio externo de Gemini API.

•	IConfigFile y IDatabaseAccess: Representan los puntos de interacción internos del servidor con el archivo .env y la base de datos db.sqlite3.


### 4. Nuevo componente externo

Se añadió explícitamente el Servicio externo (GEMINI API) como componente separado, con su respectiva interfaz de comunicación (IGeminiService).


### 5. Reorganización de las aplicaciones internas

Las apps Evaluation e Interview Trainer se mantienen, pero ahora están contenidas dentro del “Servidor Django”.

## 1.3 Data Model
![UML class - DiagramaER](https://github.com/user-attachments/assets/1bb8e7db-96e3-49e1-9464-2589ddf7f46c)
## 1. Nuevas tablas o entidades

### UserAnalytics 
Nueva entidad completa que no existía antes.
Contiene campos analíticos como:

•	total_sessions_evaluated

•	average_overall_score

•	strongest_competency

•	weakest_competency

•	total_questions_answered

•	total_session_times_minutes

•	last_updated

Esta tabla conecta con UserProfile y permite almacenar métricas globales de desempeño por usuario.
(No aparece en el diagrama pasado).

## 2. Campos nuevos o modificados
### En UserProfile

Se mantiene igual, pero el nuevo diagrama  añade los tipos de datos (INT, VARCHAR, DATETIME).

También detalla la clave primaria (PK) y la fecha de creación created_at.

### En ChatMessage

Se mantiene la misma estructura, pero:

En el diagrama nuevo los tipos de datos están especificados (BOOLEAN, TEXT, DATETIME).

En el diagrama pasado no se indican tipos ni restricciones.

En InterviewSession

### Se agregan atributos nuevos:

•	updated_at

•	is_active

•	is_completed

•	questions_asked

Además, el nuevo diagrama define claramente la clave foránea (FK) user_id y su tipo.

El pasado no tenía updated_at ni los indicadores booleanos.

### En CompetencyDefinition

En el diagrama pasado aparece el índice UK(order, name) (clave única compuesta).
En el nuevo no se muestra esta restricción.

En el nuevo se añaden tipos de datos (TEXT, VARCHAR(50)...) y un campo nuevo:

•	evaluation_criteria

### En CompetencyScore

En el diagrama nuevo se redefine:

(FK) report_id y (FK) competency_id 

### Campos nuevos: 
competency_name y feedback.


### En FeedbackReport

El diagrama nuevo es más completo:

Añade los campos performance_level, session_duration_minutes, generated_at y is_final. Además, define los tipos de datos (TEXT, FLOAT, DATETIME, BOOLEAN).

## 3. Relaciones nuevas o modificadas

UserAnalytics ↔ UserProfile → Nueva relación de 1 a 1 (no existía).

CompetencyScore ↔ FeedbackReport → Reemplaza la antigua relación con InterviewSession.
Ahora las puntuaciones se asocian a los reportes, no directamente a las sesiones.

En el diagrama nuevo, todas las relaciones tienen multiplicidad y sentido lógico (PK/FK).

En el pasado, las relaciones eran más conceptuales, sin claves ni direccionalidad explícita.

# 2 Corporate Image

## Logo 
<img width="862" height="326" alt="ChatGPT Image Oct 16, 2025, 05_33_20 PM" src="https://github.com/user-attachments/assets/7a9fcfe0-08f3-4096-b564-bc0fac97991f" />

## Slogan
_Gana confianza. Gana oportunidades._

## Paleta de colores
•	#667eea
•	#4F46E5
•	#7C3AED
•	#764ba2

<img width="428" height="429" alt="image" src="https://github.com/user-attachments/assets/ffa00d10-a984-40a4-8230-8aee21a4729d" />





## Main interfaces
<img width="724" height="415" alt="image" src="https://github.com/user-attachments/assets/757b6482-5574-484a-addb-c01141b440fa" />
<img width="723" height="416" alt="image" src="https://github.com/user-attachments/assets/e5fc1dfa-31ed-4f0b-8ccd-7661c04cb23a" />
<img width="567" height="695" alt="image" src="https://github.com/user-attachments/assets/0538469b-d235-4ded-a602-6087781bb302" />
<img width="675" height="388" alt="image" src="https://github.com/user-attachments/assets/22609694-4b65-486e-9a54-04bd7b28836f" />
<img width="687" height="395" alt="image" src="https://github.com/user-attachments/assets/2abfb7bd-19ef-426e-b577-282a5ce7e5bc" />






## Repository
### Links
## Repo: https://github.com/mcarrasqub/InterviewTrainer.git
## Wiki: https://github.com/mcarrasqub/InterviewTrainer/wiki
## Issues: https://github.com/mcarrasqub/InterviewTrainer/issues

## Video 

URL youtube: [https://youtu.be/-KKXCmAZNkQ?si=TBrlJycZxSgZSKu5] 