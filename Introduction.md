## Team Members
* Amirah Ali 816020184
* Brittney Cupen 816022438
* Daniel Herbert 816021155
* Tamia-Ashley Tuitt 816021561

## Project Scope

The objective of this project is to design a solution to mediate the problems that arise when a user attempts to upload a file to myElearning using the convention(1) format. The proposed solution entails reformatting file names from the convention(1) format to the convention(2) format which is accepted by the myElearning platform. A constraint to take into account is the adoption of a single format that must be followed in order for the solution to meet the requirements of the myElearning platform.
The solution requires an input file which would contain a list of filenames all following the same order. It is assumed that all file names are being read from a collection of marked up assignment files which follow the naming convention(1). It is also assumed that files within  the collection of marked up assignment files are all of type “.pdf ”.  Next it would read each file name, breaking it up into its main components. From here, it would discard any unnecessary segments from the file name. The next responsibility would be to build the new file name in the specified format  using the data provided in the CSV file. Finally, the renamed files are written to a folder stored within the same directory as the input files.  
Thus, the solution outlines the following processes:
Reads convention(1) named files from the filesToRename folder and stores them into a collection.
Reads csv files contained in filesToRename folder and writes the identifiers and student ID into a list.
Rename each file according to new convention (convention(2))
for each file in collection, search the identifier list for student ID and retrieve the identifier needed to rename the file.
trim file name, add new details[obtained from  the identifier list].
Store these renamed files to a subfolder, “renamedFiles” of the folder “filesToRename”.


## Purpose

On the myelearning platform, the lectures found that the naming convention used by the platform was inefficient and difficult to decipher. When a file is downloaded, it is automatically renamed by myelearning using the naming convention(convention1) as depicted below:

**randomMyElearningCode1- randomMyElearningCode2_Name1_Name2_studentOriginalFilename_randomMyElearningCode3 _randomMyElearningCode4.pdf**

When the feedback files have been reviewed and are uploaded to myElearning, the upload is rejected by the platform since it does not adhere to the required naming convention (convention 2) given below:

**Name1 Name2_CCCCCC_assignsubmission_file_NNNNNN.pdf**

where CCCCCC is an identifier given to each student and NNNNNN is the original file name.

As a result, our team was assigned the task of proposing a solution to this problem where the files following the naming convention1 are to be placed in a folder “filesToBeRename”, along with a CSV file that contains relevant information on the students which will be used for the renaming process. From here, the solution must be able to read the files from this folder, verify that they are submitted in the correct file type, ie PDF format, and rename them using the correct naming convention (convention 2). During the development of the solution, the team is required to select and implement a solution that makes use of at least two design patterns while adhering to the SOLID design principles discussed in class. Finally, at the end of the development phase, the team is required to evaluate the solution using various test suites of classes in order to verify the functionality of the proposed solution. 
