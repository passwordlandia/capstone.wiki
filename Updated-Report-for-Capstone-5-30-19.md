``My latest is that I began to have a major issue testing my Django code. I came across the following code issues.
When installing Django servers I had to first install my settings.py file and change my databases section to include lbs1priv to be my server name so that it points to my load balancer. I set to this to my master file and then changed my ph_hba.conf file so that my postgres can point to my load balancer so that when I use my Django servers I can point to the right path. The main issue was when putting in and installing psycopg2 for my Django servers. I get the following error:


error: command 'gcc' failed with exit status 1
  ----------------------------------------
  ERROR: Failed building wheel for psycopg2
  Running setup.py clean for psycopg2
Failed to build psycopg2
Installing collected packages: pytz, django, psycopg2
  Running setup.py install for psycopg2 ... error
    ERROR: Complete output from command /opt/myproject/myprojectenv/bin/python2 -u -c 'import setuptools, tokenize;__file__='"'"'/tmp/pip-install-Dy3mDi/psycopg2/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' install --record /tmp/pip-record-HPfmrU/install-record.txt --single-version-externally-managed --compile --install-headers /opt/myproject/myprojectenv/include/site/python2.7/psycopg2:
    ERROR: running install
    running build
    running build_py
    creating build
    creating build/lib.linux-x86_64-2.7
    creating build/lib.linux-x86_64-2.7/psycopg2
    copying lib/pool.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/errorcodes.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/sql.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/_lru_cache.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/extras.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/_ipaddress.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/_range.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/__init__.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/extensions.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/tz.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/_json.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/errors.py -> build/lib.linux-x86_64-2.7/psycopg2
    copying lib/compat.py -> build/lib.linux-x86_64-2.7/psycopg2
    running build_ext
    building 'psycopg2._psycopg' extension
    creating build/temp.linux-x86_64-2.7
    creating build/temp.linux-x86_64-2.7/psycopg
    gcc -pthread -fno-strict-aliasing -O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector-strong --param=ssp-buffer-size=4 -grecord-gcc-switches -m64 -mtune=generic -D_GNU_SOURCE -fPIC -fwrapv -DNDEBUG -O2 -g -pipe -Wall -Wp,-D_FORTIFY_SOURCE=2 -fexceptions -fstack-protector-strong --param=ssp-buffer-size=4 -grecord-gcc-switches -m64 -mtune=generic -D_GNU_SOURCE -fPIC -fwrapv -fPIC -DPSYCOPG_VERSION=2.8.2 (dt dec pq3 ext) -DPG_VERSION_NUM=90224 -I/usr/include/python2.7 -I. -I/usr/include -I/usr/include/pgsql/server -c psycopg/psycopgmodule.c -o build/temp.linux-x86_64-2.7/psycopg/psycopgmodule.o -Wdeclaration-after-statement
    unable to execute gcc: No such file or directory
    
    It appears you are missing some prerequisite to build the package from source.
    
    You may install a binary package by installing 'psycopg2-binary' from PyPI.
    If you want to install psycopg2 from source, please install the packages
    required for the build and try again.
    
    For further information please check the 'doc/src/install.rst' file (also at
    <http://initd.org/psycopg/docs/install.html>).
    
    error: command 'gcc' failed with exit status 1
    ----------------------------------------
ERROR: Command "/opt/myproject/myprojectenv/bin/python2 -u -c 'import setuptools, tokenize;__file__='"'"'/tmp/pip-install-Dy3mDi/psycopg2/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' install --record /tmp/pip-record-HPfmrU/install-record.txt --single-version-externally-managed --compile --install-headers /opt/myproject/myprojectenv/include/site/python2.7/psycopg2" failed with error code 1 in /tmp/pip-install-Dy3mDi/psycopg2/
(myprojectenv) [root@djtest1 myproject]# ^C
(myprojectenv) [root@djtest1 myproject]#

Website that is important for this:
http://initd.org/psycopg/docs/install.html 

To solve this error it took me a while to understand what it was asking for. I tried different forums across the internet and tried changing the psycopg2 install code, but I came to no success, till I finally settled on installing psycopg2-binary. This was because a binary code doesn't pull it from the source it was asking for because I had no source I was pulling it from at the moment since this was a server and I was having install issues I couldn't figure out. I installed it and completed my errors. I took screenshots of working Django, Postgres, NFS, Apache, and had tried to test my Nagios server to see if it was working but came across a line error. Apparently I didn't install my line code in the correct order and I forgot to wget a file into it, so the solution was simple. Make edits on my line code, put it in the correct place, and wget the file with the right changes. What I was doing was moving my settings.py file into the wrong place, and I was installing Nagios in a different spot without restarting the machine, simple solution and I got my Nagios server up and running. Finally I needed my LDAP server up and running code wise before I could move on to my final two servers of load balancers because they give me the most struggle. When testing my LDAP code, I noticed that I had to make edits to files config.php changing my entire list from nti-310 to itc-299, as well as in my code changing all of my dc= from my old code of being nti-310 to changing it to itc299. I then proceeded to test the IP address by going to the http://<ipaddress>/phpldapadmin and I was successful in getting the login screen, but I came across the inability to login. I found out it was a password issue in which I forgot that it is hashed and I can make the changes needed to make this a permanent login password, however I have run out of time to set this up, and the goal is to just spin it up and get it working, so this is an unnecessary step and I can move on, so I took screen shots of my LDAP server and I can now get to working on learning how to properly code a load balancer in for my system so I can finish up the code portion of this project. I still have to network properly and then convert the code into gcloud startup script, which will be an intense week for me but I am ready to work everyday until the end of the quarter to complete this. I will need lots of luck and coffee for this nonetheless.``