# Major Requirements
The program should be able to accept .pdf, .csv and .zip files from the path/location provided and store the original file names in a folder (filesToBeRenamed) where it would be renamed. The .csv file is used to assign the right file to the right person. Renaming the files should generate a new folder (renamedFiles) where the renamed files will be stored and these files should follow the naming convention that is required. All missing submissions are recorded.

## User:
* User can view all missing submissions out of the provided files.
* User receive a new folder containing all renamed files.

## System:
* The system would get the original file names and store them in a folder (filestoberenamed).
* The system renames those files and stores them in a new folder (renamedfiles).
* The system renames these files to follow a naming convention given.
* The system checks whether a submission is missing and records which submission is missing.

# Use Cases
**Use Case**: Rename Files

**Actors** : User, fileFixer

**Type** : Primary

**Description**: The User either  places the zipped file(s) containing the csv file and the marked up assignment files into the filesToRename folder or places a folder containing the zipped file(s) into the filesToRename folder. The User then executes the main class (fileFixer.java). The fileFixer then runs through the filesToRename folder and creates a renamedFiles folder nested within the origin folder and the filesToRename folder. The fileFixer also creates a missingSubmissions text file nested within the origin folder and the filesToRename folder if there are any missing submissions.