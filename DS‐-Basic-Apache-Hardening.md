* Open a new tab in Chrome
* Hit F12 to open developer mode
* Browse to your web server
* In Developer Window-Click Network Tab - Click on your site
* In the Response Header - you should see the Apache Version
* Document for submission the version you are running

Should look like:

### Implementation (On Rocky Linux)
* ls /etc/httpd/conf/httpd.conf
* vi /etc/httpd/conf/httpd.conf

### Add the following directive and save the httpd.conf
* ServerTokens Prod
* ServerSignature Off

### Restart Apache
* sudo systemctl restart httpd
* sudo systemctl status httpd

