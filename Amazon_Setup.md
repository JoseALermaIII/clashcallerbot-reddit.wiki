# Amazon Linux AMI Setup
[Amazon Linux AMI](https://aws.amazon.com/amazon-linux-ami/) is a linux distro made to run on the Amazon Elastic Compute Cloud of Amazon Web Services. It is a good choice for having an operating system that is fully up to date and supported by the "host." I particularly like that it is already setup with most of what you need. If preferred, use Ubuntu, OpenSUSE, RedHat, et al., but your mileage will vary using this guide.

* First, [setup the EC2 instance](https://aws.amazon.com/ec2/getting-started/). It is a bit of an orchestration, but worth it.
    * Opted for a t2.micro instance since the free tier lasts 12 months, though that may change later. Also used Security Groups to limit access to My IP and set up a key pair.
        * It is a good idea to [enable billing alerts](http://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/monitor_estimated_charges_with_cloudwatch.html#turning_on_billing_metrics).
    * On Windows, I prefer PuTTY/KiTTY, but [there is docs for that.](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html)
* Next, [secure your EC2 instance](https://aws.amazon.com/articles/1233/):
    * It is an old guide, so the only thing that needs to be done is adding a new user (with limited access, by default) to run the bot.
* Now, we can install the dependencies (using the default user, not the new one)
    * `sudo pip install --upgrade pip`
    * To be continued