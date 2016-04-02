Welcome to the clashcallerbot-reddit wiki!

# Introduction
If not obvious enough, it's a fork of [SIlver--'s RemindMeBot](https://github.com/SIlver--/remindmebot-reddit)
It's a sweet (as in awesome) little program.

I plan to make a few tweaks to make it more useful for [/r/ClashofClans](http://reddit.com/r/ClashOfClans) and all other
related subs.

# Usage information
At the moment, usage information can be found on the
[/r/ClashCallerBot info post](https://www.reddit.com/r/ClashCallerBot/comments/2zfkga/clashcallerbot_info/).

# Getting Started
This thing has to run 24/7. As a proof of concept, I set it up in an Ubuntu VM. If you are using a different OS, your
mileage may vary. Later, it will be ported to a cloud service. Know of an affordable one?

## Ubuntu 14.04 Setup:
This is a combination of setting up the Ubuntu OS to run the bot (build packages and setting up MySQL tables) as well as
adding all the needed dependencies into python. Everything here is run in terminal.
* Enable compiling from source.(`sudo apt-get install build-essential checkinstall cdbs devscripts dh-make fakeroot
libxml-parser-perl check avahi-daemon python-dev libffi-dev libssl-dev`)
There will be a lot of compiling from source in the future...
* pip (`sudo apt-get install python-pip && sudo -H pip install --upgrade pip`)
    * setuptools (`sudo -H pip install --upgrade setuptools`)
    * ndg-httpsclient (`sudo -H pip install --upgrade ndg-httpsclient`)
* PRAW (`sudo -H pip install praw`)
* OAuth2Util (`sudo -H pip install praw-oauth2util`)
    * [Config](github.com/SmBe19/praw-OAuth2Util/OAuth2Util/README.md)
* MySQL (`sudo apt-get install mysql-server`)
    * Set MySQL `root` pw (optional)
    * MySQL Client libs (`sudo apt-get install libmysqlclient-dev`)
        * TODO: Convert to MariaDB (`sudo apt-get install libmariadbclient-dev`)
    * Login (`mysql --uroot --ppassword`)
        * Create database (`CREATE DATABASE db_name;`)
        * Create message table (`CREATE TABLE table_name (id INT UNSIGNED NOT NULL AUTO_INCREMENT, permalink VARCHAR(100),
        message VARCHAR(100), new_date DATETIME, userID VARCHAR(20), PRIMARY KEY(id));`)
            * define autoincrement (`ALTER TABLE table_name AUTO_INCREMENT=1;`)
        * Create comment table (`CREATE TABLE table_name2 (id MEDIUMINT NOT NULL, list VARCHAR(35),
        PRIMARY KEY(id));`)
            * initialize comment table (`INSERT INTO table_name2 VALUES (1, "'0'");`)
        * Create Bot user (`GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES,
        LOCK TABLES ON db_name.* TO 'botname'@'localhost' IDENITFIED BY 'password';`) TODO: Use hashes
* MySQLdb (`sudo -H pip install MySQL-python`)
* pytz (`sudo -H pip install pytz`)
* parsedatetime (`sudo -H pip install parsedatetime`)
* logging.config
    * [setup conf file](https://docs.python.org/2/library/logging.config.html#logging-config-fileformat)

# Disclaimer
Though covered by the MIT License, I reiterate: executing code from the Internet in terminal can end up doing bad things.
> Read and understand all code you copy and paste before running it.
