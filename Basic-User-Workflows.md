## 1. Training Session Workflow

The training workflow should allow the athletes to start a session quickly, record exercises while training and complete the session afterward.

```text
Open application
       ↓
     Home
       ↓
  Start Training
       ↓
 Select Training Type
       ↓
 ┌─────────────────┐
 │  Table Tennis   │
 │  Gym            │
 │  Other          │
 └─────────────────┘
       ↓
 Training Session Started
       ↓
 Add / Select Exercise
       ↓
 Record Exercise
       ↓
 Add another exercise?
      ↙       ↘
    Yes        No
     ↓          ↓
Add Exercise   Finish Training
     ↓              ↓
Record Exercise    ↓
     ↓         Set Intensity
     ↓              ↓
     └──────→   Add Notes
                    ↓
                  Save
                    ↓
             Training Summary
```

### During training

The athlete should be able to:

- See how long the session has been running
- Add an exercise
- Select an existing exercise
- Record how long the exercise was performed
- Finish an exercise
- Start another exercise
- Pause or otherwise temporarily stop recording if necessary
- Finish the entire training session

The process should require as few interactions as possible because the athlete may be actively training.

### After training

Before saving the session, the athlete should be able to:

- Set overall training intensity
- Add notes
- Review the exercises recorded during the session
- Correct information if necessary
- Save the session

After saving, the application should display a summary of the completed session.

---

## 2. Match Workflow

The match workflow should allow an athlete to record a match without needing to enter a large amount of information while playing.

### Flow

```text
Open application
       ↓
     Matches
       ↓
   New Match
       ↓
 Select / Enter Opponent
       ↓
 Select Match Type / Context
       ↓
    Start Match
       ↓
      Play Set
       ↓
 Enter Set Score
       ↓
 More sets?
      ↙      ↘
    Yes       No
     ↓         ↓
 Play next   Finish Match
   set           ↓
     ↓       Review Result
     └──→        ↓
             Add Analysis
                  ↓
             Add Notes
                  ↓
                Save
                  ↓
            Match Summary
```

### Match information

The athlete should be able to record:

- Opponent
- Date
- Match type/context
- Individual set scores
- Overall result
- Notes
- Match analysis

### During the match

The primary focus should be recording the result of each set.

For example:

```text
Set 1     11 - 8
Set 2     11 - 7
Set 3      9 - 11
Set 4     11 - 6
```

The application should calculate the overall result from the set scores.

For example:

```text
Sets won: 3
Sets lost: 1

Result: WIN
```

### After the match

The athlete should be able to write a more detailed analysis.

Possible sections:

- What went well?
- What went poorly?
- What should I improve?
- General notes

The analysis should remain flexible rather than forcing the athlete to answer a large number of questions.

---

# 3. Training & Match History Workflow

The history section should provide access to previously recorded activities.

### Flow

```text
Open application
       ↓
    History
       ↓
 Select activity type
       ↓
 ┌──────────────────────┐
 │ All                  │
 │ Table Tennis         │
 │ Gym                  │
 │ Matches              │
 └──────────────────────┘
       ↓
 Select time period / browse
       ↓
 View list of activities
       ↓
 Select activity
       ↓
 View details
       ↓
 ┌─────────────────────────────┐
 │ Training details            │
 │ Match details               │
 │ Exercise details            │
 │ Notes / analysis            │
 └─────────────────────────────┘
```

### Example history

```text
October 2026

01 Oct
Table Tennis
2h 00m
Intensity: 8/10

30 Sep
Gym
1h 10m
Intensity: 7/10

29 Sep
Match vs Player A
Win 3–1

28 Sep
Table Tennis
1h 30m
Intensity: 6/10
```

The athlete should be able to select an activity and view all information that was recorded.

Eventually, the history could support:

- Search
- Filtering
- Date ranges
- Sorting
- Editing
- Deleting

---

# 4. Statistics Workflow

The statistics section should turn the recorded training and match data into useful information.

### Flow

```text
Open application
       ↓
   Statistics
       ↓
 Select time period
       ↓
 ┌──────────────────────┐
 │ This week            │
 │ This month           │
 │ Last 3 months        │
 │ Custom period        │
 └──────────────────────┘
       ↓
 Select statistics
       ↓
 ┌──────────────────────────────┐
 │ Training                     │
 │ Matches                      │
 │ Exercises                    │
 └──────────────────────────────┘
       ↓
 View statistics
       ↓
 Analyse trends
```

### Training statistics

Initially:

```text
Training sessions
Total training time
Table tennis time
Gym time
Average session duration
Average intensity
```

The application could also show graphs such as:

```text
Training time per week

Hours
 10 |          █
  8 |      █   █
  6 |  █   █   █
  4 |  █   █   █   █
  2 |  █   █   █   █
    +----------------
       W1  W2  W3  W4
```

### Match statistics

Initially:

```text
Matches played
Wins
Losses
Win percentage
Sets won
Sets lost
Set win percentage
```

The athlete could eventually view statistics against individual opponents.

---

## 5. Overall Application Flow

The four workflows connect together through the main application.

```text
                         ┌──────────────┐
                         │     HOME     │
                         └──────┬───────┘
                                │
              ┌─────────────────┼─────────────────┐
              ↓                 ↓                 ↓
       Start Training        Matches          Statistics
              │                 │                 │
              ↓                 ↓                 ↓
       Training Session      Match          Select Period
              │                 │                 │
              ↓                 ↓                 ↓
           Save              Save              Analyse
              │                 │                 │
              └─────────────────┼─────────────────┘
                                ↓
                           History
                                ↓
                         View Activities
```

The **Home screen** should provide quick access to the most common actions, especially starting a training session and recording a match.