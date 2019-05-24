Welcome to the capstone wiki!

This page is solely devoted to writing a summary of what I have been doing up to this point. 

As of 5/23/19, I reflected on my work and found some old code in my previous repository at 

https://github.com/passwordlandia/ldap and https://github.com/passwordlandia/nagios.

I was able to finish my baselines for my postgres, nfs, django servers, apache, nagios, and postgres servers

this week. I was stuck for a while but I realized that I need to make sure that my postgres server was

up and running first because it determined my django servers etc. I also needed the codes for my 

settings.py file, my pg_hba.conf file and added sqlfile.sql. I had to edit the lines specifically in my 

settings.py file under line 82, to name my host to be my loadbalancer1 named lbs1priv. And in my 

pg_hba.conf I changed line 86 to be my planned ip address for my load balancer 1. I will do a test run of these servers

after I figure out how to connect them all fully because I still have to create an ldap server and my routers as well as

my load balancer 1 and two which require creating new firewall rules if I am to truly create these in the right way. I 

have to read how to gcloud script the right permissions in gcloud init, and I have to practice connectivity between all 

of my servers by bringing them up one at a time. This requires daily testing which I am gung-ho on doing with only three

weeks left, I am sure I can get them up and running, I just know I will struggle to connect them all in the end, I fear

I can't finish it in time and need to do an incomplete, but we'll see how it all goes.