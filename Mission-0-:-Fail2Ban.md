Fail2Ban va nous aider à proteger nos VPS en bannissant les ips qui essayent de se connecter à nos vps.

## Installation 

`sudo apt-get install fail2ban -y`

## configuration

`cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`

Créer le fichier  /etc/fail2ban/filter.d/f2b-loop.conf et mettre de-dans : 
<pre><code>
[INCLUDES]
before = common.conf
[Definition]
failregex = \]\s+Ban\s+<HOST>
ignoreregex = \[f2b-loop.*\]\s+Ban\s+<HOST>
</code></pre>

Et pour finir, aller dans le fichier /etc/fail2ban/jail.local et remplacer ces valeurs : 

<pre><code>[DEFAULT]
bantime  = 10800 ;3 hours
findtime  = 86400 ;1 day
maxretry = 5</code></pre>

et toujours dans ce fichier, ajouter ces lignes : 

<pre><code>[f2b-loop2]
enabled = true
filter = f2b-loop
bantime = 86400 ;1 day
findtime = 604800 ;1 week
logpath = /var/log/fail2ban.log
maxretry = 2

[f2b-loop3]
enabled = true
filter = f2b-loop
bantime	= 604800 ;1 week
findtime = 2592000 ;1 month
logpath = /var/log/fail2ban.log
maxretry = 3

[f2b-loop4]
enabled = true
filter = f2b-loop
bantime = 2592000 ;1 month
findtime = 15552000 ;6 months
logpath = /var/log/fail2ban.log
maxretry = 6

[f2b-loop5]
enabled = true
filter = f2b-loop
bantime = 15552000 ;6 months
findtime = 31536000 ;1 year
logpath = /var/log/fail2ban.log
maxretry = 9
</code></pre>


Source : http://blog.shanock.com/fail2ban-increased-ban-times-for-repeat-offenders/