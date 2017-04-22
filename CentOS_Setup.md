# CentOS 7.0 Setup:
How you want CentOS installed is your choice. I went with the [xxx-Minimal.iso](https://wiki.centos.org/Download) so that it would be as lean as possible (since
I planned for it to be in the cloud) and would only be as large as necessary to run the bot. Installation settings are also up to you
(security, networking, user accounts, etc.). Since it is a minimal install, there is no GUI and everything is run from
tty1.

First, install Extra Packages for Enterprise Linux (EPEL). Pip isn't even available, so we start here:

    yum install epel-release

Enable compiling from source. The list of what won't be compiled from source is shorter.

    yum install gcc python-devel openssl-devel libffi-devel

Install and upgrade pip and wheel, then add some dependencies.

    yum install python-pip python-wheel && pip install -U pip wheel
    setuptools (`pip install -U setuptools`)
    ndg-httpsclient (`pip install -U ndg-httpsclient`)
    pip install praw
    pip install praw-oauth2util

OAuth2Util needs a [configured oauth.ini file](https://github.com/SmBe19/praw-OAuth2Util/blob/master/OAuth2Util/README.md#config).

Now, setup MySQL/MariaDB.

    yum install mariadb-server mariadb mariadb-devel`)
    systemctl start mariadb     # start mariadb
    systemctl enable mariadb     # start at boot
    systemctl status mariadb    # confirm installation
    mysql_secure_installation # Say yes to everything!
    mysql -uroot -p"password" # login to mysql
    
From within the MySQL prompt, setup the database itself.

    CREATE DATABASE db_name;
    USE db_name;
    CREATE TABLE message_table (id INT UNSIGNED NOT NULL AUTO_INCREMENT, permalink VARCHAR(100), message VARCHAR(100), new_date DATETIME, userID VARCHAR(20), PRIMARY KEY(id));
    ALTER TABLE message_table AUTO_INCREMENT=1;
    CREATE TABLE comment_table (id MEDIUMINT NOT NULL, list VARCHAR(35), PRIMARY KEY(id));
    INSERT INTO comment_table VALUES (1, "'0'");
    GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON db_name.* TO 'botname'@localhost IDENITFIED BY 'password';

Now that MySQL is setup, install more dependencies.

    pip install MySQL-python
    pip install pytz
    pip install parsedatetime

Logging and logging.config are used, so here is the [syntax for a logging.conf file](https://docs.python.org/2/library/logging.config.html#logging-config-fileformat).

Start, redirect output, and background process.

    nohup python2.7 clashcallerbot_reply.py > /dev/null 2>&1 &  
    nohup python2.7 clashcallerbot_search.py > /dev/null 2>&1 &

Alternatively, use [systemd service.](https://stackoverflow.com/a/30189540)

# Disclaimer
Though covered by the MIT License, I reiterate: executing code from the Internet in terminal can end up doing bad things.
> Read and understand all code you copy and paste before running it.