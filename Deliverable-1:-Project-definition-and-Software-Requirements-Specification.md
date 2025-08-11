# Deliverable 1

## 1. Introduction

### 1.1 Purpose
Our software is a tool for people who want to perform better at interviews and through a AI powered simulations get more confident.

### 1.2 Scope
Lumo is a program that provides a way to improve your interview skills over time with the help of AI generated questions and meaningful feedback. It will include interview simulations and standardized performance analytics. 

### 1.3 Product Overview

#### 1.3.1 Product Perspective
Lumo is a web app that through AI powered interview sessions can give a realistic interview experience and helpful feedback to the user about main skills (empathy, leadership, communication, etc) and customize their experience based on general roles in the workforce. The user will be able to track their process because of the persistence of the data. 

#### 1.3.2 Product Functions
Lumo’s main function is to be a realistic interview trainer with the advantages of performance analytics and real time feedback.

#### 1.3.3 User Characteristics
Lumo’s users vary in ages, but our target group are mainly young adults and adults looking for a job with basic knowledge of technology that want a realistic interview experience to get more confident during real life interviews, improve their performance and increase their chance to get an offer. 

#### 1.3.4 Limitations
Our biggest limitation will be the tokens from the API, limiting the questions in a session to 10-15 questions. Also as a web application it depends on internet connection. 

### 1.4 Definitions
- **AI**: Artificial Intelligence.   
- **API**: Application Programming Interface.
- **Tokens**: The fundamental units of text that AI models use to understand and generate language 
- **Framework**: The fundamental units of text that AI models use to understand and generate language 

---

## 2. References

- [Next.js](https://nextjs.org/docs/app )  
- [React](https://react.dev/)
- [TypeScript](https://www.typescriptlang.org/docs/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [shadcn/ui (Headless UI components)](https://ui.shadcn.com/)
- [Radix UI Primitives (underlying accessible primitives used by shadcn/ui)](https://www.radix-ui.com/primitives/docs/overview/introduction)
- [Lucide React (icons)](https://lucide.dev/)
- [Vercel (deployment, previews)](https://vercel.com/docs)
- [Django documentation](https://docs.djangoproject.com/en/stable)

---

## 3. Specific Requirements

### 3.1 External Interfaces
- **OpenAI API**
- **Django**
- **SQLite**
- **Bootstrap (via templates)**
- **JavaScript & Fetch API**

### 3.2 Functions
- **FR-01** – The system shall allow users to communicate with the AI using natural language (text-based), simulating a realistic soft skills interview experience. 

- **FR-02** – The system shall generate dynamic, context-aware interview questions and follow-up prompts by integrating the Gemini API. 

- **FR-03** – The system shall display AI-generated questions in real time, maintaining coherent conversation flow. 

- **FR-04** – The system shall save the state of each conversation with the AI during the session to ensure continuity (context tracking). 

- **FR-05** – The system shall validate user inputs before sending them to the AI (e.g., handling empty inputs). 

- **FR-06** – The system shall allow users to choose a general role in the workforce (e.g., sales, marketing, development, HR). 

- **FR-07** – If the user does not choose a role, then the system shall set the role to “GENERAL.” 

- **FR-08** – The system shall customize the interview questions based on the user's selected role. 

- **FR-09** – The system shall request the AI to identify key soft skills demonstrated in the user’s responses (e.g., empathy, leadership, communication). 

- **FR-10** – The system shall define standardized metrics for each soft skill. 

- **FR-11** – The system shall allow the AI to evaluate user responses based on the standardized metrics. 

- **FR-12** – After the session, the system shall display AI-generated feedback highlighting strengths and areas for improvement 

- **FR-13** – After the session, the system shall display the overall score for the training session. 

- **FR-14** – The system shall provide users with the ability to register in order to store and track personal progress. 

- **FR-15** – The system shall provide users with the ability to log in to store and track personal progress. 

- **FR-16** – The system shall provide users with the ability to log out at any time to securely end their session. 

- **FR-17** – After login, the system shall display a welcome screen or dashboard. 

- **FR-18** – The system shall store each training session result in the user’s session history. 

- **FR-19** – The system shall display the user's profile name and information in the profile tab. 

- **FR-20** – The system shall conduct structured mock interviews consisting of 10 to 15 questions aimed at evaluating the user's soft skills. 

- **FR-21** – The system shall show basic performance analytics (e.g., charts showing improvement over time and per interview for each soft skill). 

### 3.3 Usability Requirements
- **US-01** – THE SYSTEM SHALL DISPLAY a responsive web interface that adapts to desktop, tablet, and mobile devices. 

- **US-02** – THE SYSTEM SHALL DISPLAY an intuitive user interface to ensure ease of navigation and focus on training content. 

- **US-03** –THE SYSTEM SHALL MAINTAIN a consistent color scheme, typography, and component styling across all pages to reduce cognitive load and improve navigation. 

- **US-04** – THE SYSTEM SHALL PROVIDE immediate and clear visual or textual feedback after each user action  

### 3.4 Performance Requirements
- **PF01** - After the user clicks “start interview” the system shall display the first question within 3 seconds. 

- **PF-02** - The system shall display AI-generated questions within 3 seconds after the user sends a valid input. 

- **PF-03** - After the user completes an interview session the system shall display the evaluation score and feedback within 6 seconds. 

- **PF-04** - After reconnection or page refresh the system shall restore the user’s interview session context within 2 seconds. 

- **PF05** - While the interview is active the system shall update timers within 1 second delay. 

- **PF06** - The system shall load the login page within 4 seconds. 

### 3.5 Logical Database Requirements
- **DB-01** - THE SYSTEM SHALL STORE each conversation in a Conversations table, linking it to the corresponding user and training session. 

- **DB-02** - THE SYSTEM SHALL STORE the current role, question index, and conversation context in JSON format within a Conversation_state table for session continuity. 

- **DB-03** - THE SYSTEM SHALL STORE each message in the Messages table with a message_type field supporting: question, answer, feedback, and system

- **DB-04** - THE SYSTEM SHALL STORE soft skills (e.g., empathy, leadership, communication) in a Skills table to allow per-skill evaluation.  

- **DB-05** - THE SYSTEM SHALL STORE evaluation results in an Evaluations table per session or attempt, including evaluator type (AI or human), per-skill scores in JSON, and an overall score ranging from 0 to 100.  

- **DB-06** - THE SYSTEM SHALL STORE the latest overall session score with a unique “latest” flag per session.

- **DB-07** - THE SYSTEM SHALL STORE user profile data including display_name, avatar_url, and an optional role_preference_id in the Profiles table.

- **DB-08** - THE SYSTEM SHALL PROVIDE a Session_history view summarizing sessions with fields for role, score, and timestamps for start and completion. 

### 3.6 Design Constraints

#### 3.6.1 Technological Constraints 

- **API Usage Limits** – The systems’s AI-driven interview sessions are limited by the token allowance of the AI API, restricting each mock interview to 10-15 questions. 

- **Platform Scope** - The application will be delivered as a web app only; no native mobile or desktop versions are planned in this phase. 

- **Internet Dependence** – The app requires a stable internet connection to access IA services and store session data. 

- **Backend Framework** – Backend must be implemented in Django (Python) with a SQLite database for persistent storage in this initial release. 

#### 3.6.2 Environmental Constraints 

- **Browser Compatibility** – Must support the latest stable version of Chrome, Firefox, and Safari. 

#### 3.6.3 Resource Constraints 

- **Team Skillset** - Development is limited to the team’s existing profiency JavaScript, Django, and AI API integrations. 

- **Budget Limitations** – Any additional third-party tools or API credits must be approved within the allocated project Budget. 

- **Human Resource Constraints** – This project will be developed by a small team of students with limited availability due to academic schedules. This restricts total weekly working hours and may slow feature development. 

#### 3.64 Regulatory & Compliance Constraints 

- **Privacy & Data Protection** – Must comply with applicable privacy regulations when handling personal data. 

- **Data Retention** - User Data and analytics must be restored to securely and accessible only to authenticated users. 

---

## 4. Video
[Link to the video](https://eafit-my.sharepoint.com/:v:/g/personal/sgallol2_eafit_edu_co/EUfEoSevT_1BgOiopGBKTPgBZHQVSBrPHHeUlSXyuo0LQA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=186Lko)

