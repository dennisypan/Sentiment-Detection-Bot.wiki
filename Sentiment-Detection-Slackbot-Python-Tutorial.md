### Introduction
The goal is to create and run a "Sentiment Detection" Slack chatbot that allows you to:
* Enter "help" to see how to use this chatbot
* Enter a statement (e.g. I love pizza), and than view the sentiment of the statement (e.g. This statement is: Positive | Score = 0.25) 


***
### Prerequisite 
This tutorial applies to only Windows PC, preferably Windows 10.  Below are a list of things to have before you can start this tutorial:
* Have Python 3 installed
* Have pip and virtualenv to address Python application dependencies
* Have a free Slack account and created a workspace
* Have "TextBlob" Python library installed, for we need "TextBlob" to run our Chatbot for this demo.


***

### STEP 1 – Create Virtual Environment for Chatbot
1. Open command prompt 

2. In case you don't have TextBlob installed, run this command: ***`pip3 install -U textblob`***

3. Create a folder “CommentSentimentBot2” in C drive, open a command prompt and use this command: ***`cd C:\CommentSentimentBot2`***

4. After you are at “C:\CommentSentimentBot2”, use the following command to create a virtual environment: ***`virtualenv CommentSentimentBot2`***

5. Activate the virtual environment via running “activate.bat” in your Python.  Note the path to “activate.bat” depends on where you installed Python on your Windows machine.  The command below is an example only, but in most cases the path to “activate.bat” on your machine follows similar pattern. ***`C:\Users\xxx\AppData\Local\Programs\Python\Python36\Lib\venv\scripts\nt\activate.bat`***

6. After half minute wait, the virtual environment should be activated.  Now use pip3 install on the command prompt to install the “slackclient” library for your Python via the following command: ***`pip3 install slackclient`***


***
### STEP 2 – Create Slack App
1. Assume you already signed in to Slack and suppose you have created a workspace called “TestSpace” (see https://get.slack.help/hc/en-us/articles/206845317-Create-a-Slack-workspace on how to create Slack workspace) at https://testspace2.slack.com (example).    

2. Visit https://api.slack.com/apps/new to create a new Slack app for your chatbot.  At the popup window, use “Sentiment Detection Bot 1000” as App Name and select “TestSpace” from the drop-down menu, and click “Create App” green button to create app. 
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/s2.PNG)

3. After the app got created, keep the configuration page open



***
### STEP 3 – Configure Slack APIs and App
1. Click on “Bot Users” tab on left side panel, and click “Add a Bot User” button.

2. At the resulting page, type in “Display name” and “Default username”, and click “Add Bot User” button:
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/s3a.PNG)

3. After this is done, click “Save Changes”
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/s3b.PNG)

4. Click on “Install App” tab on left side, and click “Install App to Workspace” green button:
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/s3c.PNG)
 
5. Click “Authorize” button in the authorization page, and you enter this page with Slack tokens for the app:
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/s3d.PNG)

6. Copy “OAuth Access Token” and “Bot User OAuth Access Token” you see to your notepad.


***
### STEP 4 – Set Slack Chatbot Token, Coding Chatbot, Run Chatbot
1. Return to command prompt, and issue the following command to set SLACK_BOT_TOKEN (just replace the underline area after the = sign with “Bot User OAuth Access Token” you just copied to your notepad):
***`set SLACK_BOT_TOKEN=________________________`***

2. NOTE: For (1), if you use a Mac machine, use "export" instead of "set".  So in this case you use: ***`export SLACK_BOT_TOKEN=________________________`***

3. Download **CommentSentBot.py** from this GitHub (at https://github.com/dennisypan/Sentiment-Detection-Bot) to “C:\CommentSentimentBot2” folder.  The Python file contains code for the chatbot.

4. NOTE: At https://github.com/dennisypan/Sentiment-Detection-Bot, do not worry about "images" folder.  It is simply a placeholder of the screenshot images used for this wiki page.

5. At command prompt, issue the follow command to run the chatbot: 
***`python CommentSentBot.py`***

6. If the chatbot run successfully, you should see this message on command prompt:
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/4.PNG)
 

***
### STEP 5 – Test the Slack Chatbot!
1. Go to your “TestSpace” workspace on Slack at https://testspace2.slack.com (example).

2. At any chat space, type **@Sentiment Detection Bot 1000** followed by “**help**” (and hit “Enter” key) to see a list of commands you can use for your “Sentiment Detection” Slack chatbot!
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/5a.PNG)

3. Type **@Sentiment Detection Bot 1000** followed by a statement like "I love Chinese food and pizza" (and hit “Enter” key) to see the sentiment of your statement: 
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/5b.PNG)

4. Type **@Sentiment Detection Bot 1000** followed by “**help**” (and hit “Enter” key) anytime for commands that works for this bot.  Congratulation, you got a working Slack Chatbot!  Have fun talking to the chatbot you just created!  Now you can enter many different statements, to see the sentiment of each statement, as shown below: 
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/6.PNG)

5. To terminate the Slack chatbot you created, do “Ctrl - c” on command prompt.  If you do not close the command prompt, you can always restart your country population chatbot by issuing this command: ***`python CommentSentBot.py`***
