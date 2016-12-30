# No Root Setup:
What system you are installing to is your choice, but this setup assumes a CloudLinux OS without root access to it and that at least both Python and MySQL are installed. Everything is run from terminal (ssh compatible).  
**Note:** If you have multiple Python versions, replace `python` and `pip` with your version, e.g., `python2.7 get-pip.py --user`, `pip2.7 install --user -U pip wheel`.

* Install pip locally (`wget https://bootstrap.pypa.io/get-pip.py && python get-pip.py --user`)
    * ~/.bashrc: add (`PATH=$PATH:~/.local/bin`) and (`PYTHONPATH=$PYTHONPATH:~/.local/lib/python/site-packages/`)
        * (`source ~./bashrc`) to apply changes
    * Update pip and wheel (`pip install --user -U pip wheel`)
    * setuptools (`pip install --user -U setuptools`)
    * ndg-httpsclient (`pip install --user -U ndg-httpsclient`)
* PRAW (`pip install --user praw`)
* OAuth2Util (`pip install --user praw-oauth2util`)
    * [Config](https://github.com/SmBe19/praw-OAuth2Util/blob/master/OAuth2Util/README.md#config)
* MySQL/MariaDB
    * login (`mysql -u user -p "password"`)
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
* MySQLdb (`pip install --user MySQL-python`)
* pytz (`pip install  --user pytz`)
* parsedatetime (`pip install --user parsedatetime`)
* logging.config
    * [setup conf file](https://docs.python.org/2/library/logging.config.html#logging-config-fileformat)
* Start, redirect output, and background process.

    `nohup python clashcallerbot_reply.py > /dev/null 2>&1 &`  
    `nohup python clashcallerbot_search.py > /dev/null 2>&1 &`
    * Alternatively, use [systemd service.](https://stackoverflow.com/a/30189540)

# Disclaimer
Though covered by the MIT License, I reiterate: executing code from the Internet in terminal can end up doing bad things.
> Read and understand all code you copy and paste before running it.