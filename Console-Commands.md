This page provides a hierarchical view of commands and screens that exist in the application.  Since this is a console application, the screens and menu options will be fairly stripped-down, focusing on asking and displaying the minimal amount of information.

## Command Hierarchy
Main Menu - Select User Mode or Admin Mode
  * User Mode - Select User (choose from list of users)
    * User Options - Select Log Workout or View Stats
      * Log Workout - Select Workout Type (Movement, Weightlifting)
        * Movement Workout - Select Movement Workout Type (Running, Walking, Biking, etc)
          * Supply Required Information - Distance quantity and units, Time quantity and units
            * Save and return to User Options
        * Weightlifting Workout - Select Weightlifting Workout Type (Back Squats, Deadlift, etc)
          * Supply Required Information - Weight quantity and units, Number of sets, Number of reps
            * Save and return to User Options
      * View Stats -  Choose Stats Timeframe (Last 7 Days, Last 30 Days, Last 365 Days, Custom)
        * (Optional) - For Custom timeframe, specify custom dates
          * Display workouts and offer to return to User Options
  * Admin Mode - Select: Manage Users, Manage Workout Options
    * Manage Users - Select: Add User, Remove User
      * Add User - Prompt for User Name
        * Save and return to Admin Mode
      * Remove User - Select from existing Users
        * Prompt: Are you sure?
          * Remove User and associated workouts, return to Admin Mode
    * Manage Workout Types - Choose Workout Type: Movement, Weightlifting
      * Manage Movement Workout Types - Select: Add Movement Workout, Rename Movement Workout, Remove Movement Workout
        * Add Movement Workout - Prompt for Workout Name
          * Save and return to Admin Mode
        * Rename Movement Workout - Select from existing, custom movement workouts
          * Prompt for new workout name
            * Save and return to Admin Mode
        * Remove Movement Workout - Select from existing, custom movement workouts
          * Prompt: Are you sure?
            * Remove custom movement workout type and associated workouts, return to Admin mode
    * Manage Weightlifting Workout Types - Select: Add Weightlifting Workout, Rename Weightlifting Workout, Remove Weightlifting Workout
      * Add Weightlifting Workout - Prompt for Workout Name
        * Save and return to Admin Mode
      * Rename Weightlifting Workout - Select from existing, custom weightlifting workouts
        * Prompt for new workout name
          * Save and return to Admin Mode
      * Remove Weightlifting Workout - Select from existing, custom weightlifting workouts
        * Prompt: Are you sure?
          * Remove custom weightlifting workout type and associated workouts, return to Admin mode