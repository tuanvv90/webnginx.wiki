# Start Nginx
Starting Nginx is really simple if you are using init.d scripts: <br/>
`service nginx start`
# Stop Nginx
This will kill all Nginx processes : <br/>
`service nginx stop` <br/>
On busy servers, this can take a few seconds. If you want a more aggressive kill, you can also try: <br/>
`killall -9 nginx`
# Restart Nginx
The restart command does a stop and then start in one single line: <br/>
`service nginx restart`
# Reload Nginx
`service nginx reload`
# Check Nginx Configuration
This is a really useful command when you are editing your Nginx configuration files. If there is an error in your Nginx configuration, this command will let you know the exact line where the error is located: <br/>
`nginx -t` <br/>
<br/>
or 
<br/>
`service nginx configtest`
# Check if Nginx is Running
`service nginx status` <br/>
<br/>
Another way to check the status is:
<br/>
`ps -aux | grep nginx`
# Upgrade Nginx
This is the best way to restart Nginx after running an upgrade (yum upgrade nginx, for example): <br/>
<br/>
`service nginx upgrade` <br/>
<br/>
This upgrade command will start Nginx with the new upgraded binaries along with the old Nginx version. It will also move the listening sockets to the new binary files and then shut down the old binaries. This will result in a zero downtime upgrade.

# Check Nginx Version & Compiled Modules
`nginx -V`