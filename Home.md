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
  
We have two SQL Injection vulnerabilities that need mitigation.

## First Vulnerability

The first one is located in the search.jsp file. A user can currently input a search term that contains sql keywords and can make smart use of this to interact directly with our database. In order to avoid this we will use prepared statements so that the sql query and the data are handled seperately by the backend rather than handled on the frontend.
  
This is the vulnerability which is not currently using a prepared statement.
  
![image](https://github.com/user-attachments/assets/7dfd9082-7900-49c5-b389-3f4517d969d8)
  
Now with some tweaks to use a prepared statement instead of a normal statement our code looks like this
  
![image](https://github.com/user-attachments/assets/88616418-a294-4671-be46-9cdb59677b12)
  
## Second Vulnerability
  
The second vulnerability is located in the Login.java file here:
  
![image](https://github.com/user-attachments/assets/e66557eb-5cbe-4dd3-a96c-bfaf9599baf5)
  
This has the same issue as in the jsp file above and therefore requires the same fix.
   
![image](https://github.com/user-attachments/assets/93a5250f-823c-49b0-89db-fd4073497000)
  
In the screenshot above I applied the same fix as in the first vulnerability but this time with 2 different variables as input
  
![image](https://github.com/user-attachments/assets/d084a8ef-f293-43e1-b50f-14b256c75d1e)
  
I also needed to add the import for PreparedStatement as there was no wildcard import
  
## Now that the vulnerability has been fixed in the code all we need to do now is compile the new patched code.
  
![image](https://github.com/user-attachments/assets/dfd95b93-52a3-4a38-bb18-0b0d37cb7c8e)
  
I used the script to compile the code rather than doing it manually.
  
# Task 4: Secure Against Cross-site Scripting (XSS) Attacks
  
The noticeboard web page has an xss vulnerability that has already been used to store a script on to our noticeboard database table.
  
## Finding the stored XSS exploit
  
Firstly we needed to connect to the mysql instance
  
![image](https://github.com/user-attachments/assets/e1ee0c76-d6f4-4667-a08f-768579ad1440)
  
Then connect to the ecorp database
  
![image](https://github.com/user-attachments/assets/9c535bb9-deef-4f8d-a522-7d334e477ae3)
  
After a selecting all the data from the noticeboard table we can see the stored xss attack clearly
  
![image](https://github.com/user-attachments/assets/c9b7a1e5-40f0-4c11-b482-39c626bd4319)
  
## Removing the XSS exploit from the database
  
To remove the malicious data we ran the command below and checked that it was gone afterwards
  
![image](https://github.com/user-attachments/assets/68a66c35-7bb7-4c88-91eb-a3bdd84c2700)
  
## Implementing a solution to remove the XSS vulnerability
  
We will be using the OWASP java encoder to encode user inputs. This will encode any possible html tags so that they can't be executed as a script by our users when they view that malicious data.
  
## Installing OWASP encoder
  
We grabbed the jar file for the encoder below
  
![image](https://github.com/user-attachments/assets/e1ec7dcb-3941-4544-8423-f0cea622fb2b)
  
Then we had to move it into the proper library directory in the ecorp webapp source code
  
![image](https://github.com/user-attachments/assets/443c516b-bf54-429b-9ebd-dabccd510d5b)
  
Now we need to modify our compile script to use this new library resource when compiling the Noticeboard app
  
![image](https://github.com/user-attachments/assets/4fe9333f-f359-472e-9161-ef016b5d3b8e)
  
## encoding comments on noticeboard
  
![image](https://github.com/user-attachments/assets/7fbc0c48-4bf6-4a3e-a71e-0ed53e3a8e02)
  
![image](https://github.com/user-attachments/assets/14d1e545-afe0-49bc-a315-86f8c017d15b)
  
In the above screenshots I have added two lines of code that should prevent XSS in the noticeboard.java file. One is importing the Encode method from the owasp encoder library we installed earlier and the other is running the encode to html method of that libraries encoder class.
  
![image](https://github.com/user-attachments/assets/02942708-bcbe-4a94-9922-f763f31d7ca9)
  
The last thing we did was recompile the source code so that the XSS fix is applied to the web application.
  
# Task 5: Secure web app traffic
  
## Creating ssl cert
  
In order to secure our web app traffic we started with creating the self-signed ssl certificate using a java keystore
  
![image](https://github.com/user-attachments/assets/ff01c4dc-79ed-48ab-b305-4235fef076d4)
  
Next we edited the apache tomcat configuration at ```/opt/tomcat/conf/server.xml``` with this config:
```
<Connector SSLEnabled="true" acceptCount="100" clientAuth="false" disableUploadTimeout="true" enableLookups="false" maxThreads="25" port="443" keystoreFile="/home/elliot_alderson/keystore.jks" keystorePass="MrRobot" protocol="org.apache.coyote.http11.Http11NioProtocol" scheme="https" secure="true"  sslProtocol="TLS"  />
```
  
## Enforce https
  
The next thing to do was enforce https by modifying the config at ```/opt/tomcat/conf/web.xml``` by adding these configs right at the bottom of the file
```
<security-constraint>
  <web-resource-collection>
      <web-resource-name>ecorp</web-resource-name>
      <url-pattern>/*</url-pattern>
  </web-resource-collection>
  <user-data-constraint>
      <transport-guarantee>CONFIDENTIAL</transport-guarantee>
  </user-data-constraint>
</security-constraint>
```
  
Finally we simply restart tomcat and it should be up and running
  
![image](https://github.com/user-attachments/assets/9712d86c-a65f-4b13-b191-0c2f162a879b)
  
## Testing cert and https enforcement
  
![image](https://github.com/user-attachments/assets/5274fd1f-535e-473b-b705-be6e721b4053)
  
![image](https://github.com/user-attachments/assets/656199dc-b770-4826-8d5d-92a8682dbb2e)
  
# Task 6: Secure Password Storage

## INCOMPLETE

  

  
  







  


  
  

  


  

  

