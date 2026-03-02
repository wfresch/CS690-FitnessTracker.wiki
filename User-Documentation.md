This document is to show how to run and use a running application.

## Run the application
* You can follow the steps in the [deployment documentation](Deployment-Documentation) to run the application locally.

## Usage

### Quick Links
Main Menu - Select User Mode or Admin Mode
  * [Admin Options](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#admin-options)
    * [Manage Users](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#manage-users)
    * [Manage Workout Types](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#manage-workout-types)
  * [User Options](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#user-options)
    * [Log Workout](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#log-workout)
      * [Log Movement Workout](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#log-movement-workout)
      * [Log Weightlifting Workout](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#log-weightlifting-workout)
    * [View Stats](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#view-stats)

***

Main Menu - You will initially see a Main menu prompting you for Admin or User Mode:

<kbd><img width="190" height="94" alt="001_MainMenu" src="https://github.com/user-attachments/assets/9d77ce53-7469-43cc-9b91-4a78b5853659" /></kbd>

### Admin Options

* In Admin Mode, you can Manage Users or Manage Workout Types:

<kbd><img width="260" height="102" alt="002_AdminMenu" src="https://github.com/user-attachments/assets/8ab34273-24b3-44ff-97b9-ae691205f618" /></kbd>

#### Manage Users

* For "Manage Users", there are options to Add or Remove a User:

<kbd><img width="249" height="103" alt="003_ManageUsers" src="https://github.com/user-attachments/assets/161ee639-8035-4180-a718-cdccd77f4097" /></kbd>

* When adding a User, you will either see a green confirmation message...

<kbd><img width="237" height="36" alt="004_AddUser_Good" src="https://github.com/user-attachments/assets/d173612c-d395-44dd-a0ea-b6e8a91219e2" /></kbd>

... or a a red message letting you know a particular username already exists:

<kbd><img width="261" height="39" alt="005_AddUser_Bad" src="https://github.com/user-attachments/assets/ada9a0ab-2f4c-4573-811b-434572f66017" /></kbd>

* When removing a User, there must first exist at least one user.  If no users exist, then there is nothing to remove, and a message is shown:

<kbd><img width="308" height="16" alt="error_no_users" src="https://github.com/user-attachments/assets/77990453-eaf7-4637-b162-b1d420182643" /></kbd>

However, as long as at least one User exists, the list of available users is shown:

<kbd><img width="233" height="104" alt="006_SelectUsers" src="https://github.com/user-attachments/assets/8b7b0834-db6d-4fe2-914b-3738ff6d5127" /></kbd>

* When removing a User, a prompt will double-check if you're sure:

<kbd><img width="277" height="71" alt="007_DeletePrompt" src="https://github.com/user-attachments/assets/ee5364a9-8abb-4fb9-9aa2-7e326af46536" /></kbd>

... and a confirmation will let you know once a user has been removed:

<kbd><img width="189" height="20" alt="007_DeleteConfirmation" src="https://github.com/user-attachments/assets/89a1928f-04df-4e0e-82a4-cc03d1a77a70" /></kbd>

#### Manage Workout Types

* For "Manage Workout Types", there are options to Add, Rename, or Remove a Workout Type.

<kbd><img width="245" height="103" alt="008_ManageWorkoutSubtypes" src="https://github.com/user-attachments/assets/83fa75d7-4dc8-4252-ae49-322efaa2c372" /></kbd>

> Note - there are two main TYPES of workouts: Movement and Weightlifting.  Each of those two types contain several SUBTYPES of workouts.<br />Movement-type workouts include Running, Walking, and Cycling by default, but other custom subtypes can be created by this application.<br /> Weightlifting-type workouts include Back Squats, Bench Press, and Dead Lift by default, but again, other custom subtypes can be created.

* When adding a custom Workout Subtype, you must first specify the overall Type:

<kbd><img width="355" height="83" alt="009_AddWorkout" src="https://github.com/user-attachments/assets/5f81f2ce-5607-4c7f-832f-cb4a4a22677b" /></kbd>

* Afterwards, upon entering a Workout name, you will either see a green confirmation message...

<kbd><img width="385" height="36" alt="Screenshot 2026-03-01 203533" src="https://github.com/user-attachments/assets/d02174fa-628f-4f3a-8ba0-6947546a20e0" /></kbd>

... or a a red message letting you know a particular workout name already exists:

<kbd><img width="384" height="38" alt="Screenshot 2026-03-01 203551" src="https://github.com/user-attachments/assets/d1a81aba-2da8-452a-92df-f59291253ada" /></kbd>

* When renaming or removing a workout subtype, there must first exist at least one custom workout subtype.  If none exist, then there is nothing to rename or remove, and a message is shown:

<kbd><img width="394" height="25" alt="error_no_custom_workout_subtypes" src="https://github.com/user-attachments/assets/4583d0f4-3557-4a6c-9200-40a1265c9ca1" /></kbd>

* However, as long as at least one custom workout subtype exists, you will first see a list of custom workout subtypes:

<kbd><img width="318" height="94" alt="Screenshot 2026-03-01 212110" src="https://github.com/user-attachments/assets/a4a28ad5-ad27-41c1-bd9a-1f0e97880894" /></kbd>

* For renaming, after selecting from the list of workout subtypes, you will be asked for the new name of the specified workout subtype:

<kbd><img width="320" height="25" alt="Screenshot 2026-03-01 212214" src="https://github.com/user-attachments/assets/a32642c5-7f81-49ec-8e3e-e7ac05e93009" /></kbd>

* You will then be asked to confirm the change...

<kbd><img width="447" height="78" alt="Screenshot 2026-03-01 212238" src="https://github.com/user-attachments/assets/c5eb5bd8-6524-4641-8fa2-580e85077456" /></kbd>

* ... and then shown a confirmation message:

<kbd><img width="336" height="38" alt="Screenshot 2026-03-01 213703" src="https://github.com/user-attachments/assets/0c7802a2-eb13-45f1-8b70-4c8ade135428" /></kbd>

* Removing a workout subtype is similar in that, upon selecting from the list of existing workout subtypes, you will first be asked to confirm the change:

<kbd><img width="310" height="77" alt="Screenshot 2026-03-01 214706" src="https://github.com/user-attachments/assets/c746201b-9bec-4a1d-acc3-11009b85970b" /></kbd>

* ... and then shown a confirmation message:

<kbd><img width="292" height="85" alt="Screenshot 2026-03-01 215241" src="https://github.com/user-attachments/assets/45362bfc-0ad6-4b25-affc-acdfa63f050e" /></kbd>

### User Options

Before entering the options for User Mode, at least one user must exist.  If no users have been created, an error message will be shown.  At that point, you can go create a User account via [Manage Users](https://github.com/wfresch/CS690-FitnessTracker/wiki/User-Documentation#manage-users).

<kbd><img width="308" height="16" alt="error_no_users" src="https://github.com/user-attachments/assets/77990453-eaf7-4637-b162-b1d420182643" /></kbd>

However, as long as at least one User exists, the list of available users is shown:

<kbd><img width="233" height="104" alt="006_SelectUsers" src="https://github.com/user-attachments/assets/8b7b0834-db6d-4fe2-914b-3738ff6d5127" /></kbd>

Once a user has been selected, the options are "Log Workout" or "View Stats":

<kbd><img width="221" height="95" alt="Screenshot 2026-03-01 215847" src="https://github.com/user-attachments/assets/c1251ace-541d-48b5-b619-9d355d8921bb" /></kbd>

#### Log Workout

* When logging a workout, you must first select the overall workout type of "Movement" or "Weightlifting":

<kbd><img width="338" height="75" alt="Screenshot 2026-03-01 215904" src="https://github.com/user-attachments/assets/3b16b832-c9fb-415f-93c6-495c570b2cdb" /></kbd>

#### Log Movement Workout

* The user will first be presented with a list of Movement workouts.  This list includes the standard "Running", "Walking", and "Biking", as well as any custom Movement workouts defined.  For example, the following screenshot also includes the custom Movement workout "Longboarding":

<kbd><img width="228" height="103" alt="Screenshot 2026-03-01 215925" src="https://github.com/user-attachments/assets/3cca5721-3f71-4f90-a220-2698f83d360f" /></kbd>

* Once a specific Movement type has been specified, there are 4 bits of information collected:

_Units of distance:_

<kbd><img width="514" height="71" alt="Screenshot 2026-03-01 215951" src="https://github.com/user-attachments/assets/6cdbdb20-0095-4a88-83f1-533ee40564fe" /></kbd>

_Quantity for distance.  In this example, the user has specified "Miles" on the previous screen._

<kbd><img width="315" height="20" alt="Screenshot 2026-03-01 220015" src="https://github.com/user-attachments/assets/2a05c20d-202d-4960-8867-8f2390a0bf38" /></kbd>

_Units of time:_

<kbd><img width="451" height="82" alt="Screenshot 2026-03-01 220032" src="https://github.com/user-attachments/assets/c39541bc-144f-466e-aeed-e6abe5eb8e75" /></kbd>

_Quantity of time.  In this example, the user specified "Hours" on the previous screen._

<kbd><img width="295" height="21" alt="Screenshot 2026-03-01 220048" src="https://github.com/user-attachments/assets/a1940a0f-186d-4b22-bee5-3740db778db4" /></kbd>

* Once the required information message has been entered, a confirmation message is shown, and the user is returned to the User Options page.  In the below screenshot, the user recorded a Running workout:

<kbd><img width="261" height="108" alt="Screenshot 2026-03-02 174300" src="https://github.com/user-attachments/assets/db61579a-ba0e-4c3d-ad93-d265e9c256cf" /></kbd>

#### Log Weightlifting Workout

* The user will first be presented with a list of Weightlifting workouts.  This list includes the standard "Back Squat", "Deadlift", "Bench Press", and "Front Squat", as well as any custom Weightlifting workouts defined.  For example, the following screenshot also includes the custom Weightlifting workout "Dumbbell Curls":

<kbd><img width="262" height="120" alt="Screenshot 2026-03-01 220118" src="https://github.com/user-attachments/assets/c0cea34b-5fd3-478b-a29f-af9e7e7476df" /></kbd>

* Once a specific Weightlifting type has been specified, there are 4 bits of information collected:

_Units of weight:_

<kbd><img width="321" height="21" alt="Screenshot 2026-03-01 220148" src="https://github.com/user-attachments/assets/4691c1ea-473c-4be8-b17e-42027d1a8d8d" /></kbd>

_Quantity of weight, Number of sets, Number of reps.  In this example, the user has specified "Pounds" on the previous screen._

<kbd><img width="307" height="58" alt="Screenshot 2026-03-01 220215" src="https://github.com/user-attachments/assets/0230daeb-ba19-4eb7-9f87-88f2e1f937c3" /></kbd>

* Once the required information message has been entered, a confirmation message is shown, and the user is returned to the User Options page.  In the below screenshot, the user recorded a Front Squat workout:

<kbd><img width="294" height="106" alt="Screenshot 2026-03-02 174344" src="https://github.com/user-attachments/assets/7926765f-f1c4-4a88-b074-12cb9b9c896d" /></kbd>

#### View Stats

* When viewing stats, the user must first specify a timespan:

<kbd><img width="161" height="74" alt="Screenshot 2026-03-01 220241" src="https://github.com/user-attachments/assets/e5e3684c-db81-48d1-9b6a-8e2b5b0190e0" /></kbd>

* Once a timespan has been chosen, a list of workouts are displayed for the given User and time period:

<kbd><img width="533" height="98" alt="Screenshot 2026-03-01 220326" src="https://github.com/user-attachments/assets/63d513e0-f5e5-4f26-829e-886f36b8fb6d" /></kbd>
