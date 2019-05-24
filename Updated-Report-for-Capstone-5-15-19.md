The following report is for my research for week 7 of my capstone project. I first began researching 

load balancing on the page https://cloud.google.com/load-balancing/docs/tcp/setting-up-tcp as per 

instructions from last week. I set my firewall rules, created my instances as practice and created 

my instance group lists, and I came across a stall in what to do. The examples have us spin up my 

clients first before spinning up my load balancer in an instance group for an internal network, and 

the main issue I face is that I wonder how to spin up the script properly if my network is inbound 

and outbound to the public network. I came across various questions like:

•Which model do I really follow? I tried the way it said for the proxy lb but it seems like internal 

load balancing network works well too.

•Do I need to install my NFS on ubuntu?

•If I do install my NFS, do I need to copy down a repository?

•Which servers use centos 7 and which use others?
 
•Why when creating a firewall rule for health check do I use those specific ip ranges?

To understand the questions, I had to do a little research and came up with the following answers and steps.

My private network VPC is named as follows:
Vpc network Name: lb-privatenet   
Subnets section::::
Name: lb-pnsubnet
Region: us-west1  
Ip address range: 10.1.2.0/24  
gateway: 10.1.2.1

After I created my VPC I created a custom firewall rule to allow subnet traffic within my network:

Then I created another firewall rule to allow incoming SSH connections:

Finally, I created a third firewall rule to allow GCP health checks:

I am supposed to create a backend VM and instance group, but I will have to set them to different 

instance groups so for my private network this will be on the us-west1-a and my public network, this 

will be on uswest1-b. My first instance groups will contain the backend vm’s: Postgres/db, ldap, 

backup nfs, and Nagios. These run on Debian GNU/Linux9. My second instance group will contain the 

vms’s, apache server, and Django 1-3. These run on Debian GNU/Linux9. 

Each have 4 backend servers and the load balancing is occurring before that.

This was a big problem because it would seem that I need to create my Django servers and some servers

on the public and private network before even finishing my private network and this was really hard to 

do because I needed to figure out the rules and guidelines of the firewall and inbound/outbound groups

and more in order to complete my tasks so another meeting on Thursday as scheduled was necessary, 

however I was unable to meet with Nicole due to a field trip problem at my daughter’s school, so I 

rescheduled our meeting for Monday 5/20/2019 to help answer ?’s and create a plan of actions as to what 

to do next. These meetings are getting harder and harder for me to ask the right questions since I am so 

far behind but I am getting a better grasp at what I am doing week by week, not sure if I can finish on 

time but I will try my hardest to accomplish this. The following is the game plan of where to begin when 

creating my load balancing network, I will follow the first two to three steps by Thursday 5/23/19 if I 

can using past scripts and modifications made on my github page at https://github.com/passwordlandia/ldap. 

I will copy files from my servers and modify them using https://github.com/passwordlandia/capstone. 

This is my capstone repository where I will store completed startup scripts to load into my final gcloud 

init script.

STEPS:

1: create apache server and test internet connectivity using ip address.

2. create Django clients, 1-3 point them to my load balancer in my public network first and then to my private

network. Test them through load balancer once complete. Configure it in the Django config and point to the 

point to the load balancer # 2 to get to postgres.

3. when creating postgres files and servers, follow the instructions below. I need to start it up first

and then I need to try to create the files 

In the DATABASES section of my settings.py file, I need to change the host section to point to my load 

balancer 1 for each Django server. I need to configure the port so that It connects to the right port. 

This is done by testing the port to see if it is fully connected. It needs to point to my load balancer 

and then to my postgres server. Make sure your sqlfile.sql is the same it works. For my allowed hosts I 

need to put in both load balancers, this is so I can get traffic to each. This is done in my Django server

file, when I use wget to my settings.py file I need to change that. My settings.py file will be lines 77-84.

For my ph_hba.conf file that I get, I need to change line 86 to be my loadbalancer 1 ip address.

