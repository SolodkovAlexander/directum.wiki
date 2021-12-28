# Welcome to the directum wiki!

There's "Directum"'s test task implementation (about test task: file "_Task description.txt_").

## Requirements for build
1. **NuGet** package manager
2. **.NET Framework** (version 4.8 or higher)
3. **MSBuild** for build

## Instruction for build
1. Change directory to dir with _TestTask1.sln_
2. Run `nuget restore TestTask1.sln`
3. Run `msbuild`

## Requirements for work
1. PostgreSQL Server (version 12 or higher)
2. (Optional) Created database with database file _database_dump.sql_ by command `psql -U <USER_NAME> -h <HOST_NAME> -p <PORT> -f "database_dump.sql"`
3. JSON config file for connect to database (show example by command `TestTask1.exe --help`)

## Instruction for work
1. Create JSON config file for connect to database
2. Run `TestTask1.exe --dbccfp "<JSON_CONFIG_FILE_PATH>"`
3. Enter any command number from help

[[https://github.com/SolodkovAlexander/directum/blob/TEST_TASK-1/wiki/images/screenshot1.png|alt=Help]]

4.Show result

[[https://github.com/SolodkovAlexander/directum/blob/TEST_TASK-1/wiki/images/screenshot2.png|alt=Help]]