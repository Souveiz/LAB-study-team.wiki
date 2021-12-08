## Welcome to the LAB-study-team wiki!
## This is for Group 6 of CNIT 381-002
___________________________________________________________________________________________________________________________________________________________

### Summary: For this Github project, our group has assembled various functions learned from this semester (Paramiko, netconf, etc) and apply these functions to a ChatBot that will report back our desired information.
___________________________________________________________________________________________________________________________________________________________
### The Topology is the following:
![](https://cdn.discordapp.com/attachments/914963970996195348/917492749643706408/2.PNG)
Our project consists of 3 Virtual machines (1 lab Virtual Machine and 2 CSR1Kv router Virtual Machines)

## Functions: This project uses a set of functions obtained over the course of this fall 2021 semester that includes the following;
#1. Paramiko:
Paramiko is a Python library that allows you to utilize SSH and perform the execution of pre-programmed configurations. This is a great tool that when working in tandem with the Python programming language will allow you to make broad and efficient changes throughout your network and is capable of being done within seconds.

If you were to take a look at the GroupLabParamiko.py file, you'll see that we have it set up so that it will connect to our two routers in the topology and will retrieve information on CDP or if it's even configured. This is connected to the ChatBot and has it so that you will see the information retrieved by the script.

![](https://media.discordapp.net/attachments/773368023108550656/917934802437558324/unknown.png?width=900&height=546)

#2. Netconf:
Netconf is a more standardized type of scripting, utilizing the YAML file structure to make alterations and configurations and rather than simply just being done through SSH like Paramiko it can be used from wherever by transporting its traffic-utilizing SSH, TLS, and HTTPS amongst others allowing it to be a powerful tool that can be utilized securely.

In our case in the script NetConf-OSPF.py and Netconf-encryption.py which we utilized to set up OSPF and set the password encryption to AES.
 
#3. Ansible:
Ansible is another type of standardized scripting software however it doesn't utilize python like Netconf or Paramiko. All Ansible Scripts are run through the Ansible Engine, which based on the host/inventory file it will connect through SSH to hosts and execute the tasks described in its playbook, these tasks are created in a generic .YAML file.

This takes away a lot of the pre-setup of Netconf and Paramiko away and gives us an incredibly powerful tool. We utilized the ansible.cfg, Loobacks.yaml, Loobacks1.yaml, and the Inventory files to create 10 unique Loopback addresses.

![](https://media.discordapp.net/attachments/773368023108550656/917933718369357874/unknown.png)

#4. Genie Bot:
The Genie Bot is a python library that allows for the easy comparison and extraction of network configurations and network configuration information and also for easy formatting of said information. We utilized the Monitor_Interfaces.py script to check which interfaces any such router knowns and gives us the name, whether the IP address was configured, and the subnet addresses.

![](https://media.discordapp.net/attachments/773368023108550656/917933821519884328/unknown.png?width=493&height=546)

#5. Genie Monitor Skill:
The Genie Bot is also setup to compare the current situation on the ongoing BGP-connection between our two routers. Making sure that we're capable of seeing the current state of the BGP protocol and if any of the interfaces are for some reason down.

![](https://media.discordapp.net/attachments/773368023108550656/917933548101599273/unknown.png?width=859&height=547)


