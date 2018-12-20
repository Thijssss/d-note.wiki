These are my own notes which should help you setup your own system. I used Ubuntu 14.04 LTS with Python 2.7.6.
This should get you up and running; make sure to double check stuff and do things better if possible.

Firewall (/root/scripts/firewall.sh):
```
# !/bin/bash
iptables -F
iptables -X
iptables -N LOGGING
iptables -P INPUT DROP
iptables -P FORWARD DROP
iptables -P OUTPUT ACCEPT
iptables -A INPUT -i lo -j ACCEPT
 
# SSH Management
iptables -A INPUT -s 127.0.0.1/32 -d 0.0.0.0/0 -p tcp --dport 22 -i eth0 -j ACCEPT
 
# Anti Bruteforce
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --syn --dport 80 -m connlimit --connlimit-above 20 -j LOGGING
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --syn --dport 443 -m connlimit --connlimit-above 20 -j LOGGING
iptables -A LOGGING -m limit --limit 2/min -j LOG --log-prefix "iptables-http-connlimit: " --log-level 4
iptables -A LOGGING -p tcp -j REJECT --reject-with tcp-reset
 
# web Public Internet
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp ----dport 80 -i eth0 -j ACCEPT
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p tcp --dport 443 -i eth0 -j ACCEPT
 
# Reply op ICMP pings
iptables -A INPUT -s 0.0.0.0/0 -d 0.0.0.0/0 -p icmp -j ACCEPT
 
# Allow established, related inkomende verbindingen
iptables -A INPUT -i eth0 -m state --state ESTABLISHED,RELATED -j ACCEPT
```

clear firewall (/root/scripts/iptables_clean.sh):
```
# !/bin/bash

iptables -P INPUT ACCEPT
iptables -P OUTPUT ACCEPT
iptables -P FORWARD ACCEPT
iptables -F
iptables -X

#EOF
```

Required software:
```
apt-get install htop apache2 open-vm-tools ntp unzip python-flask python-crypto python-setuptools libapache2-mod-wsgi uwsgi
```

D-Note install
```
wget https://github.com/Thijssss/d-note/archive/master.zip
unzip master.zip
cd d-note-master/
python setup.py install
vim d-note.ini  (enable the defaults)
/usr/bin/uwsgi -c /var/www/dnote/uwsgi.ini
mkdir /etc/dnote
cp -av d-note.ini /etc/dnote/
generate_dnote_hashes
chmod 644 /etc/dnote/dconfig.py
cd /var/lib/dnote/
chmod 777 data
```

Enable Apache modules in /etc/apache/mods-enabled/:
```
access_compat.load
alias.conf
alias.load
auth_basic.load
authn_core.load
authn_file.load
authz_core.load
authz_host.load
authz_user.load
autoindex.conf
autoindex.load
deflate.conf
deflate.load
dir.conf
dir.load
env.load
evasive.conf
evasive.load
filter.load
headers.load
mime.conf
mime.load
mpm_event.conf
mpm_event.load
negotiation.conf
negotiation.load
reqtimeout.conf
reqtimeout.load
rewrite.load
setenvif.conf
setenvif.load
socache_shmcb.load
ssl.conf
ssl.load
status.conf
status.load
wsgi.conf
wsgi.load
```

/etc/apache/mods-enabled/evasive.conf:
```
<IfModule mod_evasive20.c>
    DOSHashTableSize    3097
    DOSPageCount        10
    DOSSiteCount        25
    DOSPageInterval     1
    DOSSiteInterval     1
    DOSBlockingPeriod   10
 
    DOSLogDir           "/var/log/apache/"
</IfModule>reqtimeout.conf
```
/etc/apache/mods-enabled/reqtimeout.conf
```
<IfModule reqtimeout_module>
        RequestReadTimeout header=20-40,minrate=500
        RequestReadTimeout body=10,minrate=500
</IfModule>
```

/etc/apache/conf-enabled/security.conf make sure these are set / in there:
```
ServerTokens Prod
ServerSignature Off
TraceEnable Off
Header set X-Content-Type-Options: "nosniff"
Header set X-Frame-Options: "sameorigin"
Header unset ETag
FileETag None
```

/etc/apache/sites-enabled/d-note.conf the vhost configuration
```
<Virtualhost *:80>
    Redirect permanent / https://<www.yourwebsite.tld>/
</VirtualHost>

<Virtualhost *:443>
    DocumentRoot /var/www/
    ServerName <www.yourwebsite.tld>
    ServerAdmin webmaster@<www.yourwebsite.tld>

    LogFormat "%h %l %u %t \"%m\" %>s %O \"%{User-Agent}i\"" securelog
    CustomLog /var/log/apache2/access.log securelog

    Header always edit Set-Cookie ^(.*)$ $1;secure
    Header always set X-Frame-Options "DENY"
    Header always set X-XSS-Protection "1; mode=block"
    Header always set Strict-Transport-Security "max-age=315360000; includeSubDomains; preload"
    Header always set X-Content-Type-Options "nosniff"
    Header always set X-Permitted-Cross-Domain-Policies "none"

    <Directory /var/www/>
        Options -Indexes +FollowSymLinks
    </Directory>

    WSGIScriptAlias / /var/www/dnote.wsgi

    <Directory /var/www/dnote/>
        Order allow,deny
        Allow from all
    </Directory>

        Alias /d/static /var/www/dnote/static

    <Directory /var/www/dnote/static/>
        Order allow,deny
        Allow from all
    </Directory>

    # In case you want to limit access
    <Location />
        #order deny,allow
        #deny from all
        #allow from 127.0.0.1
    </Location>

    ## In case you want to limit specific access
    #<Location ~ "/.+">
    #    order deny,allow
    #    allow from all
    #</Location>

    # Enable rewriteEngine
    RewriteEngine On

    # Redirect IP based requests to hostname
    RewriteCond %{HTTP_HOST} !^<www.yourwebsite.tld>$
    RewriteRule /.* https://<www.yourwebsite.tld>/ [R]

    ## Deny access to parts where data is entered
    ## Redirect Internet users from / to public website
    #RewriteCond "%{REMOTE_ADDR}" "!=127.0.0.1"
    #RewriteCond "%{REQUEST_URI}" "^/$"          [OR]
    #RewriteCond "%{REQUEST_URI}" "^/post$"      [OR]
    #RewriteCond "%{REQUEST_URI}" "^/about/$"    [OR]
    #RewriteCond "%{REQUEST_URI}" "^/security/$" [OR]
    #RewriteCond "%{REQUEST_URI}" "^/faq/$"
    #RewriteRule "^/(.*)$" "https://<www.yourotherwebsite.tld>/" [R,L]

    # Fix 404
    RewriteCond "%{REQUEST_URI}" "!^/post$"
    RewriteCond "%{REQUEST_URI}" "!^/about/$"
    RewriteCond "%{REQUEST_URI}" "!^/security/$"
    RewriteCond "%{REQUEST_URI}" "!^/faq/$"
    RewriteCond "%{REQUEST_URI}" "^/.*/$"
    RewriteRule "^/(.*)$" "https://<www.yourwebsite.tld>/error" [R,L]

    # Enable and configure SSL
    SSLEngine               on
    SSLProtocol             all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
    SSLCipherSuite          EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
    SSLHonorCipherOrder     on
    SSLCertificateFile      /etc/apache2/ssl/your_public_cert.crt
    SSLCertificateKeyFile   /etc/apache2/ssl/your_private_key.key
    SSLCertificateChainFile /etc/apache2/ssl/ca_intermediate_certificates.pem
</VirtualHost>
```

/var/www/dnote.wsgi:
```
#!/usr/bin/python
import sys
import logging
logging.basicConfig(stream=sys.stderr)
from dnote import DNOTE as application
```

Add to /etc/crontab:
```
5 0     * * *   root    find /var/lib/dnote/data/* \( -iname "*" ! -iname "hashcash.db" \) -mtime +30 -exec rm {} \;
```

See /usr/local/lib/python2.7/dist-packages/dnote-1.0.1-py2.7.egg/dnote/templates to customize the pages.
