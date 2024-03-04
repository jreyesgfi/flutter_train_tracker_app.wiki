Welcome to the flutter_train_tracker_app wiki!

This is a fancy gym training tracker, coded in fluter where the user access to the main_screen, login with aws (which is developed with amplify) and can save new entries as well as capture the previous ones.
There is a ExerciseCard component which define the logic of how to display each field in the cards of both saved entries and the new ones.
Also there is a MuscleDateSelector component to select both a muscle and a date.
All the data, exercises fetched, muscle and date selected, is shared along the app through providers.

Finally we have as the value input interface a set of custom roulettes for numeric values and a custom dropdown for strings.

Extra Features added:
- Just new data: When a muscle and date is selected only the logs for the current and previous session are retrieved.
- Automatic Values: When an exercise is selected the values are set automatically to the last log saved for this selection, if exists.
- Don't Repeat Yourself: Once you have selected a muscle and a date the app will prevents you for selecting twice the same exercise for the current session with a cool crossing out style.