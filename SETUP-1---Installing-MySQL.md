I reccomend watching this video first, it's easier to understand than reading this [https://www.youtube.com/watch?v=VAC_gmQZ_ws](https://www.youtube.com/watch?v=VAC_gmQZ_ws)

**Links**
- MySql download Page: https://dev.mysql.com/downloads/



## Setting up the Database:
you **must** do this step or it will not work.
First, login into MySQL on your terminial I use [Windows Terminal Preview](https://github.com/microsoft/terminal). Use this command in your terminal: ```mysql -u <USERNAME> -p```. <USERNAME> should be replaced with the username you made from the video above. Next it will ask you to enter you password so do that and then create a database. 
## Creating the Database:
Once logged into Mysql, to creeate a database use this command: ```CREATE DATABASE <DBNAME>;``` <DBNAME> should be replaced by any name which will relate to the ticketbot, you need to remember this!
After type: ```use <DBNAME>;``` dbname should be the name of the databse you just made.


### Now go to the next page in the wiki, configure the bot...