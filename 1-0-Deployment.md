## Contents <!-- omit in TOC -->
- [Prerequisites](#prerequisites)
- [Technologies](#technologies)
  - [Flask](#flask)
  - [Static Website](#static-website)
- [Firewall](#firewall)
- [HTTPS](#https)

## Prerequisites
In order to deploy your app to a webserver, you need to make sure the following prerequisites are fulfilled.

1. Make sure the latest version you want to deploy is pushed to GitHub (or any other version control collaboration tool).
2. Make sure your webserver is running Ubuntu with at least LTS 16.04, preferably LTS 18.04.
3. When using python, have a requirements.txt file generated on your development machien by running `pip freeze > requirements.txt`. Push the requirements file to GitHub alongside your code.
4. Clone your GitHub repository to your server and move it to the `/var/www` directory. Then change into the cloned folder (replace the url with your repository url):
   ```bash
   git clone https://github.com/FabianVolkers/Foundations-of-Software-Engineering.git foundations
   sudo mv foundations /var/www
   ```

## Instructions <!-- omit in TOC -->
The right way to deploy your app will depend a bit on the technologies you are using in your project. Each of the technologies have their own pages in this wiki linked below.

## Technologies
### Flask
Detailed information on how to deploy a Flask app with Gunicorn and Nginx can be found [here](1-1-Flask-and-Gunicorn.md).

### Static Website
Detailed information on how to deploy a static website using Nginx can be found [here](1-2-Static-Websites.md).

## Firewall
In order to enable access to our virtual machine from the internet, we have to set up and configure a firewall to allow http(s) traffic to nginx but not allow anything that would put our server at risk. For this we will be using a piece of software called uncomplicated firewall(ufw).
1. Check if ufw is installed by running 
   ```
   sudo ufw status
   ```
   If you get the response `Status: inactive`, proceed to step 2, otherwise install the firewall:
   ```
   sudo apt-get install ufw
   ```
2. To enable traffic to nginx on ports 80 (http) and 443 (https) run 
   ```bash
   sudo ufw allow 'Nginx Full'
   ```
   In order for our server to remain accessible through your terminal via ssh, it is vital that we tell ufw about this: 
   ```bash
   sudo ufw allow ssh
   ```
3. All that remains is running enabling the firewall with our new rules. Type 'y' and hit enter upon seeing prompt below.
   ```bash
   sudo ufw enable
   Command may disrupt existing ssh connections. Proceed with operation (y|n)?
   ```
4. Verify everything worked by running `sudo ufw status` again. You should see output similar to this:
   ```bash
    Status: active
    To                         Action      From
    --                         ------      ----
    22/tcp                     ALLOW       Anywhere                  
    Nginx Full                 ALLOW       Anywhere                  
    22/tcp (v6)                ALLOW       Anywhere (v6)             
    Nginx Full (v6)            ALLOW       Anywhere (v6)  
   ```
5. You should now be able to enter your virtual machines public ip address in a browser and see your app running live
   
## HTTPS

