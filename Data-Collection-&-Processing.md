# Data Collection & Processing

## Data Collection

## Data Processing

### Saving Locally
When you submit data in the telemetry application, it will be stored in a serializable Kotlin data object which will be converted into the JSON format and saved to the following directory as a JSON file:

`/storage/emulated/0/Android/data/com.example.frc_scouting/files`

The name of the file written will follow the pattern of `teamNumber-matchNumber.scout`, where `teamNumber` and `matchNumber` are the team and match number in the form submission. Using this naming schema, we can guarantee that there will be no duplicate data entries logged in the file system, and that corrected entries will automatically overwrite an existing *.scout file.

### SQL Builder
The [SQL Builder](https://github.com/IBXCODECAT/Saber-Metrics/blob/indev/sql-backend/Automation/sqlBuilder.py) is responsible for parsing all `*.scout` files it can find within the current working directory and building a list of queries to run against the database.
