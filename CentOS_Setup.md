# CentOS 7.0 Setup:
How you want CentOS installed is your choice. I went with the [xxx-Minimal.iso](https://wiki.centos.org/Download) so that it would be as lean as possible (since
I planned for it to be in the cloud) and would only be as large as necessary to run the bot. Installation settings are also up to you
(security, networking, user accounts, etc.). Since it is a minimal install, there is no GUI and everything is run from
tty1.

* Install Extra Packages for Enterprise Linux (EPEL). Pip isn't even available, so we start here:
`yum install epel-release`
* Enable compiling from source (`yum install gcc python-devel openssl-devel libffi-devel`) The list of what won't be
compiled from source is shorter.
* Install and upgrade pip and wheel (`yum install python-pip python-wheel && pip install -U pip wheel`)
    * setuptools (`pip install -U setuptools`)
    * ndg-httpsclient (`pip install -U ndg-httpsclient`)
* PRAW (`pip install praw`)
* OAuth2Util (`pip install praw-oauth2util`)
    * [Config](https://github.com/SmBe19/praw-OAuth2Util/blob/master/OAuth2Util/README.md#config)
* MySQL/MariaDB (`yum install mariadb-server mariadb mariadb-devel`)
    * start MariaDB (`systemctl start mariadb`)
    * start at boot (`systemctl enable mariadb`)
    * confirm (`systemctl status mariadb`)
    * secure (`mysql_secure_installation`) Say yes to everything.
    * login (`mysql -uroot -p"password"`)
        * Create database (`CREATE DATABASE db_name;`)
        * Select database (`USE db_name;`)
        * Create message table (`CREATE TABLE table_name (id INT UNSIGNED NOT NULL AUTO_INCREMENT, permalink VARCHAR(100),
        message VARCHAR(100), new_date DATETIME, userID VARCHAR(20), PRIMARY KEY(id));`)
            * define autoincrement (`ALTER TABLE table_name AUTO_INCREMENT=1;`)
        * Create comment table (`CREATE TABLE table_name2 (id MEDIUMINT NOT NULL, list VARCHAR(35),
        PRIMARY KEY(id));`)
            * initialize comment table (`INSERT INTO table_name2 VALUES (1, "'0'");`)
        * Create Bot user (`GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES,
        LOCK TABLES ON db_name.* TO 'botname'@localhost IDENITFIED BY 'password';`) TODO: Use hashes
* MySQLdb (`pip install MySQL-python`)
* pytz (`pip install pytz`)
* parsedatetime (`pip install parsedatetime`)
* logging.config
    * [setup conf file](https://docs.python.org/2/library/logging.config.html#logging-config-fileformat)
* Start, redirect output, and background process.

    `nohup python2.7 clashcallerbot_reply.py > /dev/null 2>&1 &`  
    `nohup python2.7 clashcallerbot_search.py > /dev/null 2>&1 &`
    * Alternatively, use [systemd service.](https://stackoverflow.com/a/30189540)

# Disclaimer
Though covered by the MIT License, I reiterate: executing code from the Internet in terminal can end up doing bad things.
> Read and understand all code you copy and paste before running it.