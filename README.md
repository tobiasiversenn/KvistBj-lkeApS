<h1>CDS.security and CDS.infrastructure compulsory assignment</h1>

<h1>To run the program </h1>
1. Install docker desktop <br/>
2. Open Docker Desktop (Must be open when building the containers during step 6, otherwise it might cause conflicts or code compilation errors)<br/>
3. Download this project KviestBjalkeAps<br>
4. Open the project in a code IDE (like Rider or Webstorm)<br/>
5. Open a terminal from the project root directory (KvistBjælkeApS), where root directory means not going into any sub folders<br/>
6. Inside the terminal, type <code>docker compose up --build</code> <br/>
7. After the frontend and backend container have been created, open the frontend container and the website should open

<h2>Security documentation</h2>

<h2>Description of the developed login platform.</h2>
The login platform includes a platform where the user enters a username and password and then the user is redirected to either the page for users, admins or superusers depending on whether the login is from a user, superuser or admin. The user must log in with a valid username and password in order to access these pages.
You can login to the application with the following accounts to test the application: 
<br/>
<br/>
<table>
<thead>
<tr>
  <th>Username</th>
  <th>Password</th>
  <th>Role</th>
</tr>  
</thead>

  <tbody>
<tr>
  <td>James</td>
  <td>password</td>
  <td>User</td>
</tr>

  <tr>
    <td>Kyle</td>
    <td>password</td>
    <td>Superuser</td>
  </tr>

  <tr>
    <td>Xenia</td>
    <td>password</td>
    <td>Admin</td>
  </tr>

  
  </tbody>
</table>


Whenever you close the program, the database resets so that these accounts can be used to log in to the system again in case they were deleted under the administration panels in the program. Additional accounts with the ability to log in to the program can be found in the Program.cs file under the API project.
The GUI to the application of the loginpage, userpage, adminpage and superuserpage looks as follows: 
Loginpage:
<img width="2559" height="1264" alt="image" src="https://github.com/user-attachments/assets/b0b81b92-5b98-4709-8348-cca1e1a126a8" />

Userpage: 
<img width="2559" height="1262" alt="image" src="https://github.com/user-attachments/assets/1b3f6fee-ea44-4d6a-9297-53fca7b7d829" />

Adminpage: 
<img width="2559" height="1261" alt="image" src="https://github.com/user-attachments/assets/c9167546-d77f-4f1f-8512-79a9d9771e18" />

Superuserpage: 
<img width="2559" height="1256" alt="image" src="https://github.com/user-attachments/assets/d666bcf8-ee9c-4588-8054-b9ec810073cb" />


<h2>Security features</h2>
The login platform includes security features such as authorization, authentication, password hashing and the use of tokens. 
<h3>Authentication</h3>
Authentication is used to check that when a user logs in, that the users username and password should match an exisiting user found in the database.

<img width="1055" height="293" alt="image" src="https://github.com/user-attachments/assets/331a0e65-63dd-4b70-8d54-f2ea7737227d" />
This is used for example here in the LoginController. If no user is found with that username and password, then the program returns Unauthorized which means the login wasn't a successful login

<h3>Authorization</h3>
Authorization is used so only users with the right roles should be able to access specific pages. For example if you log in to the application with a user account, then you are not able to access the admin page, since you have only the User role and not the admin role.
This is used in all the backend controller endpoints. For example, at the top of the admin controller, there is this setting 

<img width="239" height="30" alt="image" src="https://github.com/user-attachments/assets/74eee964-6690-4ad5-9c69-70ee00618e07" />

This does so the user must have the admin role in order to access this.

<h3>Password hashing</h3>
Password hashing is used so passwords are not stored as plain text in the database, but instead they are hashed. This is great so if the database gets compromised then all the passwords will not be directly available, they will instead be in an encrypted format so they are useless information for the person that gains access to the database.
When retrieving all the usernames and passwords from the database, you can see that the passwords are hashed. The passwords are hashed in the way that they are concatenated by a hash and a salt. The part before the "." in the passwordhash is the hash and the part after the "." is the salt.
<img width="590" height="350" alt="image" src="https://github.com/user-attachments/assets/ccd642d6-4e8c-46da-bae1-c73f49911548" />

When a user is registered, their password is also hashed. It happens in this code: 
<img width="650" height="159" alt="image" src="https://github.com/user-attachments/assets/456bfaad-92c2-4356-8505-d24776bf5087" />

This image is from the userQueriesController in the backend. It calls the HashAndSaltPassword(string password) method from the Argon2PasswordHasher class which will hash and salt the password. The Argon2PasswordHasher code looks like this for that method: 

<img width="567" height="134" alt="image" src="https://github.com/user-attachments/assets/348685e0-536f-4fc8-9dc5-01df767e7c2c" />
<img width="603" height="330" alt="image" src="https://github.com/user-attachments/assets/cee1beb7-4804-467b-af09-34ba299c6d4e" />

Password hashing is also used when a user logs in via the login platform. The program stores the password that the user enters via the login platform and then finds the stored password hash for that user in the database. It is demonstrated in the screenshot below

<img width="1050" height="285" alt="image" src="https://github.com/user-attachments/assets/96977d50-fb9f-448a-a340-ffee1c43622f" />

After that is done, the code calls a method from the Argon2PasswordHasher to check whether the users password is valid. 

<img width="605" height="300" alt="image" src="https://github.com/user-attachments/assets/d9da0751-80cb-485f-a924-bb40c8351c58" />

What this does is that we split the HashedPassword stored from the database to that user where there is a ".". The "." seperates the hash and salt so we can now store the salt as a variable. We need to do this because we should not call the method to create a new salt because every new salt generated will be random. So we then call HashPassword(password, salt); and store it in a variable string hashedPasswordForGivenPassword. This will hash the password that the user entered and use the salt to the PasswordHash already found in the database for that user. We then check whether the newly Hashed password is the same as the hashed password stored in the database for that user. If it is, we return true, otherwise false. 

<h3>Tokens</h3>
Tokens are used for the application. When a user, superuser or admin logs in with an actual account from the database, with valid credentials, then they are generated a token. When the user logs out of the application, then that token is removed. The token can be found in the browsers sessionStorage this way: <br/> <br/>

1. Log in to the application with a valid account <br/>
2. Press <code>Control + Shift + I</code> <br/>
3. Next to the network tab, press on the <code> >> </code>, and then select <code>Application</code> <br/>
4. Double tap on <code>Session storage</code> <br/>
5. Open the session that pops up <br/>
You will see two paramaters, one for the role and one for the token. The role will be equal to either <code>user</code>, <code>superuser</code> or <code>admin</code> depending on what role your account is tied to. You will also see a token parameter which is the token that was generated for your account.
<img width="959" height="473" alt="image" src="https://github.com/user-attachments/assets/2862fecf-e91e-4391-adda-8edac2d7cbdb" />



<h2>CDS.infrastructure documentation</h2>

<h3>Ip address assignment, Division of the company’s network into appropriate logical networks.</h3>
<table>
  <thead>
    <tr>
      <th>VLAN</th>
      <th>Name</th>
      <th>Network</th>
      <th>Devices</th>
      <th>Addressing</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>570</td>
      <td>Client</td>
      <td>10.5.70.0/24</td>
      <td>15 desktop computers, 10 laptop computers</td>
      <td>DHCP</td>
    </tr>
    <tr>
      <td>571</td>
      <td>Server</td>
      <td>10.5.71.0/24</td>
      <td>3 servers</td>
      <td>Static</td>
    </tr>
    <tr>
      <td>572</td>
      <td>Network printers</td>
      <td>10.5.73.0/27</td>
      <td>3 network printers</td>
      <td>Static</td>
    </tr>
    <tr>
      <td>573</td>
      <td>IP Phones</td>
      <td>10.5.75.0/26</td>
      <td>12 IP Phones</td>
      <td>DHCP</td>
    </tr>
    <tr>
      <td>574</td>
      <td>Wireless access points</td>
      <td>10.5.76.0/27</td>
      <td>4 Wireless access points</td>
      <td>Static</td>
    </tr>
    <tr>
      <td>575</td>
      <td>Surveillance cameras</td>
      <td>10.5.77.0/27</td>
      <td>6 IP based video surveillance cameras</td>
      <td>Static</td>
    </tr>
    <tr>
      <td>576</td>
      <td>Network Equipment</td>
      <td>10.5.78.0/24</td>
      <td>As required</td>
      <td>Static</td>
    </tr>
    <tr>
      <td>577</td>
      <td>Guest devices</td>
      <td>10.5.79.0/24</td>
      <td>Variable</td>
      <td>DHCP</td>
    </tr>
  </tbody>
</table>


<h3>Subnetting explanation</h3>
<table>
  <thead>
    <tr>
      <th>CIDR</th>
      <th>Total IP addresses</th>
      <th>Usable IP addresses</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>/24</td>
      <td>256</td>
      <td>254</td>
    </tr>
    <tr>
      <td>/25</td>
      <td>128</td>
      <td>126</td>
    </tr>
    <tr>
      <td>/26</td>
      <td>64</td>
      <td>62</td>
    </tr>
    <tr>
      <td>/27</td>
      <td>32</td>
      <td>30</td>
    </tr>
  </tbody>
</table>

The network and broadcast address take away 2 addresses from the usable addresses. Deciding how large the different networks need to be depends on how many devices there should be for the VLAN.<br/>
The company is set to expand in the future, which is why some of the VLANS have gotten a few extra addresses, ensuring we have enough room for devices in case of company expansion.<br/>
The client and server uses a CIDR notation of /24 which gives 254 usable addresses<br/>
Network printers uses a /27. This gives 30 usable addresses. The company needs 3 network printers, but in case of company expansion, then we have got enough addresses. <br/>
IP phones uses a /26. This gives 62 usable host addresses. The company needs 12 IP phones, but in case the company expands, then we have got enough host addresses. <br/>

<h3>Documentation of the Ubuntu Desktop installation</h3>
<img width="1056" height="790" alt="image" src="https://github.com/user-attachments/assets/c14180b2-3e9e-4a56-9bcf-d2f4059f554b" />
<img width="1918" height="1129" alt="image" src="https://github.com/user-attachments/assets/cf53d511-f7f3-473b-8eea-a82452526b73" />


<h3>Documentation of the Docker installation and deployment of the login platform.</h3>
Docker was installed on the virtual machine using these commands in the Ubuntu Desktop terminal on the virtual machine<br/>
<code>sudo apt upgrade</code><br/>
<code>sudo apt install docker.io</code><br/>
<code>sudo systemctl start docker</code><br/>
<code>sudo systemctl enable docker</code><br/><br/>


Subsequently, the KvistBjaelkeApS application was deployed with these commands: <br/>
<code>git clone https://github.com/tobiasiversenn/KvistBj-lkeApS</code><br/>
<code>cd KvistBj-lkeApS</code><br/>
<code>sudo apt install -y docker-compose-v2</code><br/>
<code>sudo docker compose up --build</code><br/>

<img width="1018" height="760" alt="image" src="https://github.com/user-attachments/assets/bdbbca1e-aea3-4438-8a76-d694896fa3f4" />
<img width="948" height="513" alt="image" src="https://github.com/user-attachments/assets/a42d5eb2-4cae-43c5-aad3-2d6c73971ea5" />
<img width="1020" height="760" alt="image" src="https://github.com/user-attachments/assets/bff74fd7-cb76-429e-86c6-b7154fcf1577" />
<img width="1012" height="762" alt="image" src="https://github.com/user-attachments/assets/45bee967-46f6-4162-97b4-002a635966bf" />
<img width="1024" height="763" alt="image" src="https://github.com/user-attachments/assets/2c8d9908-aac4-4d77-bc9a-e21f863049e7" />
<img width="1018" height="762" alt="image" src="https://github.com/user-attachments/assets/4d8017a8-5567-454f-aefa-e7ee9730cb52" />
<img width="1015" height="757" alt="image" src="https://github.com/user-attachments/assets/5a75f6e7-c695-4530-b867-c3cabd9cab60" />



<h3>Challenges encountered and how they were resolved.</h3>
There were some challenges during the setup of the Virtual Machine where 2 problems occured. One of the problems was an error when trying to install Ubuntu Desktop on the virtual machine where this error occured "vmwgfx seems to be running on an unsupported hypervisor. vmwgfx This configuration is likely broken. vmwgfx Please switch to a supported graphics device to avoid problems." This issue was resolved by adding more video memory, up to 60 gb of video memory and also changing the graphics controller from VMSVGA to VBoxSVGA <br/>
Another challenge was that after this first challenge was fixed then when trying to install Ubuntu Desktop on the virtual machine, the screen would sometimes go black and at other times the ubuntu logo would pop up and trying to install but it would not install and it would end up freezing. This was resolved by changing the cores of the virtual machine from 2 to 4. After these 2 changes, ubuntu desktop was installed successfully on the virtual machine.

<h3>How are security and infrastructure interconnected?</h3><br/>
The two subjects are interconnected in the way that the security subject manages the security of the login platform, by implementing the security features authorization, authentication, password hashing and the use of tokens. The infrastructure subject makes it possible to host the application with Docker and to run the application via Ubuntu Desktop. 

