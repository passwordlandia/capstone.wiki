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
private network and lbspub for my public network. In my subnet the flags I will need to clarify will be the following:











`