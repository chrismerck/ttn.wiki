# How to Setup a TTN Router

This guide covers how to setup a cloud Router for TheThingsNetwork. Routers live between Gateways and Brokers in the TTN data network. Setting up your own Router is fun, educational, and supports the community.

## Step 1 - Setup a Linux Server

We will use Digital Ocean to host a virtual machine (a "droplet") to run the TTN backend (including a Router).

Go to [Digital Ocean](https://www.digitalocean.com/) and create an account.

Next, create a new droplet. As the operating system, select "Ubuntu 14.04". There are various droplet performance levels available, but we only need the cheapest option at (as of writing) 5 USD/mo. 

To make logging into your droplet easy, during droplet setup, click "Add an SSH Key". On your laptop or PC, open a terminal and run:

    cat ~/.ssh/id_rsa.pub

If you get a File Not Found error, first run this command, pressing Enter for the defaults at each prompt:

    ssh-keygen

Copy and paste the output of the `cat` command into the Digital Ocean website. This will enable passwordless login. For more information, see [the guide from Digital Ocean](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys--2) or [a guide from Ubuntu](http://askubuntu.com/questions/46930/how-can-i-set-up-password-less-ssh-login).