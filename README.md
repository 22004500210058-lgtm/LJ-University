


 


Subject Coordinator	Dasa Jayshree
Subject Faculties	Dasa Jayshree



SRNO.	Name of the program	Page no	Faculty Sign
1	Creating a Forensic Image Using FTK Imager
Practical 1.1: Mounting a Forensic Image Using FTK Imager	3	
2	Checking the File System of a Drive
Practical 2.1: Viewing NTFS MACB Timestamps Practical 2.2: Viewing the NTFS USN Journal	15	
3	Viewing Windows Event Logs for USB Device Analysis	26	
4	Checking Evidence Integrity Verification Using MD5, SHA-256, and SHA-512	31	
5	Memory Acquisition Using Magnet DumpIt
Practical 5.1: Preparing the Memory Acquisition Dump File	40	
6	Setting Up the Volatility 3 Framework
Practical 6.1: Simulating a Test Process for Analysis	48	
7	Analyzing a Memory Dump Image Using Volatility 3 Practical 7.1: Identifying System Information (windows.info) Practical 7.2: Listing Running Processes (windows.pslist) Practical 7.3: Viewing the Process Tree (windows.pstree)
Practical	7.4:	Scanning	for	Hidden	Processes (windows.psscan)
Practical	7.5:	Extracting	Network	Connections (windows.netscan)	57	
 

	Practical	7.6:	Recovering	Command-Line	Arguments (windows.cmdline)
Practical	7.7:	Listing	Loaded	DLLs	for	a	Process (windows.dlllist)
Practical 7.8: Detecting Code Injection (windows.malfind)
Practical	7.9:	Scanning	Windows	Services (windows.svcscan)		
8	Exporting Volatility Analysis Output for Reporting (Using commands save all files)	70	
9	Creating and Analyzing a Disk Forensic Image Using Autopsy	78	
10	Network Forensics — Analyzing a PCAP File Using Wireshark	83	

11	Android Forensics Using ADB (Android Debug Bridge) Practical 1.1: Installing ADB Platform Tools and Enabling Developer	Options
Practical 1.2: Retrieving Device Information and Evidence
Using ADB Shell Commands		
12	APK Analysis and SQLite Artifact Recovery (DIVA APK).	88	
13	IOS Forensic Artifact Recovery		
14	Cloud Account Artifact Investigation	96	
15	Email Header Analysis and Spoofing Detection	105	
16	AI-Assisted Log Triage Using Machine Learning		
17	Basic Media Forensics		
18	Error Level Analysis (ELA)		
19	Simple ML-Based Deepfake Detection Concept		
20	Simple Digital Forensic Timeline		
 


PRACTICAL NO. 1
Title: - Creating a Forensic Image Using FTK Imager
1.	Aim
To create a forensic (bit-by-bit) image of a storage device using FTK Imager, so that the original evidence remains unaltered
2.	Objectives
1.	To create a forensic (bit-by-bit) image of a storage device using FTK Imager.
2.	To preserve the original evidence without any alteration, using a write blocker.
3.	To verify the image's integrity using MD5/SHA1 hash values.
4.	To document case details (case number, evidence number, examiner) for the chain of custody.
3.	Theory

•	A forensic image is an exact, sector-by-sector copy of a storage device, including deleted files and unallocated space. Investigators analyse the image so the original evidence stays unchanged.
•	A write blocker allows reading from the source but blocks all write commands, so the evidence cannot be modified.
•	FTK Imager is a free Exterro tool that creates images of physical drives, logical drives, and image files. It supports two main formats: RAW (dd), an uncompressed exact copy, and E01 (EnCase), a compressed format that also stores case details and hash values.
•	Hashing (MD5/SHA1) gives a fixed-length value for the data, and any change produces a completely different value. If the source and image hashes match, the image is an exact copy.
•	Forensic Imaging is important because it allows investigators to examine a copy instead of working directly on the original device. A write blocker, where appropriate, helps prevent accidental changes to the source during acquisition. This process helps preserve evidence integrity and supports reliable forensic analysis.
 


4.	Procedure
Download and install FTK Imager from the official Exterro website.

Figure 1: To download FTK imager.



Launch FTK Imager and connect the source device (the disk, USB drive, or memory card to be imaged) to the workstation. Use a write blocker where available so the source cannot be modified.
Figure 2: To install FTK imager.
 



Go to File → Create Disk Image

Figure 3: To go file menu then create disk image.



Select the source type - Physical Drive, Logical Drive, or Image File - depending on what is being acquired.
 
Figure 4: To select source type (Logical Drive)
 



Choose the specific source drive from the list and click Finish.

Figure 5: To choose Specific Path



Click Add under Image Destination(s) and choose an image type, typically E01 (EnCase) or RAW (dd).
Figure 6: Select Raw (dd).
 



Enter case details such as Case Number, Evidence Number, and Examiner name for documentation.

Figure 7: To fill that detail then click next.



Choose a destination folder and file name for the image, and set an image fragment size if required.

Figure 8: To select image destination then select 200 sizes.
 



Ensure Verify images after they are created is checked, so FTK Imager automatically computes and checks the hash of the image.
Figure 9: To verify image after they are created.



Click Start to begin the imaging process and wait for it to complete.

Figure 10: To start process then wait to complete of process.
 



Once finished, record the MD5/SHA1 hash values shown in the summary — these prove the image is an exact, unaltered copy of the source.

Figure 11:  To finished process.



5.	Conclusion:
An exact, forensically sound bit-stream image of the target storage media was successfully generated using FTK Imager. The implementation of write blocking ensured zero evidence contamination, and identical pre- and post-acquisition cryptographic hashes (MD5 and SHA-1) verified complete data authenticity and legal admissibility.
 


PRACTICAL NO. 1.1
Title: - Mounting a Forensic Image Using FTK Imager
1.	Aim: -
To mount a previously created forensic image as a virtual drive so its contents can be browsed as if it were the original device.
2.	Objectives
1.	To mount a forensic image (e.g., Evidence.E01) as a virtual drive using FTK Imager.
2.	To browse the image's files and folders in read-only mode, as if it were the original device.
3.	To examine the evidence without modifying the image file.
4.	To unmount the image safely after the examination.

3.	Theory: -

Mounting an image loads it as a read-only virtual disk on the examiner's system, allowing the file structure to be explored with normal tools (such as File Explorer) without modifying the underlying image file.

Read-only access is essential for evidence integrity. Any write to the image would change its hash value, which could make the evidence inadmissible or open to challenge. Examiners therefore calculate a hash (MD5, SHA-1, or SHA-256) before and after mounting to confirm nothing was altered, and they document each step.

Common tools include FTK Imager, Arsenal Image Mounter, and OSFMount on Windows, and mount with the ro,loop options (or ewfmount for E01 files) on Linux.

Mounting has limits. It exposes only the active file system, so deleted files, unallocated space, and slack space remain hidden. Deep analysis therefore requires forensic suites such as Autopsy, EnCase, FTK, or X-Ways, which parse the image directly. Mounting is best suited to quick triage, antivirus scans, or tools that need a drive letter. Even then, using a
 
dedicated forensic workstation helps avoid side effects like thumbnail generation or indexing.
4.	Procedure
Open FTK Imager.

Figure 1: To open FTK image.



Go to File → Image Mounting.

Figure 2: Go to file and open image mounting
 





Click Browse and select the forensic image file (for example, Evidence.E01) ...

Figure 3: To select the forensic image file




Choose the Mount Type (Physical & Logical, Logical only, etc.) and Drive Letter to assign.

Figure 4: To choose mount type (image file)
 





Click Mount. The image will now appear as a new drive in File Explorer...

Figure 5: To create a new drive (Recover) in file explorer



Browse the mounted drive to view its files and folders as read-only evidence.

Figure 6: To see file & folder mounted.
 





When finished, return to Image Mounting and click Unmount to safely detach the image.

Figure 7: To safely unmount the detach the imager.



5.	Conclusion:
In this lab, an exact bit-by-bit forensic duplicate of the evidence drive was acquired and verified via matching MD5 and SHA-1 hash values using FTK Imager and write-blocking techniques. The acquired image was then safely mounted as a read-only virtual drive, enabling native exploration of evidence files without risk of data alteration. Finally, the storage media's file system (NTFS/FAT32) was accurately identified, establishing the baseline structure, metadata types, and forensic artifacts available for further investigative analysis.
 


PRACTICAL NO. 2
Title: - Checking the File System of a Drive
1.	Aim: -
To identify the file system (such as NTFS or FAT32) used by a storage drive.

2.	Objectives
1.	To identify the file system (e.g., NTFS, FAT32, exFAT) used by a storage drive.

2.	To check a drive's file system using File Explorer.

3.	To understand why the file system matters in forensics, since it determines which metadata and artefacts (timestamps, journals, permissions) are available for analysis.

3.	Theory

A file system defines how data is stored, organised, and retrieved on a storage device. It sits between the operating system and raw storage, dividing the disk into clusters, tracking which clusters belong to which file, and recording metadata such as names, sizes, timestamps, and permissions. Common Windows file systems are NTFS, FAT32, and exFAT.
NTFS is the most forensically rich. Its Master File Table (MFT) holds a record for every file,  with  separate  timestamps  in  the  $STANDARD_INFORMATION  and
$FILE_NAME attributes, whose comparison can reveal timestamp tampering. Journals such as $LogFile and $UsnJrnl record changes, helping reconstruct creation, renaming, and deletion. NTFS also supports permissions, encryption, and Alternate Data Streams, where data can be hidden.
FAT32 uses a File Allocation Table to chain clusters. It has no journaling or permissions, and a 4 GB file size limit. exFAT removes that limit for flash media but also lacks journaling and strong security features.
 
In forensics, knowing the file system matters because it determines which artefacts are available, how timelines are built from timestamps, and how deleted files can be recovered. Since deleted entries are usually only marked unused, names and data often survive. It also guides tool selection and helps examiners interpret and explain findings accurately in court.
Method 1: Using File Explorer
Open This PC in Disk management.
Figure1 : To open disk management

2.	Right-click on Local Disk (C:) (or the drive to be checked).

Figure 2: To right click then click properties.
 





3.	Select Properties.

Figure 3: To open properties menu.



4.	On the General tab, look at the File system field to see the format in use (for example, NTFS).

Figure 4: To show File System: NTFS.
 
PRACTICAL NO. 2.1
Title: - Viewing NTFS MACB Timestamps
1.	Aim: -
To view and interpret the MACB timestamps (Modified, Accessed, Changed, Birth/Created) of files using the Windows dir command.
2.	Objectives
1.	To view the MACB timestamps (Modified, Accessed, Changed, Birth/Created) of files using the Windows dir command.
2.	To display the creation, last-written, and last-accessed times using dir /T:C, dir /T:W, and dir /T:A.
3.	To interpret these timestamps to build a timeline of file activity.
3.	Theory
MACB Timestamps:
•	M – Modified: Time when file content was last modified.
•	A – Accessed: Time when the file was last accessed.
•	C – Changed: Time when file metadata or file-system information changed.
•	B – Birth/Created: Time when the file was created.
4.	Procedure
1.	Open Command Prompt.

Figure 1: To open cmd prompt.
 



2.	Navigate to the folder to be examined using the cd command.

Figure 2: To change directory for examine folder.



3.	To display the Creation Time of files and folders, run:

dir /T:C

Figure 3: Displays the Creation Time (C) — when the file or folder was originally created. This helps determine when a file was first downloaded, copied, or saved.
 
4.	To display the last Written/Modified time, run: (dir /T: W)

Figure 4: Displays the Write time (W) — when the file's contents were last modified.

5.	To display the last Accessed time, run: (dir /T: A)

Figure 5: Displays the Access time (A) — when the file was last opened or read.

5.	Conclusion
In this practical, the MACB timestamps of files were viewed using the Windows dir command with the /T:C, /T: W, and /T: A switch. These showed when each file was created, last modified, and last accessed. Comparing these times helps build a timeline of file activity, which is useful in forensic investigations.
 
PRACTICAL NO. 2.2
Title: - Viewing the NTFS USN Journal
1.	Aim
To view the USN Journal on an NTFS volume and understand its forensic significance.
2.	Objectives
1.	To view the configuration of the NTFS USN Journal using fsutil usn queryjournal.
2.	To read the journal entries of a volume using fsutil usn readjournal.
3.	To identify the file name, change type (reason code), and update sequence number (USN) in each record.
4.	To understand the forensic value of the USN Journal.
3.	Theory
•	The USN (Update Sequence Number) Journal is an NTFS feature that keeps a log of changes made to files and folders on a volume. Each record stores the file name, the reason for the change (e.g., file created, deleted, renamed, data overwritten), a timestamp, and a unique USN.
•	fsutil usn queryjournal shows the journal's settings, such as the Journal ID, maximum size, and allocation delta. fsutil usn readjournal lists the recorded entries. Administrator rights are required.
•	In forensics, the journal helps show which files were created, modified, renamed, or deleted, and in what order. It can reveal activity even after a file has been deleted. It is a fixed-size log, so older entries are overwritten over time.
4.	Procedure
1.	Open Command Prompt as Administrator.

Figure 1 : To open cmd in administrator.
 



2.	To view the journal's configuration for a volume, run:

Figure 2 : To run fsutil usn queryjournal C: that command.





3.	Review the output, which shows details such as the Journal ID, maximum size, and allocation delta.
















Figure 3 : To show details.
 
4.	To display the actual journal entries recorded for the volume, run:

Figure 4 : Then run fsutil usn readjournal C: command.

5.	Examine the returned records, noting the file name, the type of change (reason code), and the update sequence number for each entry.
















Figure 5 : To show details.

5.	Conclusion :
In this practical, the USN Journal was viewed using the fsutil usn commands. The journal's configuration and its change records were examined, showing the file names, reason codes, and USNs. This log helps investigators reconstruct file activity on an NTFS volume, including deleted or renamed files.
 
PRACTICAL NO. 3
Title :- Viewing Windows Event Logs for USB Device Analysis
1.	Aim
To use Windows Event Viewer to identify evidence of USB storage device activity on a system.
2.	Objectives
1.	To use Windows Event Viewer to find evidence of USB storage device activity.
2.	To locate the USB, Kernel-PnP, and USBSTOR log sources.
3.	To identify when a USB device was connected, detected, or installed, along with its device identifiers.
4.	To record the findings relevant to an investigation.
3.	Theory
Windows records device activity in event logs, which show whether a USB storage device was connected and when.
•	USB: general USB connection events.
•	Kernel-PnP: when Windows detected or installed a device.
•	USBSTOR: details of USB storage devices such as pen drives and external hard disks.
Each event includes a timestamp and device identifiers (name, serial number). This helps investigators link a device to a time, for example in cases of data theft. Logs can be cleared or overwritten, so they should be supported by other evidence.
4.	Procedure
1.	Press Win + R, type eventvwr.msc, and press Enter to open Event Viewer.

Figure 1 : To open Event Viewer.
 





2.	In the left pane, expand Applications and Services Logs → Microsoft → Windows.

Figure 2 : To expand left pane.





3.	Locate the relevant log source for the artefact being investigated, using the keywords below:

Figure 3 : To open USB connection events.
 



•	Kernel-PnP — for Plug and Play device detection/installation events

Figure 4 : To open kernel-PnP.







•	USBSTOR — for USB storage device details

Figure 5: To open USBSTOR.
 
4.	Select the log and review the Operational log entries in the centre pane.

Figure 6: To review that log.

5.	Double-click an event to view its details, including the timestamp and device identifiers, and record any findings relevant to the investigation.
Figure 7: To findings relevant to the investigation.

5.	Conclusion

In this practical, Windows Event Viewer was used to examine the USB, Kernel-PnP, and USBSTOR logs. These showed when USB storage devices were connected or installed, along with their identifiers. This helps investigators establish the use of removable devices on a system.
 
PRACTICAL NO. 4
Title: - Integrity Verification of Digital Evidence Using MD5 Hash
1.	Aim
To verify the integrity of a forensic evidence file using the MD5 (Message-Digest Algorithm 5) hashing algorithm and determine whether the evidence has been altered or modified.
2.	Objectives
After completing this practical, students will be able to:
•	Understand the concept of digital evidence integrity.
•	Understand the concept of hashing.
•	Generate an MD5 hash value for a digital file.
•	Identify changes made to a digital file using its hash value.
•	Verify whether a file has remained unchanged.
3.	Theory
3.1	Digital Evidence Integrity
Evidence integrity means ensuring that digital evidence remains exactly the same as it was when it was originally collected. The evidence should not be changed, modified, or tampered with during investigation.
3.2	What is Hashing?
Hashing is a process that converts data or a file into a fixed-length value called a hash value or hash digest.
3.3	What is MD5?
MD5 (Message-Digest Algorithm 5) is a hashing algorithm that generates a 128-bit hash value, normally represented as a 32-character hexadecimal value.
For example: d41d8cd98f00b204e9800998ecf8427e
If the contents of a file are changed, its MD5 hash value will normally also change.

Note: MD5 is useful for demonstrating file-integrity checking, but it is not considered suitable for modern cryptographic security because collision attacks exist. In forensic practice, stronger algorithms such as SHA-256 are generally preferred.

4.	Procedure
 
Part A – Create a Sample File

Step 1: Create a Word Document
1.	Open Microsoft Word.
2.	Create a New Blank Document.
3.	Type some sample information in the document.
For example:
Name: Student Name
Roll No.: 101
Subject: Cyber Forensics
Practical: Integrity Verification
4.	Save the document on the computer. Example filename: Evidence_File.docx
Screenshot 1
Take a screenshot showing the created Word document.

Figure 1: Creation of the sample evidence file

Part B – Generate the Original MD5 Hash
Step 2: Open the MD5 Hashing Website

1.	Open a web browser.
2.	Go to:

https://md5file.com/
 
Screenshot 2

Take a screenshot of the MD5 hashing website.

Figure 2: MD5 hashing website

Step 3: Select the File
1.	On the website, locate the Choose File option.
2.	Click Choose File.
Screenshot 3

Take a screenshot showing the Choose File option.

Figure 3: Selecting the evidence file
 


Step 4: Upload the Word File

1.	Browse to the location where Evidence_File.docx is saved.
2.	Select the file.
3.	Click Open.

The selected file will be uploaded to the website. Step 5: Generate the MD5 Hash
1.	Wait for the website to process the file.
2.	The website will generate an MD5 hash value.
3.	Carefully record the generated hash value.

Example:

Original MD5 Hash: - 149985a072120cd1a7a54dd1f6efc650

Screenshot 4

Take a screenshot showing the generated MD5 hash.

Figure 4: Original MD5 hash value
 
Part C – Modify the Evidence File
Step 6: Open the Word File
1.	Close the browser or keep it open.
2.	Open Evidence_File.docx.
3.	Make a small change to the document.

For example, change:
Roll No.: C36 to
Roll No.: 36
4.	Save the modified file.
Step 7: Generate the MD5 Hash Again
1.	Return to the MD5 hashing website.
2.	Select the modified Evidence_File.docx.
3.	Upload the file.
4.	Generate the MD5 hash again.
5.	Record the new hash value. Example:
Modified MD5 Hash: - 0c0ddbdc01d753bf4556f5e3f0e4c3a6
Screenshot 5
Take a screenshot showing the new hash value.


Figure 5: MD5 hash after modifying the file
 
Part D – Compare the Hash Values
Step 8: Compare the Original and Modified Hash Compare the two hash values.

File Status	MD5 Hash Value
Original File	149985a072120cd1a7a54dd1f6efc650

Modified File	0c0ddbdc01d753bf4556f5e3f0e4c3a6

If the file was modified, the MD5 hash value changes. Therefore:
Original Hash ≠ Modified Hash
This indicates that the contents of the file have changed.


Part E – Verify the Original File
Step 9: Restore the Original Content

1.	Open the modified Word document.
2.	Remove the changes made in Step 6.
3.	Restore the document to its original content.
4.	Save the file.

Step 10: Generate the MD5 Hash Again

1.	Open the MD5 hashing website.
2.	Upload the restored original file.
3.	Generate the MD5 hash.
4.	Record the hash value.

Example: Restored File MD5 Hash: d226519eb9c58b9495704caa4c89cfe2
 
Screenshot 6

Take a screenshot showing the hash of the restored file.

Figure 6: MD5 hash of the restored original file

5.	Conclusion

In this practical, the concept of digital evidence integrity was studied using MD5 hashing. The experiment demonstrated that a change in the contents of a digital file results in a different hash value. Therefore, hash values can be used to verify whether digital evidence has been altered.
 
PRACTICAL NO. 5
Title: - Memory Acquisition Using Magnet DumpIt

1.	Aim
To acquire a forensic image of a live system's physical memory (RAM) using Magnet DumpIt, so it can be analyzed for running processes, network activity, and malware artefacts.
2.	Objectives
RAM is volatile and loses its contents once the system is powered off. Magnet DumpIt is a free, lightweight tool that captures the complete contents of physical memory into a single dump file (.dmp/. raw) while the system is still running, preserving live evidence for offline analysis with tools such as Volatility.
3.	Theory

3.1	Volatile Memory: RAM temporarily stores data required by running programs. Its contents are generally lost when the computer is powered off.

3.2	Memory Forensics: Memory forensics helps investigators examine running processes, network connections, and possible malware traces.

3.3	Magnet DumpIt: Magnet DumpIt is a memory acquisition tool used to capture physical memory from a live system and save it as a dump file.

3.4	Memory Dump Analysis: The acquired dump can be examined using forensic tools such as Volatility to investigate system activity and potential threats.

3.5	Verification: After acquisition, the dump file's name, size, and creation time should be recorded. Its size may differ from the installed RAM capacity.

4.	Procedure
1.	Download Magnet DumpIt for Windows from the official Magnet Forensics website:
 


Link: https://www.magnetforensics.com/resources/magnet-dumpit-for-windows/

Figure 1: To download dumpit in above website.







2.	Install (or extract, if a portable build) DumpIt on the workstation to be imaged.

Figure 2: To install dumpit file.
 



3.	Run DumpIt with administrator privileges and follow the prompt to begin acquisition. This creates the memory forensic image — memory acquisition is now complete.
















Figure 3: To run that file and create dmp file.



4.	Note the location and filename of the generated dump file (for example, C:\Memory_Forensic\HOSTNAME-YYYYMMDD-HHMMSS.dmp).
















Figure 4: Above location to show created dump file.
 



5.	Verify the image was created successfully by checking its file size (it should be approximately equal to the amount of RAM installed on the system).















Figure 5: To verify dump file was created.



5.	Conclusion
In this practical, a memory image of a live system was acquired using Magnet DumpIt. The dump file was created and its size was checked against the installed RAM. This image preserves volatile evidence and can be analysed offline for processes, network activity, and malware artefacts.
 
PRACTICAL NO. 5.1
Title: - Preparing the Memory Acquisition Environment

1.	Aim
To prepare a dedicated folder structure to organise the memory image and all analysis tools before beginning acquisition and analysis.
2.	Objectives
•	To create a dedicated working folder (e.g., C:\Memory_Forensic) for the exercise.
•	To keep the memory image and the analysis tools together in one place.
•	To verify that the image is present using File Explorer or the dir command.

3.	Theory
Organising evidence and tools in a single dedicated folder makes the work easier to manage and helps keep the investigation consistent and documented. Keeping the memory image with the acquisition tool also makes it easy to find and analyse later. Checking the folder afterward, using File Explorer or dir, confirms that the image was saved correctly.
4.	Procedure
1.	Create a working folder for the exercise, for example C:\Memory_Forensic.

Figure 1: To create Memory Forensic folder.
 



2.	Copy the DumpIt tool folder into this working folder.

Figure 2: To copy dumpit tool in that folder.





3.	Once acquisition is complete, move (or confirm) the generated memory image file is also saved inside this same working folder, so all evidence and tools are kept together.
















Figure 3: To generate image and paste in working folder.
 



4.	Verify the image is present by checking the folder in File Explorer or by running dir in Command Prompt, for example: C:\Windows\System32> dir C:\Memory_Forensic
















Figure: To check image is there or not using dir command.

5.	Conclusion
In this practical, a working folder was created and the DumpIt tool and the memory image were kept together in it. The presence of the image was confirmed using the dir command. This organised setup prepares the system for memory analysis.
 
Practical 6
Title: - Setting Up the Volatility 3 Framework

1.	Aim
To install and configure the Volatility 3 memory-forensics framework so that a memory dump can be analyzed.
Volatility is an open-source memory-forensics framework that parses a raw memory dump and reconstructs meaningful artefacts from it, such as processes, network connections, and loaded modules. Volatility 3 is Python- based and run via a script called vol.py together with a set of built-in analysis plugins.
2.	Objectives
•	To install the Volatility 3 memory-forensics framework.
•	To configure the required Python environment for Volatility 3.
•	To install the additional Python packages required by Volatility plugins.
•	To prepare the system for analyzing memory dump files.
•	To understand the basic setup and execution of the vol.py script.

3.	Theory

Volatility is a globally recognized, open-source memory forensics framework designed for the extraction and analysis of digital artifacts from volatile physical memory (RAM) dumps. Originally introduced in 2007, it reconstructs the runtime state of a machine at the exact moment of acquisition. Forensic investigators use Volatility to analyze running processes, active network connections, open handles, injected DLLs, and rootkits without relying on the integrity of the potentially compromised host operating system.
A critical innovation in Volatility 3 is its dynamic symbol resolution using Intermediate Symbol Format (ISF) JSON tables. Instead of relying on static pre-configured profiles, Volatility 3 scans the memory dump to identify the kernel build, GUID, and debugging data block (KdDebuggerDataBlock). It then accesses or downloads the necessary Program Database (PDB) symbol tables from official symbol servers, enabling accurate mapping of Windows kernel data structures across diverse builds.
 


4.	Procedure
1.	Download Volatility 3 from its official GitHub repository: Link: https://github.com/volatilityfoundation/volatility3















Figure 1: To install volatility3.



2.	Extract the ZIP file to the working folder created earlier (e.g., C:\Memory_Forensic).

Figure 2: To extract that file in working folder.
 



3.	Open Command Prompt and confirm Python is installed by checking its version: python --version (Example output: Python 3.11.x)















Figure 3: To check python version.



4.	If the workstation is behind a proxy server, configure the proxy environment variables before installing any Python packages, for example:
set HTTP_PROXY=http://192.168.10.253:808 | set HTTPS_PROXY=http://192.168.10.253:80

Figure 4: To set proxy in cmd.
 
5.	Navigate (cd) into the extracted volatility3 folder using Command Prompt, so that vol.py can be run directly in the following practicals.
















Figure 5: To open cmd in volatility3 folder.

6.	Install the additional Python packages Volatility needs for certain plugins (such as malfind and DLL analysis): pip install pefile pycryptodome
 
Figure 6: To install pycryptodome.

5.	Conclusion
Volatility 3 was successfully set up and configured with the required Python environment and additional packages. The system is now ready to use the vol.py script and Volatility plugins for memory-dump analysis. This practical provided an understanding of the basic installation and configuration required for conducting memory-forensics investigations.
 
PRACTICAL NO. 6.1
Title: - Simulating a Test Process for Analysis (Training Malware Script)

1.	Aim
To create a harmless, long-running training script that simulates a suspicious process, so that it has a visible PID to locate and investigate in the later Volatility practicals.
2.	Objectives
For classroom use, a real malware sample is unsafe and unnecessary. A simple, clearly-labelled Python script that runs indefinitely and prints its own Process ID (PID) is sufficient to practice identifying and investigating a "suspicious" running process during memory analysis.
3.	Theory
Analyzing live, malicious software in an educational or laboratory setting presents serious security hazards, including potential host infection, data loss, and lateral movement across networks. In digital forensics pedagogy, simulating suspicious process behavior with benign scripts provides a completely safe, controlled, and effective alternative. A synthetic training script reproduces core characteristics of malicious processes—such as continuous background presence and memory residency—without containing harmful or destructive payloads.
Every active process executed by the Windows operating system is allocated a unique numerical identifier called a Process ID (PID). The Windows kernel uses PIDs to manage process address space, handle tables, access tokens, and execution threads. In memory forensics, identifying unknown, rogue, or suspicious PIDs is the central objective of analysis. By configuring the training script to output its assigned PID via os.getpid(), investigators establish an unambiguous ground truth before imaging RAM.
4.	Procedure
1.	Open a text editor and create a new file named training_malware.py with the following contents:
Import time import os
print("TRAINING MALWARE SIMULATION")
print("This program is harmless.")
 
print("PID:", os.getpid()) while True: time.sleep(10)

Figure 1: To create malware file.





2.	Save the file inside the working folder (e.g., C:\Memory_Forensic\training_malware.py).

Figure 2: To save malware file in working folder.
 



3.	Open Command Prompt, navigate to the folder, and confirm the file is present: Dir















Figure 3: To check directory on working folder.



4.	Run the script and leave it running in the background: python Malware.py















Figure 4: To run malware file.
 



5.	Note the PID printed by the script (for example, PID: 1234) — this is the process to look for in the upcoming Volatility practicals.
















Figure 5: To note PID (13820).



5.	Conclusion
In this practical, we developed and executed a benign training malware script (Malware.py) to simulate a suspicious, persistent process for digital memory analysis. The script was launched in PowerShell, confirming its continuous execution and revealing its runtime Process ID (PID: 10780). By keeping the script running in the background with an infinite sleep loop, we ensured that its runtime process state, kernel handles, and memory allocations remained active in physical RAM. This established a verifiable, known target process that can be identified, traced, and analyzed using Volatility 3 plugins in subsequent memory forensics practicals.
 
PRACTICAL NO. 7
Title: - Analyzing a Memory Image Using Volatility 3
1.	Aim
To analyze the acquired memory dump using various Volatility 3 plugins in order to identify running processes, network activity, and possible malware artefacts.
Every Volatility 3 command follows the same general syntax: the vol.py script is pointed at the memory dump using -f, followed by the name of the plugin to run. Different plugins extract different categories of forensic artefacts from the same underlying image.
python vol.py -f "<path to memory dump>" <plugin name>

2.	Objectives
•	To analyze a Windows memory image using Volatility 3.

•	To identify running and hidden processes from the memory dump.

•	To examine parent-child relationships between processes.

•	To analyze network connections and command-line activities.

•	To examine loaded DLLs and detect possible code injection.

•	To scan Windows services for suspicious or malicious activity.

3.	Theory
3.1	Volatility 3 Plugin Architecture and Syntax

Volatility 3 operates using a unified, modular command-line syntax: python vol.py -f "<path to memory dump>" <plugin name>. The framework uses specialized translation layers to reconstruct the virtual memory space of the target operating system from raw physical memory dumps. By applying specific plugins, forensic analysts can extract targeted categories of digital artifacts—such as kernel variables, active threads, memory allocations, and network sockets—without modifying or contaminating the underlying evidence file.
3.2	Process Enumeration and Hidden Process Detection

Windows manages active processes using a doubly-linked circular list of Executive Process Blocks (EPROCESS) pointed to by the kernel variable PsActiveProcessHead. Standard plugins
 
like windows.pslist traverse this list to report active processes. However, advanced rootkits can perform Direct Kernel Object Manipulation (DKOM) to unlink malicious processes from this list. To counter this evasion technique, Volatility provides windows.pstree to visualize parent-child relationships and windows.psscan to perform pool tag scanning, which discovers unlinked, hidden, or previously terminated processes.
4.	Procedure
1.	Run the windows.info plugin against the memory image:

python vol.py -f "C:\Memory_Forensic\HJP-20260818-133754.dmp" windows.info

Figure 1: To find and information gathering about plugins.

2.	Review the output fields:

•	Kernel Base — the memory address where the Windows kernel is loaded

•	DTB (Directory Table Base) — used internally to translate virtual to physical memory addresses
•	IsPAE — indicates whether Physical Address Extension is enabled

•	Is64Bit — confirms whether the captured system is a 32-bit or 64-bit build of Windows
 

Title: - Listing Running Processes (windows.pslist) Procedure
1.	Run the windows.pslist plugin:

python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260820-051628.dmp" windows.pslist















Figure 2: To run pslist plugin.

2.	Review the output columns:

•	PID — Process Identifier, a unique number for each running process

•	PPID — Parent Process ID, the PID of the process that launched it

•	Offset(V) — the virtual memory address of the process structure

•	Threads — the number of threads associated with the process

•	Wow64 — indicates whether a 32-bit process is running under 64-bit Windows
 

Title: - Viewing the Process Tree (windows.pstree) Procedure
1. Run the windows.pstree plugin:

python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260820-051628.dmp" windows.pstree















Figure 3 : To run pstree plugin.

Purpose: windows.pstree displays the same process list as pslist, but arranged hierarchically to show the parent-child relationship between processes — useful for spotting an unusual process spawned from an unexpected parent.
 

Title :- Scanning for Hidden Processes (windows.psscan) Procedure
1.	Run the windows.psscan plugin:

python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260820-051628.dmp" windows.psscan















Figure 4: To run psscan plugin.

Purpose: psscan scans memory pool structures directly, rather than relying on the operating system's own process list.
This can reveal processes that were deliberately hidden or unlinked from the normal list.
 
PRACTICAL NO. 7.5
Title: - Extracting Network Connections (windows.netscan) Procedure
1.	Ensure the required Python packages are installed:
pip install pefile pycryptodome

Figure 5 : To install pycryptodome package.

2.	Run the windows.netscan plugin:

python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260820-051628.dmp" windows.netscan
















Figure 6 : To run netscan plugins.
 



3.	Review the output columns:

•	Local IP address and Local port

•	Remote IP address and Remote port

•	Protocol (TCP/UDP)

•	PID — the process that owns the connection
 

Title: - Recovering Command-Line Arguments (windows.cmdline) Procedure
1.	Run the windows.cmdline plugin:

python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260820-051628.dmp" windows.cmdline















Figure 7: To run cmdline plugin.

Purpose: - This plugin performs command-line analysis — it recovers the exact command each process was launched with, which can reveal scripts, arguments, or download URLs used by a suspicious process.
 
PRACTICAL NO. 7.7
Title: - Listing Loaded DLLs for a Process (windows.dlllist) Procedure
1.	From the earlier windows.pslist output, choose a PID to investigate (for example, PID: 9528).
















Figure 8: To run pslist pluin for pid = 9528.

2.	Run the windows.dlllist plugin against that specific PID:
python vol.py -f "C:\Memory_Forensic\HJP-20260818-133754.dmp" windows.dlllist --pid 9528















Figure 9: To run specific PID 9528.
 



Purpose: A DLL (Dynamic Link Library) is a shared library loaded by a process at runtime. Reviewing a process's loaded DLLs can reveal unsigned or unusually named libraries consistent with malicious code.
 

Title: - Detecting Code Injection (windows.malfind) Procedure :-
1.	Run the windows.malfind plugin:

python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260819-041727.dmp" windows.malfind















Figure 10: To run malfind plugin.

Purpose: malfind scans process memory for regions with suspicious characteristics (such as executable permissions with no backing file on disk) — a strong indicator of code injection. Use it to investigate a suspicious process flagged earlier.
 

Title: - Scanning Windows Services (windows.svcscan) Procedure
1.	Run the windows.svcscan plugin: python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260819-041727.dmp"
windows.svcscan

Figure 11: To run svcscan plugin.

Purpose: - This performs a Windows services scan, listing all services registered in memory at the time of capture — useful for spotting a malicious service used for persistence.
5.	Conclusion
The memory image was analyzed successfully using various Volatility 3 plugins. System information, running processes, process relationships, network connections, command-line arguments, DLLs, and Windows services were examined. The practical demonstrated how memory forensics can be used to identify suspicious processes and possible malware artefacts in a Windows system.
 
PRACTICAL NO. 8
Title: - Exporting Volatility Analysis Output for Reporting

1.	Aim
To save the output of each Volatility plugin to individual text files, so the results can be included in a forensic report.

2.	Objectives
•	To export Volatility 3 plugin results into individual text files.
•	To save forensic analysis results for future reference.
•	To verify that each output file contains the expected analysis results.
•	To prepare organized evidence for inclusion in a forensic report.

3.	Theory
Volatility 3 outputs can be redirected from the Command Prompt to text files (.txt) using the
> operator. The 2>&1 option saves both normal output and error messages in the same file. This makes the analysis results easy to review, preserve, and include in a forensic report.
4.	Procedure
1.	Navigate to the volatility3 folder in Command Prompt (where vol.py is located).

Figure 1: To navigate volatility folder in cmd.
 



2.	Run each plugin again, redirecting its output to a text file inside the working folder, for example:
















Figure 2: To created text file for pstree.







Figure 3: To created text file for netscan.
 



 
Figure 4: To created text file for cmdline.










Figure 5: To created text file for malfind.
 





 
Figure 6: To created text file for dlllist.








Figure 7: To created text file for svcscan.
 






 
Figure 8: To created text file for pslist.





Figure 9: To created text file for psscan.
 





 
Figure 10: To created text file for info.

3.	All files were saved using the commands below. Only the filename and Windows-specific paths need to be changed. The yellow-highlighted sections indicate the parts that need to be modified. python vol.py -f "C:\Memory_Forensic\MCAJAISHREE-20260819-041727.dmp"
windows.pstree > "C:\Memory_Forensic\pstree.txt" 2>&1

Figure 11: To save text file for pstree.
 
4.	Confirm that a .txt file has been created for each plugin inside the working folder.

Figure 12: To all created text file in working folder.

5.	Open each text file to verify it contains the expected plugin output (the 2>&1 redirection also captures any error messages, which is useful for troubleshooting).
Figure 13: To open info.txt file.

5.	Conclusion
The outputs of the Volatility 3 plugins were successfully exported and saved as individual text files. The files were verified to contain the required analysis results and error messages, if any. This helped organize and preserve the forensic findings for further examination. The saved outputs can be easily reviewed, compared, and included as supporting evidence in the final forensic report.
 
PRACTICAL NO. 9
Title: - Creating and Analyzing a Disk Forensic Image Using Autopsy
1.	Aim
To create a forensic image of a local disk and analyze it using Autopsy, including generating an investigative report and a file activity timeline.
Autopsy is a free, open-source digital forensics platform built on The Sleuth Kit. It can create/ingest disk images, recover deleted files, extract email and web artefacts, and automatically build a timeline of file system activity, and export all findings into a formatted case report.
2.	Objectives
•	To create and analyze a forensic disk image using Autopsy.

•	To examine files, deleted files, web activity, and email artefacts.

•	To analyze file system activity using the Timeline feature.

•	To identify and tag important evidence from the forensic image.

•	To generate an investigative report containing the analyzed findings.

3.	Theory
3.1	Autopsy and TSK:

Autopsy is an open-source digital forensic tool that helps investigators examine disks and forensic images. The Sleuth Kit provides tools for analyzing file systems.
3.2	Automated Ingest Modules and Artifact Extraction

Autopsy uses modules to analyze files, identify file types, examine recent activity, and find known files using hash values.
3.3	File System Analysis and Deleted File Carving

Autopsy can display file metadata, MACB timestamps, and some deleted files that may be recoverable.
3.4	Timeline Analysis, Evidence Tagging, and Forensic Reporting
 
The Timeline feature helps arrange file activities by date and time. The report feature allows investigators to document findings.


4.	Procedure
1.	Download and install Autopsy from the official website (https://www.autopsy.com/).

Figure 1: To Download and install autopsy.

2.	Launch Autopsy and select Create New Case. Enter a case name and case number, then click Next.
Figure 2: To create new case.
 



3.	Choose Add Data Source and select the type of evidence to add (Disk Image, Local Disk, or a logical file set), then browse to the forensic image or drive to be analyzed.
 
Figure 3: To add data source and evidence type.



4.	Select the ingest modules to run automatically, at minimum enabling Recent Activity, Email Parser, and File Type Identification, then click Finish to begin ingestion.

Figure 4: To enabling Recent Activity.
 
5.	Once ingestion completes, expand the case tree in the left pane and review the extracted artefacts:
•	Web/Email artefacts — browser history, downloads, and recovered email messages
•	Deleted Files — recoverable files removed from the file system
•	File System — the full folder/file structure of the image, browsable like a normal drive


6.	Open the Timeline view (Tools → Timeline) to see a chronological view of file creation, modification, and access events across the image — useful for reconstructing user or attacker activity over time.
7.	Tag any files or artefacts relevant to the investigation for inclusion in the final report.

8.	Generate the case report via Tools → Generate Report, choose a report format (e.g., HTML), and select the modules/tagged items to include.
9.	Review the generated report, which summarizes the case details, extracted artefacts, and tagged evidence.
5.	Conclusion
The forensic disk image was successfully added and analyzed using Autopsy. Various digital artefacts such as files, deleted files, web activity, and email information were examined. The Timeline feature was used to understand file system activity, and relevant evidence was tagged for further investigation. Finally, an investigative report was generated to document and present the forensic findings in an organized manner.
 
PRACTICAL NO. 10
Title: - Network Forensics — Analyzing a PCAP File Using Wireshark
1.	Aim
To download and analyze a sample PCAP (packet capture) file using Wireshark for network forensic investigation purposes.
A PCAP file stores raw network packets captured from a network interface. Wireshark is a free, open-source protocol analyzer that opens PCAP files and lets an investigator inspect, filter, and reconstruct the network traffic they contain.
2.	Objectives
•	To understand the basics of network forensics using Wireshark.
•	To open and analyze a PCAP file containing captured network packets.
•	To identify hosts, IP addresses, and protocols involved in network communication.
•	To use display filters to find specific or suspicious network traffic.
•	To reconstruct network conversations and identify transferred files.

3.	Theory
Wireshark is a free, open-source network protocol analyzer used for examining captured network traffic. A PCAP file contains packets recorded from a network. Wireshark allows investigators to inspect source and destination IP addresses, protocols, ports, and network conversations. Features such as display filters, Follow TCP Stream, and Export Objects help identify and investigate suspicious network activity.
4.	Procedure
1.	Download and install Wireshark from the official website (https://www.wireshark.org/).

Figure 1: To download Wireshark then install
 



2.	Obtain a sample PCAP file for practice (for example, from a publicly available forensic-training packet-capture repository provided by your instructor) and save it locally.
















Figure 2: To save PCAP file in local drive.





3.	Open Wireshark and select File → Open, then browse to and open the downloaded PCAP file.
















Figure 3: To open PCAP file.
 



4.	Review the packet list pane and identify the hosts involved by examining the Source and Destination IP address columns.
















Figure 4: To login into that page.





5.	Identify the protocols present using the Protocol column (e.g., TCP, HTTP, DNS, TLS).
Figure 5: To identify protocol so that is TCP.
 
6.	Apply a display filter to focus on traffic of interest,

Figure 6: To apply filter on traffic.

7.	Right-click a packet belonging to a conversation of interest and select Follow → TCP Stream to reconstruct the full conversation as readable text.
















Figure 7: To convert readable text.

5.	Conclusion

The sample PCAP file was successfully opened and analyzed using Wireshark. Network hosts, IP addresses, protocols, and ports were examined using different display filters. TCP conversations were reconstructed using Follow TCP Stream, and transferred files could be extracted using Export Objects. This practical demonstrated how Wireshark can be used to investigate network traffic and identify useful forensic evidence.
 
PRACTICAL NO. 11
Title: Android Forensics Using ADB (Android Debug Bridge)

1.	Aim
To connect an Android device to a forensic workstation using ADB, retrieve device information, examine accessible files, acquire selected evidence files, and verify their integrity using cryptographic hashing.
ADB (Android Debug Bridge) is a command-line tool included with the Android SDK Platform Tools. It lets a forensic workstation communicate with a connected Android device over USB to retrieve device properties, files, and logs without altering the device's stored data, provided USB debugging is enabled and no commands modify the device.
2.	Requirements
•	Android smartphone
•	USB cable
•	Windows computer
•	Android SDK Platform Tools (ADB)
•	USB debugging enabled on the Android device

Practical 1.1: Installing ADB Platform Tools and Enabling Developer Options Procedure
1.	Download Android SDK Platform Tools from the official Android developer website and extract the ZIP file, for example to C:\platform-tools.
2.	Open the extracted platform-tools folder, click the File Explorer address bar, type cmd and press Enter to open a Command Prompt directly inside the folder.
3.	Verify the tools are present and working:
dir	adb.exe
adb version
4.	On the Android phone, open Settings → About phone → tap Build number 7 times until “You are now a developer” appears.
 
5.	Go back to Settings → Developer options and enable USB debugging. (Menu names may
differ slightly by manufacturer — Samsung, Xiaomi, OnePlus, Vivo, etc.)
6.	Connect the device by USB and verify the ADB connection:
adb	kill-server
adb	start-server
adb	devices
adb devices -l
Practical 1.2: Retrieving Device Information and Evidence Using ADB Shell Commands Procedure
1.	Retrieve manufacturer, brand and model:

adb	shell	getprop	ro.product.manufacturer
adb	shell	getprop	ro.product.brand
adb shell getprop ro.product.model
2.	Retrieve Android version, SDK version and build information:

adb	shell	getprop	ro.build.version.release
adb	shell	getprop	ro.build.version.sdk
adb	shell	getprop	ro.build.id
adb shell getprop ro.build.display.id
3.	Retrieve the device serial number and save the complete set of system properties for reporting:
adb	get-serialno
adb shell getprop > device_info.txt
4.	Retrieve storage, Disk Free and partition information and save it:
adb	shell	df	-h adb shell df -h > storage_info.txt
5.	List	internal/shared	storage	contents	and	review	mounted	filesystems: (-l = Long listing, -a = All files, -h = Human-readable)
adb shell ls -lah /sdcard/
6.	Retrieve account information and save it:
adb	shell	dumpsys	account adb shell dumpsys account > account_information.txt
7.	Retrieve network interface and Wi-Fi information, Service Set Identifier and save it:
adb			shell			ip		addr adb	shell	ip	addr	>		network_interfaces.txt adb shell dumpsys wifi | findstr /i "mWifiInfo SSID"
 
8.	Retrieve incoming/outgoing call log evidence and save it:
adb	shell	content	query	--uri	content://call_log/calls adb shell content query --uri content://call_log/calls --projection number:date:duration:type:name
adb shell content query --uri content://call_log/calls > call_log_raw.txt
9.	Retrieve contacts:
adb shell content query --uri content://contacts/phones
10.	Retrieve the list of downloaded files:
adb shell ls -lah /sdcard/Download/
3.	Purpose and Forensic Significance
Purpose: Each command extracts a distinct category of device evidence (identity, storage, accounts, network, communications) directly from the connected device without modifying it, and redirecting output to text files preserves the evidence for the forensic report.
 
PRACTICAL NO. 12
Title: - APK Analysis and SQLite Artifact Recovery (DIVA APK)

1.	Aim
To perform forensic analysis of an Android APK and identify application information, permissions, credentials, and SQLite database structures using the authorised test APK diva-beta.apk.
DIVA (Damn Insecure and Vulnerable App) is an intentionally vulnerable Android application created by Payatu for Android security training and educational analysis. It contains deliberate examples of insecure logging, hardcoded credentials, insecure data storage, input-validation problems, and access- control issues, making it a safe subject for a static-analysis exercise.
2.	Objectives
•	Preserve forensic integrity by generating an initial SHA-256 hash and working exclusively on a copied APK.
•	Unpack APK archive layers to analyze the file hierarchy and internal assets.
•	Disassemble binary bytecode and XML layouts into human-readable formats using Apktool.
•	Extract	package	identity,	application	permissions,	and	components	from AndroidManifest.xml.
•	Identify hardcoded secrets and credentials across Smali code via targeted string searching.
•	Locate embedded SQLite queries and table definitions to assess local data storage practices.
•	Record all outputs, hashes, and security findings in a structured forensic log.

3.	Theory
•	APK Architecture: - An Android Package (APK) is a ZIP-formatted archive containing compiled Dalvik bytecode (classes.dex), pre-compiled resource tables, and a binary AndroidManifest.xml.
•	Evidence Integrity: - In digital forensics, the original evidence must remain unaltered. A cryptographic hash (e.g., SHA-256) is recorded first, and all analysis is executed strictly on a bitstream duplicate (working copy).
 
•	Static Analysis & Decompilation: - Binary XML and compiled bytecode cannot be read in a standard text editor.
4.	Procedure
Step 1 – Download 7-Zip
Open the official 7-Zip download page and choose Download .exe – 64-bit Windows x64. The file will be named similar to
















Figure 1: To download 7zip tool.



Step 2 – Install and verify 7-Zip
Figure 2: To install 7 Zip tool.
 



Step 3 – Test 7-Zip

Create the folder below, place any .zip file inside, and test Open archive and Extract Files from the 7-Zip context menu.
















Figure 3: To extract 7 zip files inside APK_Practical.





Step 4 – Download DIVA and create folder structure

Figure 4: To download DIVA tool.
 



Step 5 – Calculate SHA-256 hash before extraction

Open Command Prompt directly in the 01_Original folder (type cmd in the Explorer address	bar)	and	run:	D:\CF\APK	Practical\01_Original\diva-beta>	dir
*.apkD:\CF\APK	Practical\01_Original\diva-beta>	certutil	-hashfile	diva-beta.apk SHA256
















Figure 5: To check file inside apk folder.


Figure 5.1: To generate hash value.
 



Step 6 – Make a working copy

•	Copy the original diva-beta.apk into 02_Working_Copy.

Figure 6: To copy diva file inside working folder.

Step 7 – Open the APK with 7-Zip

Open diva-beta_working.apk (Next decode command perform so decode the apk file)

Figure 7: To open apk with 7-zip.
 



Step 8 – Decode the APK (static analysis)

Figure 8: To decode of AndroidManifest.xml



Step 9 – Record manifest information

Field	Value
Package	jakhar.aseem.diva
Version Name	6.0-2166767
Version Code	23
uses-permission	Android:name=”android.permission.WRITE_EXTERNAL_STORAGE”, Android:name=”android.permission.READ_EXTERNAL_STORAGE”, Android:name=”android.permission.INTENT”
android: name	jakhar.aseem.divaLogActivity, jakhar.aseem.diva.HardcodeActivity,
jakhar.aseem.diva.SQLInjectionActivity, etc
 
Step 10 – Search DIVA for login information

Figure 10: To search Diva Info.

Step 11 – Identify SQLite usage

Figure 11: To identity sql usage.

5.	Conclusion

Static analysis of the DIVA APK highlights essential mobile forensic capabilities.

Evidence Integrity: SHA-256 hashing and working copies preserved the original evidence. Effective Decompilation: Apktool converted binary resources and bytecode into readable XML and Smali code. Vulnerability Detection: Pattern searching quickly exposed hardcoded credentials and unencrypted SQLite database operations.
 
PRACTICAL NO. 13
Title: iOS Forensic Artifact Recovery

1.	Aim
To recover and examine important iOS forensic artefacts from a sample iPhone forensic image.

2.	Procedure
Download	link	for	iOS	file: https://drive.google.com/drive/folders/1Ym8KJZkDmWcyjmnB1iKqVIrTLxy1cYf9
1.	Create a working folder for the exercise, for example D:\Academic_2026\Jul-Dec-2026\CF\Tools\iOS_Practical,	containing	three	sub-folders: 01_Original,
02_Working_Copy, 03_Results.
2.	Download a sample iOS forensic training image — the NIST CFReDS 2020 iOS – Magnet CTF dataset is a suitable teaching option — and save it inside 01_Original.
3.	Now, copy the original ZIP to 02_Working_Copy using CMD.
4.	Now, using 7-Zip extract the file “iOS_Filesystem-001”:
Open cmd (follow this path):
D:\Academic_2026\Jul-Dec-2026\CF\Tools\iOS_Practical>
Extract the working ZIP (follow this path then one by one cmd run):
•	cd /d "D:\Academic_2026\Jul-Dec-2026\CF\Tools\iOS_Practical\02_Working_Copy"
•	dir
(Following path : D:\Academic_2026\Jul-Dec-2026\CF\Tools\iOS_Practical\02_Working_Copy>)
•	"C:\Program Files\WinRAR\WinRAR.exe" x "iOS_Filesystem-001.zip" "iOS_Filesystem-001\"
/s – Subdirectories /b - Bare format (Displays only the full file/folder paths)
•	dir /s /b "iOS_Filesystem-001" > "..\03_Results\iOS_File_Inventory.txt"
/s - Search subdirectories, /i - Ignore case, /n - Line number, /c:"text" - Search for exact string
 
•	findstr /s /i /n /c:"Manifest.db" /c:"Info.plist" /c:"HomeDomain"
/c:"MediaDomain" "iOS_Filesystem-001\*" > "..\03_Results\Important_iOS_Artifacts.txt"
Save the sensitive information file:
(Following path : D:\Academic_2026\Jul-Dec-2026\CF\Tools\iOS_Practical\ >)
•	dir /s /b *.plist *.db *.sqlite *.json *.xml *.txt > "03_Results\iOS_Artifact_File_List.txt" && type "03_Results\iOS_Artifact_File_List.txt"
 
Practical 14
Title: - Cloud Account Artifact Investigation

1.	Aim
To identify and document cloud-account-related artefacts stored in a web browser. Tools Required
●	Google Chrome
●	Windows File Explorer
●	Notepad
●	Command Prompt
No SQLite or other browser database examination is required for this practical.

2.	Objectives
•	Trace Cloud Access: Identify and verify browser history entries for Google Drive and Gmail.
•	Build Timeline: Correlate history timestamps with system time to establish an exact sequence of activity.
•	Log File Transfers: Extract download records to prove file movement from the cloud to the local drive.
•	Maintain Integrity: Capture screenshots of evidence and generate SHA-256 checksums using certutil.
•	Document	Findings:	Compile	all	timestamps,	sources,	and	hashes	into Cloud_Forensics_Report.txt.
3.	Theory
Web browsers act as the primary local gateway to cloud platforms (like Google Workspace and Microsoft 365), leaving critical forensic traces on the host machine. Investigating these client-side artefacts involves four core areas:
•	Browser History: URL paths, page titles, and timestamps prove access to specific cloud accounts, files, and emails without needing cloud-provider server logs.
•	Download Metadata: Download records track file transfers from the cloud, detailing source URLs, destination paths, timestamps, and potential data exfiltration.
•	Contextual Traces: Autofill entries, cache, and session data link the local Windows profile directly to specific remote user identities.
 
•	Evidence Integrity: Generating cryptographic hashes (such as SHA-256) for all captured logs and screenshots ensures the evidence is tamper-evident and forensically sound.

 
4.	Procedure
1)	Folder structure First create this:
D:\Cyber_Forensics\Cloud_Forensics
│
├── Evidence
├── Results
└── Screenshots
We will retrieve/document:
1.	Google Drive access
2.	Gmail access
3.	Chrome History — date/time
4.	Download information
2)	Generate Google Drive Test Evidence https://drive.google.com
 














5.	Chrome site-related information
6.	Screenshots
7.	SHA-256 hashes
8.	Final report
 
 

Figure 1: To open google chrome.
 
Open Gmail

Figure 2 : To open Gmail.
3)	Find Google Drive in chrome history Record the information
Google Drive
Website: drive.google.com Date: 10/06/2026
Time: 12:05 PM


Screenshot: 01_GoogleDrive.png

Figure 3 : To open google drive.
 
Website: gmail.com Date: 10/06/2026 Time: 12:06 PM
Screenshot: 02_Gmail.png

Figure 4 : To open gmail ans save gmail.jpg.

4)	Important forensic point
Source → Browser History → Website → Date/Time → Screenshot For example:
Google Drive
↓
Chrome History
↓
drive.google.com
↓
Date + Time
↓ 01_GoogleDrive.png &
Gmail
↓
Chrome History
↓
 
mail.google.com
↓
Date + Time
↓
02_Gmail.png


5)	Open Chrome Downloads Ctrl + J
Look at the Downloads page


Figure 5 : To show download page.

Downloads test_document.pdf From: drive.google.com
Downloaded: Today, 11:05 AM Download Evidence
Filename: MY_INTERVIEW_SCRIPT.docx Source: drive.google.com
Date: 10/06/2026 Time: 12:13 PM
For Example,
Filename: Test_Cloud_File.pdf
 
Then one by one screenshot generates the SHA256 Open the file path:
D:\ CF\Tools\Cloud_Forensics\Screenshots> Then run cmd:
certutil -hashfile s1-Drive.png SHA256


Figure 6 : To generate hashfile of drive.jpg
Then store in result folder

Figure 7 : To store result hash file in word file.

Prepare Cloud_Forensics_Report.txt recording: browser used; cloud services examined (Google Drive, Gmail); browser-history findings; download evidence; the screenshot filenames; the SHA-256 hash of each screenshot; and a conclusion that browser history and download artefacts can provide evidence of access to cloud services.
 


5.	Conclusion
The investigation successfully proved that client-side web browser records serve as reliable digital evidence of remote cloud activity. By analyzing Google Chrome's browsing history and download managers, access to Google Drive (drive.google.com) and Gmail (mail.google.com) was corroborated alongside exact temporal markers and file transfer records. Furthermore, calculating SHA-256 hashes for all captured visual artefacts ensured cryptographic immutability, establishing that local browser artefacts provide solid evidentiary proof of cloud service interaction even without accessing third-party cloud server logs.
 
Practical 15
Title: - Email Header Analysis and Spoofing Detection

1.	Aim
To examine an email header and identify important information such as sender, receiver, date, mail servers, and possible spoofing indicators.
2.	Objectives

•	Understand the internal structure, routing path, and key fields of an email header.
•	Extract and verify critical delivery metadata including Message-ID, timestamps, and mail server hops (Received and X-Received fields).
•	Analyze email authentication protocols: SPF, DKIM, and DMARC to evaluate message authenticity and detect potential email spoofing or tampering.
•	Formulate a structured digital forensics report documenting evidence, observations, and analytical conclusions.
3.	Theory
An email header is the hidden technical metadata of an email that tracks sender and recipient details, timestamps, routing hops, and cryptographic authentication records.
While basic visible fields (like From and Subject) can be easily forged or spoofed, the underlying transport headers—especially Received: entries and authentication protocols like SPF, DKIM, and DMARC—provide an immutable, auditable chain of custody to prove the email's true origin.
4.	Procedure :
 


Part A — Obtaining an Email Header
1.	Open https://mail.google.com and open one of your own received emails (any email you received is sufficient for this practical).
Figure 1: To open any receive mail.



2.	Click the three-dot menu (⋮) near the Reply button and select Show original. This opens a page containing the full technical header information.

Figure 2: To show header information.
 
Part B — Identifying Header Information
Record the following fields from the header:

Header Field	Observation
From	noreply@linkedin.com

To	Krunalprajapati1545@gmail.com

Date	22-10-2026
Subject	Jio IPO: Today Everyone Wants Funding. Jio
Reminds Us to Build First.
Message-ID	<1138613524.965496.1792672977483@lva2-
app67333.prod.linkedin.com>
Received	
Part C — Checking Authentication (SPF, DKIM, DMARC)
This section is the most useful for spoofing detection. On the Show original page, look for:
●	SPF (Sender Policy Framework) — checks which mail servers are allowed to send email for a domain.
●	DKIM (DomainKeys Identified Mail) — uses a digital signature to verify the email was authorized and not altered.
●	DMARC (Domain-based Message Authentication, Reporting, and Conformance) — uses the SPF/DKIM results to help detect spoofed emails and tells the receiving server what to do with messages that fail.

Figure 3: Each of SPF, DKIM and DMARC will show as either PASS or FAIL.
 
Note: - PASS means the relevant authentication check succeeded; FAIL means the check did not pass and deserves further investigation. Important: a single failed check does not by itself prove an email is malicious or spoofed — report the technical result rather than declaring the email fraudulent.
Part D — Examining the Received Headers
Locate every line beginning with Received: and record what each represents:

Header	Meaning
Received:	A mail server recorded receiving/processing the message
X-Received:	Additional Google-internal receiving/processing information
by 2002:...	Google server address/identifier
with SMTP	SMTP was used for mail transfer
Timestamp on the line	Time at which that processing occurred
The Received: line is the standard header to cite when documenting a mail-server hop, but an address such as 2002: a05:6371:62d2:10b0:8a3:54d5:cc5b is Google infrastructure, not necessarily the sender's own computer. The X-Received line is also Google-generated and can be cited as supporting evidence.
Part E — Taking Evidence Screenshots
Take a screenshot showing the From, To, Message-ID, SPF, DKIM, DMARC and Received fields, and save it as Email_Header_Evidence.png.















Figure 4: To showing header evidence in text file.
 
Part F — Preparing the Report
Create Email_Forensics_Report.txt
Figure 5: To create txt file and store all details.

5.	Conclusion

Email header analysis provides vital forensic evidence regarding a message's actual origin, server routing path, and transmission integrity. The simultaneous PASS results across SPF, DKIM, and DMARC verify that the sending IP was fully authorized, the content was not altered in transit, and the domain alignment holds true. Consequently, the examined email is confirmed to be authentic, tamper-free, and legitimate, with no indicators of email spoofing or unauthorized relaying.
 
PRACTICAL NO. 16
Title: AI-Assisted Log Triage Using Machine Learning
1.	Aim
To identify unusual events and security anomalies in a forensic log dataset using the Isolation Forest machine-learning algorithm.
2.	Objectives
After completing this practical, we will be able to:
•	Understand the role of machine learning in digital forensic log triage and threat analysis.
•	Comprehend the unsupervised anomaly detection methodology implemented by Isolation Forest.
•	Ingest, preprocess, and structure forensic authentication logs into feature matrices.
•	Configure contamination thresholds and train an Isolation Forest model using scikit-learn.
•	Differentiate, filter, and isolate suspicious anomalous login activities from normal user activity for incident response reporting.
3.	Theory

3.1	AI-Assisted Log Triage in Digital Forensics
Digital forensic investigations routinely encounter massive volumes of operating system, network, and application authentication logs. In enterprise incidents, manual inspection of millions of login events is practically infeasible. AI-assisted triage leverages unsupervised machine learning to automate the initial analysis of high-volume log streams, rapidly filtering benign baseline activity and flagging high-risk anomalies for human forensic examiners to scrutinize.
3.2	What is Isolation Forest?
Isolation Forest is an unsupervised tree-based machine learning algorithm specifically designed for anomaly detection. Unlike traditional density or distance estimation algorithms, Isolation Forest operates on the core principle that anomalies are 'few and different'. The algorithm recursively isolates data points by randomly selecting a feature and randomly choosing a split value between the minimum and maximum values of that feature. Because anomalies deviate significantly from normal clusters, they require fewer random splits to isolate, resulting in substantially shorter path lengths in the ensemble trees.
 
3.3	Feature Selection for Forensic Authentication Logs
In forensic login anomaly detection, specific behavioural features are extracted from authentication records:
•	Login Hour: The time of day (0 to 23 hours) when the session was initiated. Legitimate users typically adhere to standard working hours, whereas unauthorized intruders frequently access systems during off-hours (e.g., 2:00 AM).
•	Failed Attempts: The number of unsuccessful password submissions preceding authentication. A surge in failed attempts indicates brute-force attacks, password spraying, or credential compromise.
•	Login Frequency: The aggregate count of login requests within a specified monitoring period. Abnormally high frequency values reflect automated scripts or unauthorized scraping.
3.4	Contamination Factor and Decision Thresholds
The Isolation Forest model incorporates a contamination parameter (e.g., contamination=0.30) that defines the expected proportion of anomalous observations in the training dataset. The algorithm outputs a decision prediction for each sample: a score of +1 represents normal system activity, while -1 denotes an outlier anomaly deserving immediate forensic triage.
4.	Procedure
Step 1: Create and Ingest the Forensic Login Log Dataset
Launch Google Colab. Import the google.colab.files module and pandas library. Ingest the forensic authentication log dataset (login_log_dataset.csv) using files.upload(). Load the dataset into a pandas DataFrame and display the initial 10 records using df.head(10) to inspect the core attributes: User, Login_Hour, Failed_Attempts, and Login_Frequency.
from google.colab import files
# Upload the CSV file from your computer uploaded = files.upload()

import pandas as pd
# Read the CSV dataset
df = pd.read_csv("login_log_dataset.csv") # Display the dataset
df.head(10)
 



 
Fig 1. Uploading login log dataset (login_log_dataset.csv) and previewing records in Google Colab
Step 2: Apply Isolation Forest for Anomaly Detection
Import IsolationForest from sklearn.ensemble. Extract the numerical feature columns (Login_Hour, Failed_Attempts, Login_Frequency) into feature matrix X. Instantiate the IsolationForest model with contamination=0.30 (indicating approximately 30% anticipated unusual events) and random_state=42 for repeatable results. Fit the model and compute anomaly predictions. Map the machine learning output (-1 to 'Anomaly' and 1 to 'Normal') into a new column 'Status' and print the evaluated dataset.
# Apply Isolation Forest # Import Isolation Forest
from sklearn.ensemble import IsolationForest
# Select the features used for anomaly detection features = [
"Login_Hour", "Failed_Attempts", "Login_Frequency"
]

# Create the input data for the ML model X = df[features]

# Create the Isolation Forest model
# contamination=0.30 -> approximately 30% of observations are expected to be unusual.
 
# random_state=42 -> gives repeatable results. model = IsolationForest(
contamination=0.30, random_state=42
)

# Train the model and predict anomalies df["Prediction"] = model.fit_predict(X)

# Convert ML output into meaningful labels # -1 means anomaly
# 1 means normal

df["Status"] = df["Prediction"].map({ 1: "Normal",
-1: "Anomaly"
})

# Display the result
print("Login Anomaly Detection Results") print("	")
print(df[ [
"User", "Login_Hour", "Failed_Attempts", "Login_Frequency", "Status"
]
])


Fig 2. Training Isolation Forest model and displaying login anomaly detection results
 



Step 3: Filter and Display Suspicious Login Anomalies
Filter the evaluated DataFrame to isolate all records labeled as 'Anomaly'. Display the suspicious login events to assist forensic investigators in triaging potential attacks. Review the output: User8 (02:00 AM, 12 failed attempts, frequency 25), User9 (03:00 AM, 8 failed attempts, frequency 18), and User10 (01:00 AM, 15 failed attempts, frequency 30) exhibit off-hours activity, elevated failed authentication attempts, and abnormal frequencies, marking them as high-priority security anomalies.
# Display Only Suspicious Login Events # Display only anomalous login events
anomalies = df[df["Status"] == "Anomaly"] print("Suspicious Login Events")
print("	")
print(anomalies[ [
"User", "Login_Hour", "Failed_Attempts", "Login_Frequency", "Status"
]
])


Fig 3. Displaying filtered anomalous login events for forensic triage and analysis
 



Step 4: Filter and Display Baseline Normal Login Events
Filter the DataFrame to isolate all records labeled as 'Normal'. Print the normal login events subset to verify baseline legitimate user behaviour. Confirm that legitimate users (User1 through User7) authenticate during standard daytime business hours (09:00 AM to 04:00 PM) with 1 or 2 failed attempts and standard frequency counts (2 to 4).
import pandas as pd
from sklearn.ensemble import IsolationForest

# Display only Normal login events Normal = df[df["Status"] == "Normal"] print("Normal Login Events")
print("	")
print(Normal[ [
"User", "Login_Hour", "Failed_Attempts", "Login_Frequency", "Status"
]
])


Fig 4. Displaying filtered baseline normal login events
 


5.	Conclusion
In this practical, we implemented AI-assisted digital forensic log triage using the Isolation Forest machine-learning algorithm in Python within Google Colab. By modeling forensic authentication logs with critical behavioral features (Login_Hour, Failed_Attempts, and Login_Frequency), we trained an unsupervised Isolation Forest model (contamination=0.30, random_state=42) to isolate anomalous behavioral patterns from normative baselines. The model successfully classified User1 through User7 as normal enterprise activities while flagging User8, User9, and User10 as critical security anomalies characterized by early morning logins (1 AM to 3 AM), elevated failed attempts (8 to 15), and abnormal frequencies (18 to 30). This experiment demonstrated how machine learning accelerates forensic log triage, enabling rapid detection of credential attacks, brute-force attempts, and unauthorized account access.
 
PRACTICAL NO. 17
Title: Basic Media Forensics
1.	Aim
To perform basic media forensics by verifying digital evidence integrity and computing the cryptographic SHA-256 hash of digital multimedia files.
2.	Objectives
After completing this practical, we will be able to:
•	Understand the core principles of digital media forensics and chain of custody preservation.
•	Utilize Python's hashlib library to compute cryptographic hash values of media files (images, audio, video).
•	Ensure evidentiary integrity by reading multimedia files in binary mode without altering the original bitstream.
•	Document and record cryptographic SHA-256 hashes for forensic reporting and judicial non-repudiation.
3.	Theory
3.1	Fundamentals of Digital Media Forensics
Digital media forensics is the scientific discipline dedicated to identifying, acquiring, authenticating, and analyzing digital images, audio recordings, and video files in legal, regulatory, and corporate investigations. Because digital media can be altered, re-encoded, or manipulated using modern graphic editing software and AI generation tools, the primary obligation of a forensic investigator is to verify that acquired media is authentic, untampered, and preserved in its pristine state.
3.2	Chain of Custody and Cryptographic Hashing
To admit digital media evidence in judicial proceedings, investigators must establish an unbroken Chain of Custody. Cryptographic hashing is the universal standard for evidence verification. An algorithm processes the raw binary bitstream of a file and computes a fixed-length hexadecimal hash value (a digital fingerprint). If even a single byte of an image or video is altered, the resulting hash changes completely (known as the avalanche effect). Calculating hashes upon initial acquisition establishes a verifiable baseline against which all subsequent copies can be authenticated.
 
3.3	The SHA-256 Cryptographic Algorithm
SHA-256 (Secure Hash Algorithm 256-bit) is a cryptographic hash function established by the National Institute of Standards and Technology (NIST) as part of the SHA-2 family. It generates a 256-bit (64-character hexadecimal) message digest. Unlike older hashing algorithms like MD5 or SHA-1 which are vulnerable to collision attacks, SHA-256 provides robust collision resistance and is widely mandated for digital forensics, judicial evidence preservation, and integrity auditing.
4.	Procedure
Step 1: Upload Media Evidence and Ingest Target File
Open Google Colab. Import hashlib and files from google.colab. Execute files.upload() to open the file selection dialog. Browse and select the target multimedia evidence file (Rock Lee.jpg) from local storage for forensic examination.

Fig 1. Selecting digital media evidence file (images.jpg) from workstation storage

Step 2: Calculate Cryptographic SHA-256 Hash of Acquired Media
Extract the uploaded filename using next(iter(uploaded)). Open the evidence file in binary read mode ('rb') to ensure the underlying byte stream is read without modification. Compute the SHA-256 digest using hashlib.sha256(f.read()).hexdigest(). Print the file name, the full 64-character SHA-256 hash value, and confirm successful media examination.
 
import hashlib
from google.colab import files

# Upload an image, video, or audio file uploaded = files.upload()
filename = next(iter(uploaded))

# Calculate SHA-256 hash with open(filename, "rb") as f:
file_hash = hashlib.sha256(f.read()).hexdigest()

print("File Name:", filename) print("SHA-256 Hash:", file_hash)
print("Media file examined successfully.")

Fig 2. Cryptographic SHA-256 hash generated for the acquired media evidence (images.jpg)

5.	Conclusion
In this practical, we performed basic digital media forensics by calculating the cryptographic SHA-256 hash of an acquired image file (Rock Lee.jpg) in Python using the hashlib library. Reading the file in binary mode ('rb') ensured that evidence streams remained intact without alteration.	The	computed	SHA-256	hash (a925430b119d654920e78d2e89746cc7236c37e75fc1a8f7a66e41ddeb49b07d) provides a deterministic, collision-resistant digital fingerprint establishing baseline integrity. This foundational step guarantees chain of custody preservation and evidentiary non-repudiation in digital media forensic examinations.
 
PRACTICAL NO. 18
Title: Error Level Analysis (ELA)
1.	Aim
To detect digital image tampering, splicing, and compression anomalies using Error Level Analysis (ELA).
2.	Objectives
After completing this practical, we will be able to:
•	Understand the mathematical concepts of lossy JPEG compression and quantization error levels.
•	Implement Error Level Analysis (ELA) in Python using the Pillow (PIL) and Matplotlib libraries.
•	Re-save digital images at a uniform compression quality (90%) and compute pixel-level absolute difference maps.
•	Enhance and visualize compression gradients to expose localized digital manipulation and splicing.
•	Construct comparative side-by-side forensic plots of original and ELA processed images.
3.	Theory
3.1	JPEG Compression and Forensic Artifacts
The JPEG format is a lossy image compression standard that converts spatial domain pixels into frequency domain representations using the Discrete Cosine Transform (DCT) across 8x8 pixel blocks. During compression, high-frequency components that are less perceptible to the human eye are discarded through quantization. Each time a JPEG image is saved, additional compression loss occurs until the image reaches an error level equilibrium.
3.2	Principles of Error Level Analysis (ELA)
Error Level Analysis (ELA) was developed to identify digital image forgery, splicing, and composite modifications. When an image is modified (for example, pasting a digital element from another picture or using a brush tool), the pasted region will either have undergone a different number of compressions or have been saved with different quantization tables than the surrounding image. Consequently, when the entire composite image is re-saved at a known
 
standard quality (such as 90%), modified regions will compress at a different rate compared to untouched areas.
3.3	ELA Algorithmic Workflow
1.	The suspect image is converted to standard RGB color space.
2.	The image is re-saved to disk at a predefined uniform quality level (e.g., quality=90).
3.	The absolute difference between each pixel in the original image and the re-saved image is computed using ImageChops.difference().
4.	Because raw compression error differences are subtle and dark, brightness scaling is applied (e.g., ImageEnhance.Brightness(ela).enhance(10)) to amplify subtle differences into high-contrast visible gradients.
5.	In the resulting ELA image, uniform textures should exhibit consistent noise levels. Discrepancies, sharp boundaries, or unusually bright/dark localized regions indicate potential digital tampering, splicing, or deepfake manipulation.
4.	Procedure

Step 1: Generate Enhanced Error Level Analysis (ELA) Image
Open Google Colab. Import Image, ImageChops, and ImageEnhance from PIL alongside files from google.colab. Upload the target JPEG image (Rock Lee.jpg) and convert it to RGB mode. Re-save the image to disk as resaved.jpg at quality=90. Reload the re-saved file and compute the absolute difference between the original and re-saved images using ImageChops.difference(img, resaved). Apply brightness enhancement by a factor of 10 using ImageEnhance.Brightness(ela).enhance(10) and display the resulting ELA image.
# Error Level Analysis (ELA)
from PIL import Image, ImageChops, ImageEnhance from google.colab import files

uploaded = files.upload() filename = next(iter(uploaded))

img = Image.open(filename).convert("RGB") img.save("resaved.jpg", quality=90)

resaved = Image.open("resaved.jpg")
ela = ImageChops.difference(img, resaved)
ela = ImageEnhance.Brightness(ela).enhance(10)
 
# Display ELA result display(ela)
Fig 1. Enhanced Error Level Analysis (ELA) output displaying compression difference artifacts


Step 2: Generate Side-by-Side Comparative Visualization (Original vs. ELA Result)
Import matplotlib.pyplot alongside the Pillow image processing modules. Upload the target image and execute the ELA compression difference and brightness enhancement steps. Construct a two-column subplot (figsize=(10, 4)) using matplotlib. Render the original image in subplot 1 and the enhanced ELA difference map in subplot 2 with axes disabled (plt.axis('off')). Display both images side by side to facilitate comparative forensic analysis of image compression consistency.
from google.colab import files
from PIL import Image, ImageChops, ImageEnhance import matplotlib.pyplot as plt

uploaded = files.upload() filename = next(iter(uploaded))

img = Image.open(filename).convert("RGB") img.save("resaved.jpg", quality=90)

resaved = Image.open("resaved.jpg").convert("RGB") ela = ImageChops.difference(img, resaved)
 
ela = ImageEnhance.Brightness(ela).enhance(10)

plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1) plt.imshow(img) plt.title("Original Image") plt.axis("off") plt.subplot(1, 2, 2) plt.imshow(ela) plt.title("ELA Result") plt.axis("off")
plt.show()


Fig 2. Comparative side-by-side forensic visualization of Original Image and ELA Result

5.	Conclusion
In this practical, we implemented Error Level Analysis (ELA) in Python using the Pillow and Matplotlib libraries to detect compression artifacts and image manipulation. By re-saving the evidence image (Rock Lee.jpg) at 90% JPEG quality, computing pixel-level differences, and amplifying error brightness by 10x, we revealed the underlying compression error levels. The resulting side-by-side visualization demonstrated how uniform textures exhibit consistent noise distribution, whereas manipulated or spliced elements would deviate significantly in error intensity. This practical highlights ELA as an essential, non-destructive optical forensic tool for identifying altered digital media and potential deepfakes.
 
PRACTICAL NO. 19
Title: Simple ML-Based Deepfake Detection Concept
1.	Aim
To demonstrate the fundamental concept of machine-learning-based deepfake and media manipulation detection using a Decision Tree Classifier.
2.	Objectives
After completing this practical, we will be able to:
•	Understand the principles of supervised machine learning for deepfake and synthetic media detection.
•	Identify common forensic feature indicators of manipulated media (facial and lighting inconsistencies).
•	Construct and train a Decision Tree Classifier using scikit-learn.
•	Evaluate suspect media samples based on multi-feature vectors to determine authenticity.
3.	Theory
3.1	The Deepfake Challenge in Digital Forensics
Deepfakes represent synthetic media generated using deep generative neural networks—such as Generative Adversarial Networks (GANs) and diffusion models. These models can realistically replace human faces, manipulate expressions, and synthesize deceptive audiovisual content. In judicial and forensic contexts, distinguishing authentic recordings from AI-generated deepfakes is paramount to maintaining evidentiary trustworthiness.
3.2	Feature-Based Detection Concept
While state-of-the-art deepfakes appear convincing to casual observers, automated synthesis algorithms frequently introduce subtle forensic inconsistencies:
•	Facial Inconsistency: Irregularities across facial landmarks, unnatural eye blinking rates, asymmetric pupil reflections, boundary warping around jawlines, or textural blending artifacts.
•	Lighting Inconsistency: Mismatches between primary illumination vectors on the face compared to ambient shadows and surrounding scene lighting geometry.
Forensic feature extraction pipelines quantify these physical anomalies into numerical feature representations (e.g., binary indicators where 0 represents natural consistency and 1 represents detected inconsistency).
3.3	Decision Tree Classifier for Forensic Evaluation
A Decision Tree is a supervised machine learning algorithm that splits data based on feature thresholds to form an interpretable hierarchical tree structure. In forensic media evaluation, the model evaluates input features against learned rules: if both facial inconsistency and lighting
 
inconsistency are detected simultaneously ([1, 1]), the tree traverses to an anomalous leaf node, classifying the sample as 'Potentially Manipulated' rather than 'Classified as Real'.
4.	Procedure
Step 1: Train Decision Tree Classifier and Perform Manipulation Inference
Open Google Colab. Import the DecisionTreeClassifier module from sklearn.tree. Construct a synthetic training dataset X representing feature pairs [Facial Inconsistency, Lighting Inconsistency] and corresponding target labels y (where 0 denotes Real and 1 denotes Potentially Manipulated). Initialize the DecisionTreeClassifier with random_state=42 and fit the model to the training dataset. Supply a suspect test observation [[1, 1]] containing both facial and lighting anomalies to model.predict(). Evaluate the predicted label and output the classification verdict.
from sklearn.tree import DecisionTreeClassifier X = [[0, 0], [0, 1], [1, 0], [1, 1], [0, 0], [1, 1]]
y = [0, 0, 0, 1, 0, 1]

model = DecisionTreeClassifier(random_state=42) model.fit(X, y)

prediction = model.predict([[1, 1]]) if prediction[0] == 1:
print("Potentially Manipulated") else:
print("Classified as Real")


Fig 1. Decision Tree model execution and deepfake manipulation classification output
 
5.	Conclusion
In this practical, we demonstrated the fundamental mechanics of machine-learning-based deepfake detection using a supervised Decision Tree Classifier in Python with scikit-learn. By modeling evidentiary features (facial inconsistency and lighting inconsistency) across authentic (0) and manipulated (1) media samples, the decision tree learned classification decision boundaries. When evaluated against a suspect sample exhibiting dual anomalies ([[1, 1]]), the classifier correctly identified the pattern and returned 'Potentially Manipulated'. This practical illustrates how automated machine learning models assist forensic examiners in triaging synthetic and manipulated media evidence.
 
PRACTICAL NO. 20
Title: Simple Digital Forensic Timeline
1.	Aim
To construct and reconstruct a chronological digital forensic timeline from disparate system activity timestamps using Python and Pandas.
2.	Objectives
After completing this practical, we will be able to:
•	Understand the critical role of timeline analysis in digital forensics and incident response
(DFIR).
•	Consolidate multi-source system timestamps (authentication, file access, data transfer).
•	Utilize the Python Pandas library to structure, sort, and format chronological forensic event
streams.
•	Reconstruct the sequential narrative of an incident to establish attacker activity and data
exfiltration paths.

3.	Theory
3.1	Timeline Analysis in Incident Response
Timeline reconstruction is a cornerstone methodology in digital forensic examinations. In complex security incidents—such as data breaches, insider threats, and ransomware infections—evidence is scattered across diverse, disjointed logs (e.g., Windows Event Logs, NTFS file system metadata, firewall logs, application records). Individual logs examined in isolation fail to provide full context. Constructing a unified chronological timeline allows investigators to establish a coherent, step-by-step narrative of events before, during, and after a security compromise.
3.2	Resolving Event Sequencing Challenges
In a real-world investigation, evidence logs are collected asynchronously and may be out of order due to differing logging mechanisms. By standardizing timestamp representations and aggregating actions (such as User Login, File Access, File Copying, and Network Upload), investigators can uncover critical attack phases:
1.	Initial Access / Authentication: The suspect logs onto the system.
2.	Discovery and File Access: The suspect browses sensitive local directories.
 
3.	Collection and Staging: Target files are copied to local staging areas.
4.	Exfiltration: The staged files are transferred across the network to external destinations.
3.3	Automated Sorting with Pandas
The Python Pandas library provides high-performance data structures (DataFrames) capable of parsing and sorting structured temporal data. Using df.sort_values('Time'), chronological order is re-established regardless of the initial logging sequence, providing an unambiguous timeline for formal forensic reporting.
4.	Procedure
Step 1: Construct and Sort Forensic Event Data into Chronological Order
Open Google Colab. Import the pandas library as pd. Create a dictionary containing out-of-order event timestamps ('09:25', '09:10', '09:30', '09:20') and corresponding recorded system actions ('Files Copied', 'User Login', 'Network Upload', 'File Access'). Ingest the dictionary into a pandas DataFrame. Execute df.sort_values('Time') to re-order all records chronologically. Display the sorted forensic timeline using print(df.to_string(index=False)).

import pandas as pd data = {
"Time": ["09:25", "09:10", "09:30", "09:20"],
"Event": [
"Files Copied", "User Login", "Network Upload", "File Access"
]}
Fig 1. Chronologically sorted digital forensic timeline output
 
5.	Conclusion
In this practical, we constructed and analyzed a digital forensic timeline using Python and the Pandas library. Beginning with unsorted, multi-source system log entries, we structured the forensic data into a DataFrame and applied chronological sorting. The reconstructed timeline clearly exposed the investigative sequence: User Login (09:10), followed by File Access (09:20), Files Copied (09:25), and finally Network Upload (09:30). This exercise demonstrated the vital role of temporal reconstruction in transforming disjointed artifacts into an actionable, legally defensible forensic narrative of unauthorized activity and data exfiltration.
