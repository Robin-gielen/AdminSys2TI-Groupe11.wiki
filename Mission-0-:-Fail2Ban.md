Fail2Ban va nous aider à proteger nos VPS en bannissant les ips qui essayent de se connecter à nos vps.

## Installation 

`sudo apt-get install fail2ban -y`

## configuration

`cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local`

Créer le fichier  /etc/fail2ban/filter.d/f2b-loop.conf et mettre de-dans : 

`# Fail2Ban configuration file for subsequent bans
#
[INCLUDES]
before = common.conf
[Definition]
failregex = \]\s+Ban\s+<HOST>
ignoreregex = \[f2b-loop.*\]\s+Ban\s+<HOST>`














Source : http://blog.shanock.com/fail2ban-increased-ban-times-for-repeat-offenders/