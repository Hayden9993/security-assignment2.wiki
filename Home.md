# Task 1 Service Hardening: Secure Shell

## Configuring SSH

### Display banner
  
The first thing to do before making any configuration changes to the ```sshd_config``` file was to back it up.
  
![image](https://github.com/user-attachments/assets/faf1a25f-fd65-4b62-b4b0-9cd08655e7da)
  
The next thing to do is to create a banner
  
![image](https://github.com/user-attachments/assets/9fd3c3a2-bd02-4ddc-9de5-9407b60275f0)
  
![image](https://github.com/user-attachments/assets/aa5921e3-6e3c-426a-b88d-2f3369201a39)
  
Now we just need to add a line in the config to use this banner we have created.
  
![image](https://github.com/user-attachments/assets/bcef41f8-8183-4dc9-9183-b45f7a001a1f)
  
### Disabling X11 Connections
  
_Just like with our banner these configurations are made to the ```sshd_config``` file located at ```/etc/ssh/```_
  
In order to disable x11 connections we can simply change to default x11 forwarding value from yes to no as shown below.
  
![image](https://github.com/user-attachments/assets/4a4da292-5a5c-4789-a15c-c65f38c68872)
  
### Improving logging facilities
  
In order to improve our logging facilities I set the log level to verbose instead of info
  
![image](https://github.com/user-attachments/assets/24082188-028e-4d14-9ef8-2e0ad8a89aa4)
  
### Removing the last login display
  
This can be achieved by changing the default value from yes to no for the option "PrintLastLog"
  
![image](https://github.com/user-attachments/assets/1f15fd2e-96e8-4ff2-8016-7e7cc253fd69)
  
### Reduce the login grace time to 30 seconds from 2 minutes
  
![image](https://github.com/user-attachments/assets/885b7d59-1296-42c0-832b-216c165f923a)
  
## Configuring Fail2ban
  
Firstly we need to install fail2ban using apt
  
![image](https://github.com/user-attachments/assets/d60e68b5-e091-417c-b1c5-006e6f6a58a4)
  
Now we need to make a copy of the configuration file of the newly installed fail2ban at ```/etc/fail2ban/jail.conf```
  
![image](https://github.com/user-attachments/assets/5a5385db-e2a6-4c82-893e-1b785830122d)
  
This ```jail.local``` file is where we will be doing our configuration as future package upgrades may override the jail.conf file with new defaults
  
Here are the config options I set in order to fulfill the specifications
  
![image](https://github.com/user-attachments/assets/b4d818af-81ee-46e3-be8c-41206ce1b9e0)
  
# Task 2 Server Hardening: Firewall
  
Our current server is using iptables as a firewall to handle packets. With an initial look we can see that input, output and forward packets are all being accepted.
  
![image](https://github.com/user-attachments/assets/26f76be9-d6d3-420c-b491-b4f1b3409b5b)
  
The requirements outlined in the assignment descriptor require OUTPUT to be accepted which is already the case. However, INPUT packets should be dropped unless by default and overridden by specific cases. This is achieved with the iptables rule below.
  
![image](https://github.com/user-attachments/assets/4604fa8f-9d86-440f-af46-e48c489990f6)
  
Although not specified in the assignment descriptor, I felt it was more secure to implement a forward drop policy as we are not expecting any incoming packets to be forwarded and can drop such packets.
  
![image](https://github.com/user-attachments/assets/0b661057-5bf8-4ca7-a613-519b8e93b851)
  
Next I enabled incoming connections from our loopback address
  
![image](https://github.com/user-attachments/assets/71303fc8-31be-4d9b-b5bc-5bf35862081b)
  
With our current setup incoming packets that are established or related will be dropped. To fix this I added this rule
  
![image](https://github.com/user-attachments/assets/8d28b4f8-9029-47fd-90a4-c771a493ead7)

Now to allow incoming tcp traffic over ssh only from internal networks (10.25.0.0 and 10.118.0.0) (I assumed that the netmask for these networks was /24)
  
![image](https://github.com/user-attachments/assets/83cf3a7a-e8fd-4b37-83cb-ffcb70c34599)
  
This rule below is to allow incoming tcp traffic over port 80 (http)
  
![image](https://github.com/user-attachments/assets/f36bc580-6b1d-471e-9f45-b7f72ff1903f)
  
And this final rule is to allow incoming tcp traffic over port 443 (https)
  
![image](https://github.com/user-attachments/assets/a9a7ceb9-8575-4fda-bfc1-46496c1ea95f)
  
In order to make these rules persistent on boot by generating a iptables rules.v4 file, I installed iptables-persistent
  
![image](https://github.com/user-attachments/assets/9be8fada-cfe0-4d33-af2d-fc78ffa930f2)
  
Then I ran the save command and wrote it to ```/etc/iptables/rules.v4```
  
![image](https://github.com/user-attachments/assets/63496f26-0d34-42a3-9b7a-a1c038c2aa9a)
  
In order to test our rules were persistent I restarted the machine
  
![image](https://github.com/user-attachments/assets/a102dfe9-a3eb-4492-b1be-75ee9a47c4e9)
  
![image](https://github.com/user-attachments/assets/e7997515-47c7-42f0-9ba9-819ad62bee3c)
  
After that restart we can see above that the rules are still there.
  
# Task 3: Secure WebApp Against SQL Injection Attacks
  


  
  

  


  

  

