# OIBSIP
# OASIS INFOBYTE — Android App Development Tasks

This bundle contains five independent Android Studio projects written in Java and XML.

## Projects
1. `Android-Task1-UnitConverter` — Length, weight, volume and temperature conversion, input validation and absolute-zero guard.
2. `Android-Task2-TodoLogin` — Registration/login, SHA-256 password hashes, SQLite user-specific tasks, complete/delete, logout and empty state.
3. `Android-Task3-Calculator` — Arithmetic calculator with clear, backspace, operator precedence and divide-by-zero protection.
4. `Android-Task4-Quiz` — 10-question MCQ quiz, answer feedback, score and restart.
5. `Android-Task5-Stopwatch` — Start, pause, reset, lap recording and elapsed-time lifecycle handling.

## Requirements
- Android Studio (recent stable release)
- Android SDK Platform 35
- JDK 17 (normally bundled with Android Studio)
- Android device/emulator running Android 6.0 (API 23) or newer

## Run any project
1. Extract this ZIP.
2. In Android Studio choose **File → Open**.
3. Select one project folder, for example `Android-Task1-UnitConverter`.
4. Wait for Gradle sync.
5. Select an emulator or connect an Android phone with USB debugging enabled.
6. Press **Run ▶**.
7. Repeat for each of the other four folders.

Each folder is a separate Gradle project and can be opened independently.

## Suggested GitHub structure
Create the repository named exactly `OIBSIP`, then upload these folders:
- `Android-Task1-UnitConverter/`
- `Android-Task2-TodoLogin/`
- `Android-Task3-Calculator/`
- `Android-Task4-Quiz/`
- `Android-Task5-Stopwatch/`

Add screenshots and your demo video link to each project README after testing on your device.

## Expected outputs / manual test checklist
### Task 1 — Unit Converter
- Choose Length, enter `100`, select Centimetre → Metre, tap Convert: result should be `1`.
- Choose Temperature, enter `0`, Celsius → Fahrenheit: result should be `32`.
- Empty/non-numeric input should show a Toast. Temperatures below absolute zero should be rejected.

### Task 2 — To-Do with Login
- Register a name/email and password of at least 8 characters containing a number.
- Log in using the same credentials.
- Add a task, mark it complete, then delete it.
- Log out and log back in: tasks remain stored for that user.
- Register another user: that user's task list is separate.

### Task 3 — Calculator
- `5 + 3 × 2 =` should return `11`.
- `8 ÷ 0 =` should display `Error`.
- C clears the display and backspace removes the last character.

### Task 4 — Quiz
- Start the quiz and answer all 10 questions.
- Correct answers show green feedback; incorrect answers show red feedback and reveal the correct answer.
- Final screen displays score, correct and incorrect counts; Restart Quiz begins again.

### Task 5 — Stopwatch
- Start increments the display; Pause freezes it; Start resumes.
- Reset returns to `00:00:00` and clears laps.
- Lap records the current elapsed time.

## Notes
- These are educational starter implementations. Test each app on an emulator/device before submission.
- The To-Do sample hashes passwords with SHA-256 as requested by the task sheet. For production systems, use a salted password KDF such as PBKDF2/Argon2 and secure server-side authentication.
- Add your own screenshots, a 2-second title card with your full name/track/task title, and end-to-end demo recording as required by the OASIS INFOBYTE task workflow.
