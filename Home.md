# Welcome to FaceFitPro!

The Free Application to aid in compliance with RPE Qualitative Testing!

<img width="863" alt="Screenshot 2024-10-20 at 20 46 50" src="https://github.com/user-attachments/assets/6049c8be-143b-4913-89fc-9aa9b056bbb9">

Welcome to the FaceFitPro GitHub Wiki! This page provides comprehensive documentation to help you understand, install, and use the FaceFitPro application effectively.

## Introduction

FaceFitPro is an application designed to assist professionals in conducting face fit tests for respiratory protective equipment (RPE). It guides users through the test process, records results, and generates comprehensive reports.

## Features

* User-Friendly Interface: Intuitive GUI built with Tkinter for ease of use.
* Guided Test Process: Step-by-step guidance through the sensitivity and fit tests.
* Automated Timing: Built-in timers for exercises with progress indicators.
* Customizable Reports: Generate PDF reports using customizable Word templates.
* Cross-Platform Compatibility: Runs on Windows, macOS, and Linux.
* Configurable Settings: Adjust settings such as template files and report directories.

## Current Limitations

* Only MacOS has been tested and uploaded.
* Currently, you need Microsoft Word installed for generating the PDFs. This will be changed in later versions. 

# Installing the Application

## Windows
Coming Soon

## MacOS
Version 1.0 - [Click to Download](https://github.com/SharpyUK08/FaceFitPro/blob/de3f5055ed721ecff88c2abd7b953d9155c7303d/MacOS/FaceFitPro_v1.0.app.zip)

To install, extract the zip file, and drag the app file into your applications folder using Finder. 

## Linux
Coming Soon

# Using the Application

## Starting a Test

<img width="863" alt="Screenshot 2024-10-20 at 09 40 37" src="https://github.com/user-attachments/assets/7d432f7e-e853-4066-a560-40978866fd19">

* Click on Start Test from the main menu.
* Fill in the Test Subject Information:
 > * Name
>  * Employee ID
>  * Department
>  * Tester Name
>  * Mask Make, Model, and Size
>  * PPE Details
 * Proceed to the Sensitivity Test.

## Conducting the Sensitivity Test
* Follow the on-screen instructions to determine the Sensitivity Band.
* Enter the band number (1, 2, or 3) when prompted.
* The application will inform you of the initial sprays and sprays required every 30 seconds.

<img width="372" alt="Screenshot 2024-10-20 at 09 41 58" src="https://github.com/user-attachments/assets/f52fed06-d031-4c19-94db-f1c68a2f6fe3">


## Performing the Fit Test

* Start the test and follow the exercises:
> * Normal Breathing
> * Deep Breathing
> * Head Side to Side
> * Head Up and Down
> * Talking (Rainbow Passage)
> * Bending Over
> * Final Normal Breathing
* Each exercise lasts 60 seconds.
* The progress bar and timers will guide you through the process.
* Spray Reminders will alert you when to apply the solution.

<img width="863" alt="Screenshot 2024-10-20 at 09 42 32" src="https://github.com/user-attachments/assets/b6a460c8-33a8-4c22-a635-924db091dc05">

## Generating Reports

* After completing the test, review the Results.
* Click on Generate Report to create a PDF report.
* The report will be saved in the specified Report Directory.

<img width="863" alt="Screenshot 2024-10-20 at 09 49 17" src="https://github.com/user-attachments/assets/2bfa8c0f-8e2e-4f8e-8846-c1285b8c0712">


# Configuration

## Settings

Access the Settings tab to adjust:

* Template File: Choose a custom Word template for reports.
* Report Directory: Set the folder where reports will be saved.
* Licenses: View software licenses and acknowledgments.

## Custom Templates

You can create custom templates to personalize the reports.

<img width="598" alt="Screenshot 2024-10-21 at 10 11 32" src="https://github.com/user-attachments/assets/62822942-3b2f-44d2-a7a3-dfb235daf934">

Steps to Create a Custom Template:

1. Open Microsoft Word or LibreOffice Writer.
2. Design your report layout.
3. Use Mergefields for data fields in the format «FieldName».
4. Available field names include:

`Name`
`Employee_ID`
`Department`
`Tester_Name`
`Mask_Make`
`Mask_Model`
`Mask_Size`
`PPE_Details`
`Date_of_Test`
`Next_Test_Due`
`Clean_Shaven`
`Medically_Fit`
`Not_Smoked_Eaten`
`Visual_Check`
`Donning`
`Pre_Use_Fit_Check`
`Band_1_Tick`
`Band_2_Tick`
`Band_3_Tick`
`Normal_Breathing`
`Deep_Breathing`
`Head_Side_To_Side`
`Head_Up_and_Down`
`Talking`
`Bending_Over`
`Final_Normal_Breathing`
`Reveal_Test_Result`
`Overall_Pass`
`Test_Subject_Signature`
`Tester_Signature`

5. Save the template as a .docx file.
6. In the application, navigate to Settings and select your custom template.

# Support

For issues or feature requests, please open an [issue](https://github.com/SharpyUK08/FaceFitPro/issues) on GitHub.

## Acknowledgments

* Pillow: For image handling.
* python-docx: For Word document manipulation.
* docx2pdf: For converting Word documents to PDF.
* Tkinter: For the GUI framework.

**Thank you for using FaceFitPro to assist with your face fit testing needs!**



