# Part D – Gherkin Scenarios

## User Story SSPT-6 – Start a Pomodoro Session

**User Story:**

As a student, I want to start a 25-minute Pomodoro session linked to a selected course so that I can focus on studying and track my time for that course.

### Scenario 1: Successfully start a Pomodoro session (Happy Path)

```gherkin
Scenario: Successfully start a Pomodoro session
  Given the student is on the Pomodoro page
  And the student has selected an active course "Software Engineering"
  When the student clicks "Start Session"
  Then a 25:00 focus timer should begin
  And the session should be linked to "Software Engineering"
```

### Scenario 2: Prevent starting without selecting a course (Error Scenario)

```gherkin
Scenario: Prevent starting a session without selecting a course
  Given the student is on the Pomodoro page
  And no course is selected
  When the student clicks "Start Session"
  Then the timer should not start
  And the interface should ask the student to select a course
```

### Scenario 3: Complete a Pomodoro session (Edge Case)

```gherkin
Scenario: Complete a Pomodoro session without interruption
  Given the student has an active 25-minute session
  And the session is linked to "Software Engineering"
  When the focus timer reaches zero without interruption
  Then the session should be marked as completed
  And 25 focus minutes should be credited to "Software Engineering"
  And the 25 minutes should be eligible for daily goal aggregation
```