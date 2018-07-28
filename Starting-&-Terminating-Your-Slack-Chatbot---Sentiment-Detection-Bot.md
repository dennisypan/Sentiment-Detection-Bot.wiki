### To start your "Sentiment Dection Bot" first open command prompt, and than run the following commands in sequence:  

1. Go to "CommentSentimentBot2" directory: ***`cd C:\CommentSentimentBot2`***
2. Create a virtual environment for your bot: ***`virtualenv CommentSentimentBot2`***

3. Run batch file, and replace "xxx" with your computer username (e.g. johndoePC): ***`C:\Users\xxx\AppData\Local\Programs\Python\Python36\Lib\venv\scripts\nt\activate.bat`***

4. Run the following command to set SLACK_BOT_TOKEN so your bot can communicate with Slack (just replace the underline area after the = sign with “Bot User OAuth Access Token” you copied to your notepad): ***`set SLACK_BOT_TOKEN=__________________________________`***

5. NOTE: For (1), if you use a Mac machine, use "export" instead of "set". So in this case you use: ***`export SLACK_BOT_TOKEN=__________________________________`***

6. Run the chatbot: ***`python CommentSentBot.py`***

.
.
### Now do the following:
1. Go to your “TestSpace” workspace on Slack at https://testspace2.slack.com (example).

2. At any chat space, type **@Sentiment Detection Bot 1000** followed by “**help**” (and hit “Enter” key) to see a list of commands you can use for your “Sentiment Detection” Slack chatbot!
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/5a.PNG)

3. Type **@Sentiment Detection Bot 1000** followed by a statement like "I love Chinese food and pizza" (and hit “Enter” key) to see the sentiment of your statement: 
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/5b.PNG)

4. Type **@Sentiment Detection Bot 1000** followed by “**help**” (and hit “Enter” key) anytime for commands that works for this bot.  Congratulation, you got a working Slack Chatbot!  Have fun talking to the chatbot you just created!  Now you can enter many different statements, to see the sentiment of each statement, as shown below: 
![](https://github.com/dennisypan/Sentiment-Detection-Bot/blob/master/images/6.PNG)

5. To terminate this Slack chatbot, do “Ctrl - c” on command prompt.  If you do not close the command prompt, you can always restart your country population chatbot by issuing this command: ***`python CommentSentBot.py`***
