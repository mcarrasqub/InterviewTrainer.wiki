# 1. Project requirements


### 1.1 Functional requirements

| ID | Requirement description | Developed | Sprint |
|---:|-------------------------|:---------:|:-----:|
| FR-02 | THE SYSTEM SHALL BE ABLE TO INTEGRATE WITH the GPT OR GEMINI API TO GENERATE questions AND PROCESS answers IN real time SIMULATING an interview. | [x] | S1 |
| FR-03 | WHILE the user is in the conversation interface THE SYSTEM SHALL DISPLAY the AI responses in a coherent way. | [x] | S1 |
| FR-04 | DURING the whole interview session THE SYSTEM SHALL MAINTAIN the state/context of the conversation. | [x] | S1 |
| FR-05 | THE SYSTEM SHALL VALIDATE AND NORMALIZE all the user inputs ENSURING they are not empty AND contain no unnecessary spaces. | [x] | S1 |
| FR-14 | HE SYSTEM SHALL IMPLEMENT a secure registration and login mechanism STORING credentials in an encrypted way. | [x] | S1 |
| FR-16 | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO LOG OUT at any time FINALIZING the active session correctly. | [x] | S1 |
| FR-17 | AFTER a successful login THE SYSTEM SHALL DISPLAY a welcome/dashboard screen WITH OPTIONS TO start an interview. | [x] | S1 |
| FR-08 | THE SYSTEM SHALL COSTUMIZE the interview questions based on the user's role. | [x] | S2 |
| FR-06 | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO SELECT a job role FROM a predefined list IN ORDER TO personalize the interview. | [x] | S2 |
| FR-09 | THE SYSTEM SHALL ASK the AI to identify key soft skills demonstrated in the user’s responses (e.g., empathy, leadership, communication). | [x] | S2 |
| FR-10 | THE SYSTEM SHALL BE ABLE TO REQUEST the AI TO ESTABLISH standardized metrics FOR EACH soft skill ACCORDING TO the predefined prompt provided by the developer. | [x] | S2 |
| FR-11 | THE SYSTEM SHALL EVALUATE the responses based on the standarized metrics. | [x] | S2 |
| FR-12 | AFTER the session, THE SYSTEM SHALL DISPLAY AI-generated feedback highlighting strengths and areas for improvement. | [x] | S2 |
| FR-18 | The system shall store the score obtained by the user in each training session. | [x] | S2 |
| FR-15 | The system shall store the score obtained by the user in each training session. | [x] | S2 |
| FR-13 | AFTER each training session, THE SYSTEM SHALL DISPLAY the score obtained by the user. | [x] | S2 |
| FR-19 | After the session, the system shall display a leaderboard showing the user’s accumulated score compared to other users in the same role, incorporating gamification elements | [x] | S3 |
| FR-20 | THE SYSTEM SHALL DISPLAY basic performance analytics INCLUDING charts that illustrate improvement over time AND performance per interview per soft skill. | [x] | S3 |
| FR-21 | THE SYSTEM SHALL DISPLAY the user's profile name AND information IN the profile tab. | [x] | S3 |
| FR-21 | BEFORE interrupting an interview session THE SYSTEM SHOULD DISPLAY a confirmation prompt TO prevent accidental cancellation. | [x] | S3 |
| FR-22 | THE SYSTEM SHALL PRESENT EXACTLY SEVEN QUESTIONS IN EACH INTERVIEW SESSION. | [x] | S3 |
| FR-23 | THE SYSTEM SHALL APPLY A USER INTERFACE THEME CONSISTENT WITH THE MAGNETO COLOR PALETTE. | [x] | S4 |
| FR-24 | THE SYSTEM SHALL PROVIDE AN INTUITIVE USER INTERFACE THAT ALLOWS USERS TO NAVIGATE, UNDERSTAND, AND INTERACT WITH ALL FEATURES | [x] | S4 |
| FR-25 | THE SYSTEM SHALL DISPLAY MOTIVATIONAL PHRASES AT SPECIFIC MOMENTS DURING THE INTERVIEW SESSION | [x] | S4 |
| FR-26 | THE SYSTEM SHALL INCORPORATE LUMO’S VOICE TO DELIVER AUDIO FEEDBACK AND READ QUESTIONS | [x] | S4 |
| FR-27 | THE SYSTEM SHALL RECORD AND DISPLAY ACCUMULATED TIME STATISTICS FOR EACH INTERVIEW SESSION | [x] | S4 |
| FR-28 | THE SYSTEM SHALL DISPLAY TIMER POP-UPS DURING THE INTERVIEW SESSION TO NOTIFY THE USER ABOUT REMAINING TIME | [x] | S4 |
| FR-29 |  THE SYSTEM SHALL CALCULATE A TIME MANAGEMENT SCORE FOR EACH INTERVIEW SESSION BASED ON THE USER’S RESPONSE TIME FOR EVERY QUESTION COMPARED TO THE EXPECTED TIME RANGE. | [x] | S4 |
| FR-1 |  THE SYSTEM SHALL SET THE USER ROLE TO “GENERAL” WHEN NO ROLE IS SELECTED BEFORE STARTING THE INTERVIEW. | [] |  |

---

# 2. System design

## 2.1 Deployment view

<Brief description of the runtime topology and environments.>


**Diagram**  
![Imagen de WhatsApp 2025-10-16 a las 18 32 22_65dd0d6f](https://github.com/user-attachments/assets/b399d3a1-651c-4be2-b8e4-f740247a2802)


## 2.2 Implementation view (Component diagram)



**Diagram**  
![Imagen de WhatsApp 2025-10-16 a las 18 51 14_3095a2d2](https://github.com/user-attachments/assets/c2dd1bdb-87f8-46c2-bb66-1f0dcba44bd4)

## 2.3 Data model


**Diagram**  
![UML class - DiagramaER](https://github.com/user-attachments/assets/fdf374fe-72de-415a-a488-fb2bfd2fc072)

## 3. Usability analysis

| Comment / Observation | Possible improvement action | Improvement implementation (Yes / No) |
|-----------------------|-----------------------------|----------------------------------------|
| Some users did not easily identify the “Start Interview” button. | Increase its size, add an icon, and improve contrast using the MAGNETO palette. | Yes |
| The final feedback screen was clear, but users wanted a more visible breakdown per soft skill. | Reorganize the feedback section to highlight per-skill evaluation first. | No |
| Timer pop-ups appeared unexpectedly for new users. | Add a short onboarding message explaining how timers work. | No |
| Long question texts were hard to read on smaller screens. | Implement responsive design improvements for better readability on mobile. | No |
| Motivational phrases were present but went unnoticed by most users. | Increase visual emphasis: larger text, distinct color, subtle animation. | Yes |
| Lumo’s voice feature was appreciated, but the activation button was not obvious. | Relocate the voice activation button and add visual feedback when active. | Yes |



---

# 3. Repository

> The repository includes commits from every team member. Each commit message references the requirement ID (e.g., `feat(auth): FR-01 user signup with email/password`).

- **Main branches**: `main`, `develop`  
- **Feature branches**: `feature/ai-assistant`, `feature/jobs-crud`, …
- **Conventional commits** (recomendado): `feat`, `fix`, `docs`, `refactor`, `test`, `chore`

**Links**
- Repo: <https://github.com/<org>/<repo>>
- Project board: <https://github.com/<org>/<repo>/projects/1>

<details>
  <summary><strong>Commit message template</strong></summary>

#4 Video 
- Link: 
