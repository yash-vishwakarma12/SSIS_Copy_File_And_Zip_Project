# SSIS_Copy_File_And_Zip_Project
This project demonstrates an SSIS file-handling ETL pipeline that processes multiple input files from a source directory and packages them into a ZIP archive using SSIS.  The solution is designed to automate file movement and compression, making it suitable for batch file delivery, archival, or downstream data transfer workflows.


## 🎯 Project Objective

Design and implement an SSIS package that:

Reads multiple files from a source folder

Handles different file types (CSV, TXT)

Copies files using SSIS file system operations

Compresses processed files into a ZIP archive

Organizes files into structured output folders

Supports repeatable and automated execution



## 🛠 Tools & Technologies

SSIS (SQL Server Integration Services)

Visual Studio (SSDT)

Flat Files (CSV, TXT)

Windows File System




## 📂 Source Files

The following files are used as input and processed by the SSIS package:

CSV Files

Data_1.csv

Data_2.csv

Data_3.csv


<img width="773" height="121" alt="image" src="https://github.com/user-attachments/assets/bda91d46-cac4-4db3-b858-71afef3f83ed" />


Source Folder
Main Folder/


All files located in this directory are considered input for the SSIS package.


## 🧩 Package Architecture

The SSIS project contains the following components:

🔹 SSIS Project

Project Name: CopyFileAndZip

Package File: Package.dtsx



<img width="764" height="163" alt="image" src="https://github.com/user-attachments/assets/6a8400cb-7206-4149-979f-cfe0b130304e" />


🔹 Package Components

Control Flow driven file processing

File system operations

ZIP file generation logic


<img width="356" height="430" alt="image" src="https://github.com/user-attachments/assets/1f5b7f53-a851-4a38-a73f-471efa8c0983" />


## 🔁 Control Flow Design


<img width="961" height="517" alt="image" src="https://github.com/user-attachments/assets/2f1c464e-609a-4455-a6a0-053b611033db" />



## Control Flow Logic


1️⃣ File System Task – Copy Files

Copies files from Main Folder

Moves them to a working or staging directory


2️⃣ File Processing / Organization Task

Ensures files are grouped correctly before compression


3️⃣ ZIP Creation Task

Compresses copied files into a single ZIP archive

Output stored in designated destination folder


## 🔄 Data Flow Design

This project is file-based, not row-based.
No traditional SSIS Data Flow transformations are used.



📤 Output Structure
ZIP Output

Contains all processed CSV and TXT files

Generated automatically during package execution


<img width="1071" height="251" alt="image" src="https://github.com/user-attachments/assets/0f97047b-c243-4ea5-9016-7416322ebaec" />


## Output Folders
unzip folder/


Used for extracted or processed file handling if required.

▶ Execution Flow

SSIS package starts execution

Files are read from the source directory

Files are copied and organized

ZIP archive is created

Package completes successfully


<img width="1912" height="1013" alt="image" src="https://github.com/user-attachments/assets/bca903d3-9a6f-498b-bd84-f525871073f5" />


## ✅ Validation & Results

ZIP file contains all expected input files

File names and formats preserved

No manual intervention required

<img width="1058" height="291" alt="image" src="https://github.com/user-attachments/assets/fb6794e4-0e20-4142-bde7-e55717cc86ae" />
