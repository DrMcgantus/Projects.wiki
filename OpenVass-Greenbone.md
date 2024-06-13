Equipment: Standard Laptop 
Software: Oracle VM VirtualBox with Kali Linux

Process: After downloading Kali and starting it up, under terminal I ran :sudo apt-get update && install. 
:sudo apt install gvm     initial download 

:sudo gvm-check-setup     will check version and give breakdown for scanners and permissions

Issues that I into is that once those commands have been ran it is better to run feed update before launching rather than after.
:sudo gvm-feed-update     updates the current feed-status, NVTs, SCAP, CERTs
:sudo gvm-setup           DURING THIS STEP NOTE THE ADMIN USERNAME AND PASSWORD!!!!! if missed you can change them but its more steps.

Then finally 
:sudo gvm-start

-------------------------------------------------------------------------------------------------------------------------------

In terminal launch Greenbone with 
:sudo gvm-start           it will launch in whatever browser is set as default mine, firefox

once prompted input the username and password (usually Admin/given_Password)

-------------------------------------------------------------------------------------------------------------------------------
###Things to check when greenbone is launched - 
###Tabs will be displayed and under the Administration tab look for Feed Status make sure all them have a current status, this should update every 24hrs but sometimes it doesn't.
###To simplify my tasks I categorized them by location and built a preset scan for them under Configurations Tab.
Targets - will allow you to create a location using IP 
Scan Configs - allows you to create specific target scans depending on ports 
Schedules - every quarter was created for auto scans of systems
Scanners - show what scans will take place and locations

##YOU DONT HAVE TO PRESET ALL OF THOSE I JUST DID FOR EASE OF ACCESS!!!!

###Scans tab has the same basic rules with either inputting the specific task created under Configurations or you can simply create one by IP.
###For my uses I simply set the new name for the task and then selected the premade task created under Configuration. I made no other changes to the task and when ready, simply press start on the right of the task labeled.

I currently have 17 tasks premade with a variety of scans for specific ports that I can choose from. example - Location with IP ###.###.###.### will have scans made for port 80 and another task will have scans for known vulnerabilities. Once again please customize the rules for what information you are looking for. After pressing start monitor the scan so no issues arise, it will take some time depending on how many IPs are associated. 

The scans finish and will allow you further breakdown of Vulns on the system expand on those as needed.


 


