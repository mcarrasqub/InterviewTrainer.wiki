
| ID  | Prioritization | Requirement                         | Description |
|-----|----------------|-------------------------------------|-------------|
| 1   | M              | Natural language conversation       | THE SYSTEM SHALL ALLOW users to communicate with the AI using natural language (text-based), simulating a realistic soft skills interview experience. |
| 2   | M              | GPT API integration                 | THE SYSTEM SHALL INTEGRATE with the OpenAI GPT API to generate dynamic, context-aware interview questions and follow-up prompts. |
| 3   | M              | AI response processing              | THE SYSTEM SHALL PROCESS and display AI-generated responses in real time, maintaining coherent conversation flow. |
| 4   | M              | Session management with AI          | THE SYSTEM SHALL MAINTAIN the state of each conversation with the AI during the session to ensure continuity (context tracking). |
| 5   | M              | Input validation and preprocessing  | THE SYSTEM SHALL VALIDATE and preprocess user inputs before sending them to the AI (e.g., trimming whitespace, handling empty inputs). |
| 6   | M              | Intuitive UI                                                  | THE SYSTEM SHALL DISPLAY an intuitive user interface to ensure ease of navigation and focus on training content. |
| 7   | M              | Performance tagging                 | THE SYSTEM SHALL ALLOW the AI to tag or identify key soft skills demonstrated in the user’s responses (e.g., empathy, leadership, communication). |
| 8   | M              | Feedback generation                 | THE SYSTEM SHALL DISPLAY AI-generated feedback after the session, highlighting strengths, areas for improvement, and a soft skills score summary. |
| 9   | M              | Responsive design                                             | THE SYSTEM SHALL DISPLAY a responsive web interface that adapts to desktop, tablet, and mobile devices. |
| 10   | M              | Register and log in                                           | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO REGISTER and LOG IN in order to store and track personal progress. |
| 11  | M              | Log out functionality                                         | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO LOG OUT at any time to securely end their session. |
| 12  | M              | Welcome screen/dashboard                                      | THE SYSTEM SHALL DISPLAY a welcome screen or dashboard after login showing available roles and training options. |
| 13   | M              | Session history                                               | THE SYSTEM SHALL STORE AND DISPLAY EACH training session result in the user’s session history. |
| 14  | M              | Structured mock interviews                      | THE SYSTEM SHALL CONDUCT structured mock interviews consisting of 10 to 15 questions aimed at evaluating the user's soft skills. |
| 15  | M              | Soft skills performance analytics               | THE SYSTEM SHALL SHOW basic performance analytics (e.g., charts showing improvement over time and for each interview per soft skill). |
| 16  | M              | Soft skill scoring with ChatGPT API            | THE SYSTEM SHALL USE the ChatGPT API to evaluate the user's responses and RETURN a standardized score for each assessed soft skill (e.g., communication, empathy, leadership). |
| 16  | S              | Timed responses                     | THE SYSTEM SHOULD LIMIT user response time per question to simulate real interview pressure and fluency. |
| 17  | S              | Countdown timer                                               | THE SYSTEM COULD DISPLAY a countdown timer during timed interviews to help users manage time effectively. |
| 18  | S              | Interrupt interview      | THE SYSTEM SHOULD PROVIDE the user WITH THE ABILITY TO pause or end the interview session at any moment. |
| 19  | S              | Interview tips or quotes                                      | THE SYSTEM SHOULD DISPLAY short interview tips or motivational quotes after the completion of interview simulation. |
| 20  | S              | Gamification elements                                         | THE SYSTEM SHOULD DISPLAY gamified elements such as streaks or badges to encourage continued engagement and motivation. |
| 21  | S              | Submission confirmation                                       | THE SYSTEM SHOULD DISPLAY a confirmation prompt before ending an interview session to prevent accidental submission. |
| 22  | S              | Tip-based interaction guidance      | THE SYSTEM SHOULD DISPLAY short guidance messages (e.g., “Keep answers concise”) to assist users during the interview. |
| 23  | C              | Scoring benchmarks                                            | THE SYSTEM SHOULD DISPLAY scoring benchmarks after a interview, using descriptive labels such as "Beginner", "Ready", or "Expert" to help users interpret their performance. |
| 24  | C              | Voice input using speech-to-text    | THE SYSTEM COULD ALLOW voice input using speech-to-text to simulate verbal responses. |
| 25  | C              | Emotion or tone detection (text-based) | THE SYSTEM COULD ANALYZE user responses to detect emotional tone (e.g., confidence, empathy, nervousness) using text-based emotion classification models. |
| 26  | C              | Leaderboard                                                   | THE SYSTEM COULD DISPLAY a leaderboard that compares user performance anonymously to encourage optional competitive motivation. |
| 27   | C              | AI tone adjustment                  | THE SYSTEM SHOULD ALLOW configuration of the AI’s tone or style (e.g., formal HR, casual recruiter) to simulate different interview environments. |
| 28   | W              | Conversation logging                | THE SYSTEM SHALL STORE the full transcript of each interview session for future review and feedback analysis. |
| 29  | W              | Loading indicator                                             | THE SYSTEM SHALL DISPLAY a loading indicator while the AI interview simulation is initializing to inform the user of the process status. |
| 30  | W              | Multilingual support      | THE SYSTEM COULD PROVIDE multilingual support to allow users to interact with the interface and complete interviews in different languages. |
| 31  | W              | Anonymous data collection | THE SYSTEM COULD COLLECT user interaction data anonymously for future system improvements and performance analytics. |