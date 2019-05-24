This is a written report as to my status of capstone project for week 6. 

The task was for me to set up my load balancer completely based on Google cloud’s 

tcp proxy load balancer page located at https://cloud.google.com/load-balancing/docs/tcp/setting-up-tcp. 

I attempted to follow the directions they laid out but I ran into a few problems. 

The first was that they wanted me to use the central name and zone for my instances and network, and I 

was going to use the west network, which I had to research and find out which west network and zone I 

should be using is. Upon discovery I found I can use either us-west2-b or us-west2-c which fit most of 

the protocols and guidelines my servers will use. I attempted to research more about load balancing 

through a basic google search because I wasn’t sure whether or not my load balancer would use TCP or 

UDP which I went back to google cloud and found the setting up internal tcp/udp load balancing page at 

https://cloud.google.com/load-balancing/docs/tcp/setting-up-tcp. This provided me with a lot of what I 

would need to know like firewall rules and what I needed to ensure proper load balancing. I emailed 

Nicole that next week when we meet on Thursday we would discuss proper load balancing which we did and 

she pointed me to the same page, however I came across a problem when the load balancing page instructions 

asked me to set up clients and proxy servers which I hadn’t done yet, I scheduled a meeting with Nicole 

the following week to discuss this while I gathered some more questions and tried to make sense of it all. 

As of right now 5/9/19, I have been unsuccessful in setting up proper load balancing.