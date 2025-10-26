
| ID  | Prioritization | Requirement                         | Description |
|-----|----------------|-------------------------------------|-------------|
| 1   | M✅              | Natural language conversation       | THE SYSTEM SHALL ALLOW users to communicate with the AI using natural language (text-based), simulating a realistic soft skills interview experience. |
| 2   | M✅              | GPT API integration                 | THE SYSTEM SHALL GENERATE dynamic, context-aware interview questions and follow-up prompts integrating the OpenAI GPT API. |
| 3   | M✅              | AI response processing              | THE SYSTEM SHALL DISPLAY AI-generated questions in real time, maintaining coherent conversation flow. |
| 4   | M✅              | Session management with AI          | THE SYSTEM SHALL SAVE the state of each conversation with the AI during the session to ensure continuity (context tracking). |
| 5   | M✅              | Input validation and preprocessing  | THE SYSTEM SHALL VALIDATE user inputs before sending them to the AI (e.g., handling empty inputs). |
| 6   | M✅              | Election of a role                 | THE SYSTEM SHALL ALLOW the users to choose a general role in workforce to (e.g., sales, marketing, development, HR). |
| 7   | C✖️              | Default role                | IF THE USER doesnt choose a role THEN THE SYSTEM SHALL set it as "GENERAL" |
| 8   | M✅              | Costumizable interview                 | THE SYSTEM SHALL COSTUMIZE the interview questions based on the user's role. |
| 9   | M✅              | Performance tagging                 | THE SYSTEM SHALL ASK the AI to identify key soft skills demonstrated in the user’s responses (e.g., empathy, leadership, communication). |
| 10   | M✅              | Stablishing metrics  | THE SYSTEM SHALL STABLISH standarized metrics for each soft skill |
| 11   | M✅              | Calculation of scores  | THE SYSTEM SHALL ALLOW the AI to EVALUATE the responses based on the standarized metrics |
| 12   | M✅              | Feedback generation                 | AFTER the session, THE SYSTEM SHALL DISPLAY AI-generated feedback highlighting strengths and areas for improvement. |
| 13   | M✅              | Session score                                               | AFTER the session, THE SYSTEM SHALL DISPLAY EACH training session score. |
| 14   | M✅              | Register                                           | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO REGISTER in order to store and track personal progress. |
| 15   | M✅              | Log in                                           | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO LOG IN in order to store and track personal progress. |
| 16  | M✅              | Log out functionality                                         | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO LOG OUT at any time to securely end their session. |
| 17  | M✅              | Welcome screen/dashboard                                      | AFTER login, THE SYSTEM SHALL DISPLAY a welcome screen or dashboard. |
| 18   | M✅              | Session history                                               | THE SYSTEM SHALL STORE EACH training session result in the user’s session history. |
| 19   | M✅             | Profile                                               | THE SYSTEM SHALL DISPLAY the user's profile name and information in the profile tap. |
| 20  | M✅              | Structured mock interviews                      | THE SYSTEM SHALL CONDUCT structured mock interviews consisting of 5 to 10 questions aimed at evaluating the user's soft skills. |
| 21  | M✅              | Soft skills performance analytics               | THE SYSTEM SHALL SHOW basic performance analytics (e.g., charts showing improvement over time and for each interview per soft skill). |
| 22  | S✅              | Countdown timer                                               | THE SYSTEM SHOULD DISPLAY a countdown timer to simulate real interview pressure and fluency. |
| 23  | S✅              | Interrupt interview      | THE SYSTEM SHOULD PROVIDE the user WITH THE ABILITY TO end the interview session at any moment. |
| 24  | S✅              | Interruption conditions      | IF THE USER INTERRUPTS the session THEN THE SYSTEM SHOULD DISPLAY a message saying that the system is unable to asses a score or feedback |
| 25  | S✅              | Interruption confirmation      | BEFORE interrupting an interview session, THE SYSTEM SHOULD DISPLAY a confirmation prompt to prevent accidental cancellation. |
| 26  | S👌              | Interview tips or quotes                                      | THE SYSTEM SHOULD DISPLAY short interview tips or motivational quotes after the completion of interview simulation. |
| 27  | S✅              | Gamification elements                                         | THE SYSTEM SHOULD DISPLAY gamified elements such as streaks or badges to encourage continued engagement and motivation. |
| 28  | S              | Submission confirmation                                 | THE SYSTEM SHOULD DISPLAY a confirmation button for user before ending an interview session to prevent accidental submission. |
| 29   | S✅              | Stablishing scoring benchmarks  | THE SYSTEM SHOULD STABLISH standarized scoring benchmarks for each level( "Beginner", "Ready", or "Expert") |
| 30  | S✅              | Scoring benchmarks                                            | AFTER an  interview session, THE SYSTEM SHOULD DISPLAY scoring benchmarks such as "Beginner", "Ready", or "Expert". | 
| 31  | C              | Voice input using speech-to-text    | THE SYSTEM COULD ALLOW voice input using speech-to-text to simulate verbal responses. |
| 32  | C              | Emotion or tone detection (text-based) | THE SYSTEM COULD ANALYZE user responses to detect emotional tone (e.g., confidence, empathy, nervousness) using text-based emotion classification models. |
| 33  | C✅              | Leaderboard                                                   | THE SYSTEM COULD DISPLAY a leaderboard that compares user performance anonymously to encourage optional competitive motivation. |
| 34   | C              | AI tone adjustment                  | THE SYSTEM SHOULD ALLOW configuration of the AI’s tone or style (e.g., formal HR, casual recruiter) to simulate different interview environments. |
| 35   | W              | Conversation logging                | THE SYSTEM SHALL STORE the full transcript of each interview session for future review and feedback analysis. |
| 36  | W              | Loading indicator                                             | THE SYSTEM SHALL DISPLAY a loading indicator while the AI interview simulation is initializing to inform the user of the process status. |
| 30  | W              | Multilingual support      | THE SYSTEM COULD PROVIDE multilingual support to allow users to interact with the interface and complete interviews in different languages. |
| 31  | W              | Anonymous data collection | THE SYSTEM COULD COLLECT user interaction data anonymously for future system improvements and performance analytics. |