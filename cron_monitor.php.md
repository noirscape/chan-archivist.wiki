To use `cron_monitor.php` you need the following things:

- CLI access to your server (technically not needed, but very much recommended so you can test your cron command).
- Your hosting crontab must support positional parameters.

Create a crontab entry like so:

    */30 * * * * php /path/to/cron_monitor.php board filter description

On my local RPI I added the crontab as root, but it should work as long as the crontab user has read access to `cron_monitor.php`. Replace `/path/to/cron_monitor.php` with the on-server path to `cron_monitor.php`. Replace `board` with the board you want to monitor. It is the shorthandle without the surrounding slashes (so if you want to monitor /vg/, you enter vg here). Replace `filter` with the text you want to filter. Regex is not supported, it checks the input directly (so if you say want to keep track of all Souls General threads, you enter '/dsg/' including quotation marks). Replace `description` with the basic description you want added to every archived thread. 

In this case you would get:

    */30 * * * * php /path/to/cron_monitor.php vg '/dsg' '/dsg/ Souls General - '

Note that the cronjob automatically adds the date and time to the listing at the end of the description, so it is recommended to end with a space. (Back to our example, you would add '/dsg/ Souls General - ').

Save your cronjob and it should work.

## IMPORTANT NOTE
This script uses the [4chan-API](https://github.com/4chan/4chan-API). There is a single rule that is worth mentioning here. Crontabs run every minute at most by default, but there are ways to get around that, do note that the API limits requests at most to every 10 seconds, and they prefer more than that. I am not responsible if 4chan bans your server from using the API by not respecting this limit (and to be honest, if you need to check every 10 seconds, you are kind of a twat). I personally recommend the following cron limits for threads:

- For slow boards (threads don't archive quickly, runs every 30 minutes):

      */30 * * * *

- For quick boards (mostly boards like /b/, runs every 5 minutes):

      */5 * * * *