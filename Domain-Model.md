# Domain Model

The Domain Model consists of 6 classes (shown further below).  A brief description of each is as follows:

## Classes
* User - An end-user of the app
* WorkoutType - Describes the overall "umbrella" type that an exercise falls under.  At launch, the two types are: Movement and Weightlifting.
* WorkoutSubtype - A more-specific type of workout falling under one of the main types mentioned above.
* Workout - An individual workout session. This session stores info for User, Date, and the subtype of workout.
* MovementWorkoutDetails - Associated with a Workout session, this record stores info specific to Movement workouts like time and distance.
* WeightliftingWorkoutDetails - Associated with a Weightlifting session, this record stores info specific to Weightlifting workouts like weight, sets, and repetitions.

## Diagram
<kbd><img alt="Class Model" src="https://github.com/user-attachments/assets/d57c7122-1d1c-47fa-9e92-75b08a92a1c0" /></kbd>

