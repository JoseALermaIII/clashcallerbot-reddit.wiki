Welcome to the clashcallerbot-reddit wiki!

# Introduction
ClashCallerBot was made to help [/r/ClashOfClans](https://np.reddit.com/r/ClashOfClans) clans to coordinate attacks during war from within reddit.

For example, someone wants to attack base 1 and 7, but they haven't posted an update in over an hour and those two bases still haven't been attacked. Is it okay to attack those bases? Did your fellow clan member die? Who knows‽

Well, if s/he (or someone on their behalf) had called those bases for a set period of time, you would know for certain.

Think of ClashCaller! as an independent time keeper that runs entirely within reddit.

If not obvious enough, it's a fork of [SIlver--'s RemindMeBot](https://github.com/SIlver--/remindmebot-reddit)
It's a sweet (as in awesome) little program.

I plan to make a few more tweaks to make it more useful for [/r/ClashofClans](http://reddit.com/r/ClashOfClans) and all other related subs.

# Usage Information
At the moment, usage information can be found on the
[/r/ClashCallerBot info post](https://www.reddit.com/r/ClashCallerBot/comments/4e9vo7/clashcallerbot_info/).

# Getting Started
This thing has to run 24/7. As a proof of concept, I set it up in an Ubuntu VM for the open alpha and a CentOS VM for the
open beta. Production version is running on CloudLinux OS. If you are using a different OS, your mileage may vary.

## Deployment Options
Believe me, the list of where I have not deployed it is shorter. I mostly went with virtual machines for the development, and tried putting the production version on a shared host. It is currently being migrated to Amazon EC2 in hopes of minimizing costs.

## Ubuntu
For the open alpha, I went with an OS that is convenient (need something? There is a package for that) as a proof of
concept and debugging environment.

For setup information, check out the [Ubuntu Setup Guide](Ubuntu_Setup).

## CentOS
For the open beta, I went with an OS that is often available for production environments.

For setup information, check out the [CentOS Setup Guide](CentOS_Setup).

## No Root
For my first attempt at a production version, I got a shared host running CloudLinux OS that does not provide root access, but has both Python and MySQL pre-installed.

For setup information, check out the [No Root Setup Guide](No_Root_Setup).

## Amazon EC2
For what I hope is the final production version, I set up an Amazon EC2 instance running Amazon Linux AMI. I particularly like that it has pip and python pre-installed.

For setup information, check out the [Amazon Setup Guide](Amazon_Setup).