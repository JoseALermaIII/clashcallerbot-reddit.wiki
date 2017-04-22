# Ubuntu 14.04 Setup:
[Ubuntu Desktop](http://www.ubuntu.com/download) is a good choice because most IDEs need a GUI, but other versions are available (like Server). The following instructions are a combination of setting up the Ubuntu OS to run the bot (build packages and setting up MySQL tables) as well as adding all the needed dependencies into python. Everything here is run in a terminal.

First, enable compiling from source. There will be a lot of compiling from source in the future...

    sudo apt-get install build-essential python-dev libffi-dev libssl-dev

Next, set up pip and some dependencies.

    sudo apt-get install python-pip && sudo pip install pip
    sudo pip install setuptools
    sudo pip install ndg-httpsclient
    sudo pip install praw
    sudo pip install praw-oauth2util
    
OAuth2Util needs a [configured oauth.ini file](https://github.com/SmBe19/praw-OAuth2Util/blob/master/OAuth2Util/README.md#config).

Now, setup MySQL/MariaDB.

    sudo apt-get install mysql-server # For MariaDB: sudo apt-get install mariadb-server mariadb
                                      # Set MySQL `root` pw when prompted (recommended)
    mysql_secure_installation         # say yes to everything after first prompt
    sudo apt-get install libmysqlclient-dev # For MariaDB: sudo apt-get install libmariadbclient-dev

From within the MySQL/MariaDB prompt, set up the database itself.

    mysql -uroot -p"password" # login as root
    CREATE DATABASE db_name;
    USE db_name;
    CREATE TABLE message_table (id INT UNSIGNED NOT NULL AUTO_INCREMENT, permalink VARCHAR(100), message VARCHAR(100), new_date DATETIME, userID VARCHAR(20), PRIMARY KEY(id));
    ALTER TABLE message_table AUTO_INCREMENT=1;
    CREATE TABLE comment_table (id MEDIUMINT NOT NULL, list VARCHAR(35), PRIMARY KEY(id));
    INSERT INTO comment_table VALUES (1, "'0'");
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON db_name.* TO 'botname'@localhost IDENTIFIED BY 'password';    

Now that MySQL/MariaDB is set up, install more dependencies.

    sudo pip install MySQL-python
    sudo pip install pytz
    sudo pip install parsedatetime

Logging and logging.config are used, so here is the [syntax for a logging.conf file](https://docs.python.org/2/library/logging.config.html#logging-config-fileformat).

Start, redirect output, and background process.

    nohup python2.7 clashcallerbot_reply.py > /dev/null 2>&1 &  
    nohup python2.7 clashcallerbot_search.py > /dev/null 2>&1 &

# Disclaimer
Though covered by the MIT License, I reiterate: executing code from the Internet in terminal can end up doing bad things.
> Read and understand all code you copy and paste before running it.
