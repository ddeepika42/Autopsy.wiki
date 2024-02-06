# Rhino Hunt with Autopsy 
An autopsy is a graphical interface to The Sleuth Kit and other digital forensics tools, as well as a digital forensics platform.

## Downloading the Evidence File.
case1 Download the file in windows

## Verifying the Hash Value
![image](https://github.com/ddeepika42/Autopsy/assets/59677495/19bb6275-fe5a-4793-8235-3f2555ee7898)

## Unzipping the Evidence File
-Right-click the case1.zip file and click "Extract All...". Click the Extract button.
![image](https://github.com/ddeepika42/Autopsy/assets/59677495/d0dba138-8be9-4ff0-9dfa-5fceecb2e8a8)

## Creating an Autopsy Case
Launch Autopsy. In the Welcome box, click "New Case".

Make these selections:
•	Case Name: Name your case F201
•	Base Directory: Select your Documents folder and click Next.
•	Assign it a case number of F201 and click Finish.
•	In the "1. Select Host" page, click Next.
•	In the "2. Select Data Source Type" page, accept the default of "Disk Image or VM File" and click Next.
•	In the "3. Select Data Source" page, click Browse, navigate to the RHINOUSB.dd file, and double-click it. Then click Next.
•	In the "4. Configure Ingest" page, click the "Select All" button and click Next.
•	In the "5. Add Data Source" page, Click Finish.

-Expand the containers to see the Images and "Deleted Files", as shown below.
![image](https://github.com/ddeepika42/Autopsy/assets/59677495/9edfd5fa-08b9-4902-b22e-dfb8e455cb3d)

-Find the image of a mother rhinoceros and her child. That's the flag.
![image](https://github.com/ddeepika42/Autopsy/assets/59677495/05c004d4-2ea7-4960-ae81-caf410adbbf6)

## Examining Deleted Files
![image](https://github.com/ddeepika42/Autopsy/assets/59677495/9f0f007b-b932-452c-8155-f67fdbc8575c)

## Sorting by File Type
In the top right pane, scroll to the right. Click "MIME Type", outlined in red in the image below, to sort the files, and put the "application/msword" file at the top.

![image](https://github.com/ddeepika42/Autopsy/assets/59677495/9dd73dbf-b522-41f8-b883-269c7dfcc6fb)

## Reading the Diary
The "application/msword" file is a diary. Read through it and find the flag below.

Find the location of the missing hard drive. That's the flag --> **"Mississippi River"**

Find the location of the missing hard drive. That's the flag --> Unalloc_4_279040_259506176
![image](https://github.com/ddeepika42/Autopsy/assets/59677495/4ec106d0-2d98-4e0b-9372-388aaf315271)




