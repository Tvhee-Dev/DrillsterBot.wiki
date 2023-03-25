### **This version is not supported anymore!**
This manual is based on Edge, so some steps could be different if you use Chrome.

This version will not get updates anymore, so updating is unnecessary.
Consider using [V2](https://github.com/Tvhee-Dev/DrillsterBot/wiki/DrillsterBot-V2).

[Download](#download) or [Manual](#manual)

# Download
This manual describes how to install this Chromium-based extension on your computer.

## Installation
1. Download [here](https://github.com/Tvhee-Dev/DrillsterBot/archive/refs/tags/v1.0.0.zip).

2. Save the ZIP file in a secure place on your PC.

![image](https://user-images.githubusercontent.com/74914328/224574496-804ac7a6-f01f-4d7e-b42b-10f9d12e6082.png)

3. After downloading, extract the ZIP file.

![image](https://user-images.githubusercontent.com/74914328/224574636-defaaf3b-66e8-4930-9df8-27acb48a3cd7.png)

![image](https://user-images.githubusercontent.com/74914328/224574683-52675f37-13ae-455e-bc22-8fe0d7ec9ddf.png)

4. Drag the extracted files to the original location. Then you can remove the ZIP file.

![image](https://user-images.githubusercontent.com/74914328/224574793-6ef75163-3438-4520-9942-cd7fa621dfd0.png)

5. Open your browser and go to the page "extensions" (puzzle piece).

![image](https://user-images.githubusercontent.com/74914328/224575010-8e0e65a3-8538-4483-8918-743c909c3da7.png)

6. Enable "Developer mode" and click on "Load unpacked extension".

![image](https://user-images.githubusercontent.com/74914328/224575107-50fc4e4f-7571-4663-ab56-2b3f8ae47436.png)

7. Browse to the folder with the extension, BUT DO NOT OPEN THIS FOLDER. Then click on "Select Folder". Now the extension should be available in the list.

![image](https://user-images.githubusercontent.com/74914328/224576409-bea84757-85bf-49a9-8a8d-22513f176595.png)

8. To make the extension visible, click again on "extensions" (puzzle piece). Then click on "pin" (Edge: eye, Chrome: Pin).

![image](https://user-images.githubusercontent.com/74914328/224575446-e05565f9-4b06-4a5f-903e-67dc7220f8b0.png)

## Notes
- Make sure you never remove the folder you have downloaded, because then you also remove the extension!
- If your browser complains about "Developer mode", ignore it and LEAVE IT ON!

# Manual
DrillsterBot is an easy-to-use program!

## Start
The icon shows either "OFF", "ON" or (rarely) "RLD".
"OFF" = DrillsterBot is not busy with any Drill.
"ON" = DrillsterBot is now busy with Drill(s).
"RLD" = DrillsterBot has encountered a problem. Please reload the page using F5.

Go to https://www.drillster.com/user/repertoire and log in. Then you have the following options:
1. You want to do a specific Drill. Navigate to the Drill and click on "start". If the Drill has been loaded, click CTRL + I (Mac: Command + I).

![image](https://user-images.githubusercontent.com/74914328/224572496-64903bd1-af2d-4698-92e9-ed05866e08f6.png)

2. You would like to do more drills right after each other. Make sure to select them all and click CTRL + I (Mac: Command + I). DO NOT CLICK ON "Start" YOURSELF!

## Setup
If you click on the extension icon you can change the settings.

![image](https://user-images.githubusercontent.com/74914328/224572962-b28a5d98-37ef-449e-921a-ca4eba3aa528.png)

![image](https://user-images.githubusercontent.com/74914328/224573369-2a463f3c-a9c4-4c81-994f-a8d767245660.png)

Then the settings menu shows up. You can change the following settings:

1. If "Woordenlijkst opslaan" is selected, all wordlists will be saved automatically. If you restart your browser, DrillsterBot doesn't have to learn the words again.
2. If "Automatisch afsluiten" is selected, the tab with Drillster on it will be automatically closed if DrillsterBot has finished with a score of 100%.
3. The "Foutmarge" indicates how many words should intentionally be put in wrongly. 25% is recommended to prevent linear graphs.
4. The "Antwoord interval" shows how long DrillsterBot has to wait until it gives the answer. A maximum of 1000 ms (1 s) is allowed.

## Notes
- If you would like to do a full "Course", then you only have to select the course item. You don't have to select all Drills separately.

![image](https://user-images.githubusercontent.com/74914328/224572616-99f85798-0314-4019-89c0-eebf5c69dfa7.png)

- It could take a little time before DrillsterBot starts, after pressing CTRL + I (Mac: Command + I). This is caused by the slow loading Drillster site and the average load time takes 10 seconds.
- If you set the "foutmarge" while DrillsterBot is still busy with a Drill, then DrillsterBot has to update it. Updating takes an x amount of flaws right after each other. When one correct answer has been given, the process has been finished.