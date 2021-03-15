This document define the frontend of Kivako application

# SERVER DISCRIPTION AND APPLICATION STATUS FRONTEND

The server is currently running on quite a basic server configuration.  Available are two cores of processing power and 4 gigabytes of working memory. Both the frontend and backend part of the application are running on the same server. . The frontend is being run by a Nginx server (https://www.nginx.com/) as a nginx service. folder Kivako-App folder contains the frontend. There are also three additional files in the /home/unitandem folder: emailServer.sh, extract-build.sh and unitandem.service. The first stores the email server password which should never be included in a git path and must always remain separate from the frontend git folder structure. The second file contains simple commands that automatically build the frontend application, located in /home/unitandem/Kivako-App and store it in the appropriate location where Nginx reads the current frontend html configuration (in our case this is the /var/www/html folder. 

# a.	UPDATE THE FRONTEND:

To update the frontend, open a remote terminal session on the server. Change the working directory to the /home/unitandem/Kivako-App. Git pull the wanted changes to the local folder or create changes locally. Make sure that the Local-Test-Environment constant in the constants file set to false. If new npm moduls were installed, run sudo npm install. Then change the working directory again to /home/unitandem and run the command sudo ./extract-build.sh. It must be run with root privileges as we are copying files to the /var/www folder. Finally restart the nginx server with the command sudo systemctl restart nginx. The changes should now be visible. If they are not, first try clearing your local browser cache before proceeding with any other debug steps.
 
# b.	STOP FRONTEND:

       To stop the frontend, run sudo systemctl stop nginx.
