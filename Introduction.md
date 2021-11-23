## Team Members
* Amirah Ali
* Brittney Cupen
* Daniel Herbert
* Tamia-Ashley Tuitt

## Project Scope
On the myelearning platform, the lectures found that the naming convention used by the platform was inefficient and difficult to decipher. When a file is downloaded, it is automatically renamed by myelearning using the naming convention(convention1) as depicted below:

**randomMyElearningCode1- randomMyElearningCode2_Name1_Name2_studentOriginalFilename_randomMyElearningCode3 _randomMyElearningCode4.pdf**

When the feedback files have been reviewed and are uploaded to myElearning, the upload is rejected by the platform since it does not adhere to the required naming convention (convention 2) given below:

**Name1 Name2_CCCCCC_assignsubmission_file_NNNNNN.pdf**

where CCCCCC is an identifier given to each student and NNNNNN is the original file name.

As a result, our team was assigned the task of proposing a solution to this problem where the files following the naming convention1 are to be placed in a folder “filesToBeRename”, along with a CSV file that contains relevant information on the students which will be used for the renaming process. From here, the solution must be able to read the files from this folder, verify that they are submitted in the correct file type, ie PDF format, and rename them using the correct naming convention (convention 2). During the development of the solution, the team is required to select and implement a solution that makes use of at least two design patterns while adhering to the SOLID design principles discussed in class. Finally, at the end of the development phase, the team is required to evaluate the solution using various test suites of classes in order to verify the functionality of the proposed solution. 
