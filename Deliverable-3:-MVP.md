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

## Nuevos elementos agregados en el nuevo diagrama (primera imagen)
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


###4. Nuevo componente externo

Se añadió explícitamente el Servicio externo (GEMINI API) como componente separado, con su respectiva interfaz de comunicación (IGeminiService).


###5. Reorganización de las aplicaciones internas

Las apps Evaluation e Interview Trainer se mantienen, pero ahora están contenidas dentro del “Servidor Django”.




#### **Main Components**
This component manages all logic related to interview simulation and conversational interaction with AI.
It includes functions for:
- User registration and interview type selection (register, select_interview_type).
- Starting and managing chat sessions (chat, chat_session, session_detail).
- Sending and receiving messages (send_message).
- Generating AI responses (generate_response).
- User profile configuration (profile_settings).
- Querying sessions (get_sessions).

#### **Evaluation**
This component is responsible for the automatic evaluation of interviews and competency analysis.
It includes functions for:

- Generating and displaying detailed feedback per session (session_feedback, get_session_evaluation).
- Analyzing user progress and performance (competency_analysis, get_user_analytics).
- Generating reports and summaries (generate_report).
- Querying evaluation history and user dashboard.

#### **accounts (Django)**
This component uses Django’s standard authentication system for user management:

- User registration.
- Login and logout.

#### **relationships**
interview_trainer depends on accounts for user authentication and profile management and interview_trainer interacts with evaluation to request feedback generation and competency analysis at the end of an interview.

## Data Model

![datamodel](https://github.com/user-attachments/assets/dc54c242-5898-4321-a9a5-5bdf458cc3e7)

# MockUps
## 1
![1](https://github.com/user-attachments/assets/c4ad59ba-8fb2-462b-89c1-381c1ee89cc0)

## 2
![2](https://github.com/user-attachments/assets/bbeb39c1-1e4f-4826-9acd-893b3cf14f69)

## 3
![3](https://github.com/user-attachments/assets/d548b463-fdf2-464b-9ab1-442c6d07fb35)

## 4
![4](https://github.com/user-attachments/assets/04a34e6f-aaab-4705-9e31-a4bedf16173a)

## 5
![5](https://github.com/user-attachments/assets/d2abd180-5205-4bee-a8ea-91c07652eb78)

## 6
![6](https://github.com/user-attachments/assets/c6c61367-cdac-4e1a-a051-04e5054e8f4d)


## Repository
### Links
## Repo: https://github.com/mcarrasqub/InterviewTrainer.git
## Wiki: https://github.com/mcarrasqub/InterviewTrainer/wiki
## Issues: https://github.com/mcarrasqub/InterviewTrainer/issues

## Video 

URL youtube: https://youtu.be/meD0lXWnTlk?si=K4229GCpNDWpQWPh