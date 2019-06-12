`git init .
git remote add -t \* -f origin https://github.com/passwordlandia/capstone.git
git checkout master


This is the first lines I needed to use in order to properly clone my repository in, I got it from the forum

https://stackoverflow.com/questions/9864728/how-to-get-git-to-clone-into-current-directory.

What I really struggled with was getting my files from my repository, I was unable to git clone. There
were easier ways to do this but I wanted to execute this immediately so I can have results to work with 
today so I can begin testing all of my lines of code and then I had to work with all of my screenshot errors
in order to test each line. I discovered a way to do this is to rewrite my code into a new executable file,
change the firewall rules and network rules and sub-net rules and create a custom IP range in order to make 
my test network a fully functional model. 

Another thing I struggled with was the flags for each designation for each firewall rules, and for each subnet
rules. I had to figure out which go with each and how many different tags there are, I also had to remove the 
us designation in each region and zone because it is predefaulted into this and I am working well with testing
the code line by line. Since I did the step above I no longer have to do this anymore, b/c I have cloned my
repository into my working gcloud ssh directory and now I can create customizable subnets as my next step which
I will test line by line now to see how I can manage the network properly. This will be called lbtpriv for my
private network and lbspub for my public network. In my firewall the flags I will need to clarify will be the following:

gcloud compute firewall-rules create NAME (--action=ACTION     | --allow=PROTOCOL[:PORT[-PORT]],[…]) [--description=DESCRIPTION] [--destination-ranges=CIDR_RANGE,[CIDR_RANGE,…]] [--direction=DIRECTION] [--disabled] [--enable-logging] [--network=NETWORK; default="default"] [--priority=PRIORITY] [--rules=PROTOCOL[:PORT[-PORT]],[…]] [--source-ranges=CIDR_RANGE,[CIDR_RANGE,…]] [--source-service-accounts=EMAIL,[EMAIL,…]] [--source-tags=TAG,[TAG,…]] [--target-service-accounts=EMAIL,[EMAIL,…]] [--target-tags=TAG,[TAG,…]] [GCLOUD_WIDE_FLAG …]

and for my subnets use

gcloud compute networks subnets create NAME --network=NETWORK --range=RANGE [--description=DESCRIPTION] [--enable-flow-logs] [--enable-private-ip-google-access] [--region=REGION] [--secondary-range=PROPERTY=VALUE,[…]] [GCLOUD_WIDE_FLAG …]

and for my backend services use

gcloud compute backend-services create BACKEND_SERVICE_NAME [--affinity-cookie-ttl=AFFINITY_COOKIE_TTL] [--no-cache-key-include-host] [--no-cache-key-include-protocol] [--no-cache-key-include-query-string] [--connection-draining-timeout=CONNECTION_DRAINING_TIMEOUT] [--custom-request-header=CUSTOM_REQUEST_HEADER] [--description=DESCRIPTION] [--enable-cdn] [--health-checks=HEALTH_CHECK,[…]] [--http-health-checks=HTTP_HEALTH_CHECK,[…]] [--https-health-checks=HTTPS_HEALTH_CHECK,[…]] [--iap=disabled|enabled,[oauth2-client-id=OAUTH2-CLIENT-ID,oauth2-client-secret=OAUTH2-CLIENT-SECRET]] [--load-balancing-scheme=LOAD_BALANCING_SCHEME; default="EXTERNAL"] [--port-name=PORT_NAME] [--protocol=PROTOCOL] [--session-affinity=SESSION_AFFINITY] [--signed-url-cache-max-age=SIGNED_URL_CACHE_MAX_AGE] [--timeout=TIMEOUT; default="30s"] [--cache-key-query-string-blacklist=[QUERY_STRING,…]     | --cache-key-query-string-whitelist=QUERY_STRING,[…]] [--global     | --region=REGION] [GCLOUD_WIDE_FLAG …]

and
The following table summarizes valid protocol and port specification combinations for GCP firewall rules:


Specification	Example	Explanation
No protocol and port	—	If you do not specify a protocol, the firewall rule applies to all protocols and their applicable ports.
Protocol	tcp	If you specify a protocol without any port information, the firewall rule applies to that protocol and all of its applicable ports.
Protocol and single port	tcp:80	If you specify a protocol and a single port, the firewall rule applies to just that port of the protocol.
Protocol and port range	tcp:20-22	If you specify a protocol and a port range, the firewall rule applies to just the port range for the protocol.
Combinations	icmp,tcp:80,tcp:443,udp:67-69	If you specify a comma-delimited list of protocols or protocols and ports, the firewall rule applies to each of the specified protocols and ports. For more information, see creating firewall rules.

and finally when configuring the instance use 

gcloud compute instances create INSTANCE_NAMES [INSTANCE_NAMES …] [--accelerator=[count=COUNT],[type=TYPE]] [--async] [--no-boot-disk-auto-delete] [--boot-disk-device-name=BOOT_DISK_DEVICE_NAME] [--boot-disk-size=BOOT_DISK_SIZE] [--boot-disk-type=BOOT_DISK_TYPE] [--can-ip-forward] [--create-disk=[PROPERTY=VALUE,…]] [--csek-key-file=FILE] [--deletion-protection] [--description=DESCRIPTION] [--disk=[auto-delete=AUTO-DELETE],[boot=BOOT],[device-name=DEVICE-NAME],[mode=MODE],[name=NAME]] [--hostname=HOSTNAME] [--labels=[KEY=VALUE,…]] [--local-ssd=[device-name=DEVICE-NAME],[interface=INTERFACE]] [--machine-type=MACHINE_TYPE] [--maintenance-policy=MAINTENANCE_POLICY] [--metadata=KEY=VALUE,[KEY=VALUE,…]] [--metadata-from-file=KEY=LOCAL_FILE_PATH,[…]] [--min-cpu-platform=PLATFORM] [--network=NETWORK] [--network-interface=[PROPERTY=VALUE,…]] [--network-tier=NETWORK_TIER] [--preemptible] [--private-network-ip=PRIVATE_NETWORK_IP] [--no-require-csek-key-create] [--no-restart-on-failure] [--shielded-integrity-monitoring] [--shielded-secure-boot] [--shielded-vtpm] [--source-instance-template=SOURCE_INSTANCE_TEMPLATE] [--subnet=SUBNET] [--tags=TAG,[TAG,…]] [--zone=ZONE] [--address=ADDRESS     | --no-address] [--boot-disk-kms-key=BOOT_DISK_KMS_KEY : --boot-disk-kms-keyring=BOOT_DISK_KMS_KEYRING --boot-disk-kms-location=BOOT_DISK_KMS_LOCATION --boot-disk-kms-project=BOOT_DISK_KMS_PROJECT] [--custom-cpu=CUSTOM_CPU --custom-memory=CUSTOM_MEMORY : --custom-extensions --custom-vm-gen=CUSTOM_VM_GEN] [--image-project=IMAGE_PROJECT --image=IMAGE     | --image-family=IMAGE_FAMILY] [--node=NODE     | --node-affinity-file=NODE_AFFINITY_FILE     | --node-group=NODE_GROUP] [--public-ptr     | --no-public-ptr] [--public-ptr-domain=PUBLIC_PTR_DOMAIN     | --no-public-ptr-domain] [--scopes=[SCOPE,…]     | --no-scopes] [--service-account=SERVICE_ACCOUNT     | --no-service-account] [GCLOUD_WIDE_FLAG …]

I will be using what I need and marking off the things I don't need like --node=NODE or --scopes=SCOPE. 


The main issue I faced when setting up my networks was that I had to go back and understand how to administer these firewall rules in my vpc. I went back and learned from scratch what I had to do by going and checking out videos and tutorials at https://www.youtube.com/watch?v=cNb7xKyya5c to learn my vpc and basics, and https://www.youtube.com/watch?v=HTVV9YzGw5k to learn the more advanced ways to set up my firewall rules. I am just trying to understand how my firewall rules affect my network connectivity and how many I would need and how many I have to allow through and what each function does so that when I set this up, I have full resource capability with secure access where needed. 

I know that from my discussion with Nicole, I will have only 5 ports allowed which are postgres, 5432, django 8000, tcp 110, and my fourth and fifth network port I will use to directly access protocol on my load balancers at a tcp level but as a proxy machine. I also know that my public load balancer will be a network tcp load balancer, and my private load balancer will be a tcp proxy load balancer. 

FINAL UPDATE:

I finally discovered the right structure, I put my networks and subnets created first, then created my firewall rules, followed by my instances,instance groups,health checks,backend services,proxies,forwarding rules, then for my second load balancer the instance pool rules and finally a forwarding rule for my second load balancer, hopefully it's in the right order. I will test this full list in ssh in front of Nicole on 6/12/19.