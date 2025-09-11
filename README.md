<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br />

<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b>

<h2>List of Prerequisites</h2>

- Create Azure Virtual machine
- Enable IIS in Windows
- Install MySQL,set an username and password
- Open IIS and Enable: php_imap.dll, php_intl.dll, php_opcache.dl
- Install HeidiSQL

<h2>Installation Steps</h2>

<p>

<img width="821" height="595" alt="Screenshot 2025-09-01 210637" src="https://github.com/user-attachments/assets/c0bcc6be-3f51-41bb-953c-2f36dfd3bd0c" />
</p>
<p>
  This is the the screenshot to show that we have completed our prerequisites and we are ready to install osticket
</p>
<br />

<p>
<img width="528" height="566" alt="Screenshot 2025-09-01 212908" src="https://github.com/user-attachments/assets/f68b22f4-2e6e-4e42-b21e-6717bfd8ffbb" />
</p>
<p>
 Using HeidiSQL we create our database named "osTicket" 
  </p>
<br />

<p>
<img width="807" height="572" alt="Screenshot 2025-09-01 212825" src="https://github.com/user-attachments/assets/86cbfbf5-50b2-44b0-a6fa-743a1d00a098" />
  </p>
<p>
  We create our Admin account for our ticketing system and connect Osticket to our database, afterwards we click "Install Now"
    </p>
<br />

<p>
<img width="398" height="284" alt="Screenshot 2025-09-01 213010" src="https://github.com/user-attachments/assets/36060cdd-4829-47ca-9fde-7737159a8c52" />
  </p>
<p>
  This is showing me logging into the admin account I created
  </p>
<br />

<p>
  <img width="957" height="344" alt="Screenshot 2025-09-01 213046" src="https://github.com/user-attachments/assets/02b670fc-6ae4-446f-bf71-f0dd29b73bfa" />
  </p>
<p>
  This is the dashboard of the admin account after a successful login
