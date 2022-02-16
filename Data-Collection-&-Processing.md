# Data Collection & Processing

## Data Collection

## Data Processing

When you submit data in the telemetry application, it will be converted into JSON format and saved to the following directory as a JSON file:

`/storage/emulated/0/Android/data/com.example.frc_scouting/files`

The name of the file written will follow the pattern of `teamNumber-matchNumber.json`, where `teamNumber` and `matchNumber` are the team and match number in the form submission. Using this naming schema, we can guarantee that there will be no duplicate data entries logged in the file system, and that corrected entries will automatically overwrite an existing JSON file.

These files can be offloaded and stored into a SQL database using another program IBXCODECAT made!