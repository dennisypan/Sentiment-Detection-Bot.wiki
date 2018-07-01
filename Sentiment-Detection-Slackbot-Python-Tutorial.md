### Introduction
The goal is to create and run a "Country Population" Slack chatbot that allows you to:
* View population of a given country
* Find country with the largest population on this planet
* Find country with smallest population on this planet
* Find global average country population 
* View a list of countries starting with a particular letter (e.g. "B")
* See a list of commands one can use for this chatbot 


***
### Prerequisite 
This tutorial applies to only Windows PC, preferably Windows 10.  Below are a list of things to have before you can start this tutorial:
* Have Python 3 installed
* Have pip and virtualenv to address Python application dependencies
* Have a free Slack account and created a workspace


***

### STEP 1 – Create Virtual Environment for Chatbot
1. Create a folder “CountryPopBot” in C drive, open a command prompt and use this command: ***`cd C:\CountryPopBot`***

2. After you are at “C:\CountryPopBot”, use the following command to create a virtual environment: ***`virtualenv CountryPopBot`***

3. Activate the virtual environment via running “activate.bat” in your Python.  Note the path to “activate.bat” depends on where you installed Python on your Windows machine.  The command below is an example only, but in most cases the path to “activate.bat” on your machine follows similar pattern. ***`C:\Users\xxx\AppData\Local\Programs\Python\Python36\Lib\venv\scripts\nt\activate.bat`***

4. After half minute wait, the virtual environment should be activated.  Now use pip3 install on the command prompt to install the “slackclient” library for your Python via the following command: ***`pip3 install slackclient`***


***
### STEP 2 – Create Slack App
1. Assume you already signed in to Slack and suppose you have created a workspace called “TestSpace” (see https://get.slack.help/hc/en-us/articles/206845317-Create-a-Slack-workspace on how to create Slack workspace) at https://testspace2.slack.com (example).    

2. Visit https://api.slack.com/apps/new to create a new Slack app for your chatbot.  At the popup window, use “Country Population Bot” as App Name and select “TestSpace” from the drop-down menu, and click “Create App” green button to create app. 
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/1z.PNG)

3. After the app got created, keep the configuration page open



***
### STEP 3 – Configure Slack APIs and App
1. Click on “Bot Users” tab on left side panel, and click “Add a Bot User” button.

2. At the resulting page, type in “Display name” and “Default username”, and click “Add Bot User” button:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/1zz.PNG)

3. After this is done, click “Save Changes”
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/1zzz.PNG)

4. Click on “Install App” tab on left side, and click “Install App to Workspace” green button:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/2q.PNG)
 
5. Click “Authorize” button in the authorization page, and you enter this page with Slack tokens for the app:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/3.PNG)

6. Copy “OAuth Access Token” and “Bot User OAuth Access Token” you see to your notepad.


***
### STEP 4 – Set Slack Chatbot Token, Coding Chatbot, Run Chatbot
1. Return to command prompt, and issue the following command to set SLACK_BOT_TOKEN (just replace the underline area after the = sign with “Bot User OAuth Access Token” you just copied to your notepad):
***`set SLACK_BOT_TOKEN=________________________`***

2. NOTE: For (1), if you use a Mac machine, use "export" instead of "set".  So in this case you use: ***`export SLACK_BOT_TOKEN=________________________`***

3. Download **CountryPopBot.py** and **CtrPopData2016.csv** on this GitHub (find them at https://github.com/dennisypan/CountryPopBot) to “C:\CountryPopBot” folder.  The Python file contains code for the chatbot, and the CSV file contains data on country population.

4. At command prompt, issue the follow command to run the chatbot: 
***`python CountryPopBot.py`***

5. If the chatbot run successfully, you should see this message on command prompt:
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/4.PNG)
 

***
### STEP 5 – Test the Slack Chatbot!
1. Go to your “TestSpace” workspace on Slack at https://testspace2.slack.com (example).

2. At any chat space, type **@Country Population** followed by “**help**” (and hit “Enter” key) to see a list of commands you can use for your “Country Population” Slack chatbot!
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/5.PNG)

3. Type **@Country Population** followed by “**B**” (and hit “Enter” key) to see a list of countries started with “B” in their acronyms: 
![](https://github.com/dennisypan/CountryPopBot_images2/blob/master/111.PNG)

4. For all other commands, type **@Country Population** followed by “**help**” (and hit “Enter” key) anytime.  Congratulation, you got a working Slack Chatbot!  Have fun talking to the chatbot you just created!

5. To terminate the Slack chatbot you created, do “Ctrl - c” on command prompt.  If you do not close the command prompt, you can always restart your country population chatbot by issuing this command: ***`python CountryPopBot.py`***
