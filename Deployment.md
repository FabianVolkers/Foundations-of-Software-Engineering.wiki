## Contents <!-- omit in TOC -->
- [Python App](#python-app)
  - [Preparing the virtual machine](#preparing-the-virtual-machine)
  - [Cloning from GitHub](#cloning-from-github)
  - [Gunicorn](#gunicorn)
  - [systemd](#systemd)
  - [Nginx](#nginx)
  - [Firewall](#firewall)
- [Static Websites (HTML/CSS/JavaScript)](#static-websites-htmlcssjavascript)
  - [Preparing the virtual machine](#preparing-the-virtual-machine-1)
  - [Cloning from GitHub](#cloning-from-github-1)
  - [Nginx](#nginx-1)
- [HTTPS](#https)

## Prerequisites <!-- omit in TOC -->
In order to deploy your app to a webserver, you need to make sure the following prerequisites are fulfilled.

1. Make sure the latest version you want to deploy is pushed to GitHub (or any other version control collaboration tool).
2. Make sure your webserver is running Ubuntu with at least LTS 16.04, preferably LTS 18.04.
3. When using python, have a requirements.txt file generated on your development machien by running `pip freeze > requirements.txt`. Push the requirements file to GitHub alongside your code

## Instructions <!-- omit in TOC -->
The right way to deploy your app will depend a bit on the technologies you are using in your project. 

### Python App
When deploying a Python app (build using e.g. Flask), following these steps should get you most of the way there. Most of this information is taken from this [medium article](https://medium.com/faun/deploy-flask-app-with-nginx-using-gunicorn-7fda4f50066a), I did however add steps that were missing and caused people to run into problems.

#### Preparing the virtual machine
1. Ensure your server has all the required python tools 
   ```bash
   sudo apt-get update
   sudo apt-get install python3-pip python3-dev
   ```
2. We also need to install a webserver on our virtual machine. We'll be using Nginx.
   ```bash
   sudo apt-get install nginx
   ```

Now that our virtual machine has the latest packages required for hosting our app. We can start deploying the code we wrote.

#### Cloning from GitHub
1. Clone your GitHub repository to your server and move it to the `/var/www` directory. Then change into the cloned folder (replace the url with your repository url):
   ```bash
   git clone https://github.com/FabianVolkers/Foundations-of-Software-Engineering.git foundations
   sudo mv foundations /var/www
   cd /var/www/foundations
   ```

2. Because we cannot clone our virtual environment with its installed python packages directly, we will need to create and activate a new virtual environment using 
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```
3. Now we use our previously generated `requirements.txt` file to install all the dependencies needed for our python app to run. Simply run `pip install -r requirements.txt`. If this command returns an error, have a look at the [issues page](https://github.com/FabianVolkers/Foundations-of-Software-Engineering/issues?q=is%3Aissue+label%3APython) to see if you can find a solution there.
   
#### Gunicorn
1. In addition to your requirements, we will install gunicorn to act as our WSGI Server (Web Server Gateway Interface). run `pip install gunicorn` to do so.
2. In your top level directory (where your venv folder resides) create a new file called `wsgi.py`. This file will be the entrypoint for your application and tell Gunicorn what to do. The contents of this file should look something like this (assuming your main python file is `app.py`)
   ```python
   from app import app

   if __name__ == "__main__":
      app.run()
   ```
3. To test your Gunicorn configuration, run `gunicorn --bind 0.0.0.0:5000 wsgi:app`. And visit http://localhost:5000. If you are working on a webserver without access to a browser you can use the curl command in a new terminal session to see if everything is up and running: `curl localhost:5000`. You should see your html being printed to stdout.

#### systemd
In order for your app to run whenever the server boots, you have to create a systemd unit file to turn your app into a service. 
1. Create a unit file within the `/etc/systemd/system` directory by running 
   ```bash
   sudo nano /etc/systemd/system/app.service
   ```
    your unit file should look very similar to this, replacing the username and paths at `User`, `WorkingDirectory`, `Environment`, and `ExecStart` with your own.
    ```
    [Unit]

    #  specifies metadata and dependencies

    Description=Gunicorn instance to serve myproject

    After=network.target

    # tells the init system to only start this after the networking target has been reached

    # We will give our regular user account ownership of the process since it owns all of the relevant files

    [Service]

    # Service specify the user and group under which our process will run.

    User=fabian_volkers

    # give group ownership to the www-data group so that Nginx can communicate easily with the Gunicorn processes.

    Group=www-data

    # We'll then map out the working directory and set the PATH environment variable so that the init system knows where our the executables for the process are located (within our virtual environment).

    WorkingDirectory=/var/www/foundations/src
    Environment="PATH=/var/www/foundations/src/venv/bin"

    # We'll then specify the commanded to start the service

    ExecStart=/var/www/foundations/src/venv/bin/gunicorn --workers 3 --bind unix:app.sock -m 007 wsgi:app

    # This will tell systemd what to link this service to if we enable it to start at boot. We want this service to start when the regular multi-user system is up and running:

    [Install]
    WantedBy=multi-user.target
    ```

2. We can now start the Gunicorn service we have just created and enable it for starting whenever the machine boots by running
    ```
    sudo systemctl start app
    sudo systemctl enable app
    ```
3. You should now see an automatically created file called `app.sock` in your project directory
    ```
    src
    |____ app.py
    |____ wsgi.py
    |____ venv
    |____ app.sock
    ```

#### Nginx
The final step in getting your Python app live is configuring nginx to listen to web traffic and respond with your app. For more detailed Nginx documentation, look at this repo's [Nginx page](Nginx.md) or go straight to the [official Nginx documentation](https://nginx.org/en/docs/).

1. Check out the default Nginx configuration located in `/etc/nginx`. The two directories relevant for us at the moment are `/etc/nginx/sites-available`, which holds all the configured sites, and `/etc/nginx/sites-enabled` which contains links to the active sites in the `sites-available` directory. This enables us to disable certain configurations without having to delete the whole configuration file.
2. We want to create a new configuration file for our app. To do this excecute the following
   ```bash
   sudo nano /etc/nginx/sites-available/app
   ``` 
3. We need a new server block with couple of directives in our configuration file. We want nginx to listen on port 80 (http traffic), and we need a server name which is either our domain name or the server's IP address. You can also use both or even supply multiple domain names
   ```Nginx
   server {
        listen 80;
        server_name www.example.com example.com 89.45.12.123;
    }
   ```
4. Next, we add a location block telling nginx what to do when a request comes in on a specific location. The root location (for when you go to example.com) is called "/" We want to configure nginx so it passes the request coming in on this location to our app which we have made available through the app.sock file created by gunicorn. If we add these directives our config file will look somehting like this:
   ```Nginx
    server {
        listen 80;
        server_name www.example.com example.com 89.45.12.123;

        location / {
            include proxy_params;
            proxy_pass http://unix:/var/www/foundations/src/app.sock;
        }
    }   
   ```
5. As mentioned above, the `sites-available` directory only holds the configuration files. In order to enable them we have to link our newly created file into the `sites-enabled` directory. This can be achieved by running
   ```bash
   sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled
   ```
6. Before we relax, we want to make sure there are no syntax errors in our configuration file. To do this simply run `sudo nginx -t`, if everything is correct you should see the following message printed to stdout
    ```bash
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful
    ```
7. We can now restart nginx to load our newly added configuration by running
   ```bash
   sudo systemctl restart nginx
   ```
   
#### Firewall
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
   
### Static Websites (HTML/CSS/JavaScript)
Hosting static files (HTML/CSS/JavaScript) requires significantly less configuration than the method above. It is often used in conjunction with the previous method for hosting static CSS files alongside your dynamic content.

If you want to deploy a fully static website follow the instructions in [step 1](#fully-static-websites), if you want to set up a `/static` route alongside your dynamic application, follow [step 2](#static-route-alongside-dynamic-application).

For more detailed Nginx documentation, look at this repo's [Nginx page](Nginx.md) or go straight to the [official Nginx documentation](https://nginx.org/en/docs/).

#### Preparing the virtual machine

We need to install a webserver on our virtual machine. We'll be using Nginx.
```bash
sudo apt-get install nginx
```

Now that Nginx is installed. We can start deploying the code we wrote.

#### Cloning from GitHub
1. Clone your GitHub repository to your server and move it to the `/var/www` directory. Then change into the cloned folder (replace the url with your repository url):
    ```bash
    git clone https://github.com/FabianVolkers/Foundations-of-Software-Engineering.git foundations
    sudo mv foundations /var/www
    cd /var/www/foundations
    ```
2. Change the permissions on your files so nginx will be able to access them.
    ```bash
    sudo chmod -R 755 /var/www/foundations
    ```
    
#### Nginx

1. Check out the default Nginx configuration located in `/etc/nginx`. The two directories relevant for us at the moment are `/etc/nginx/sites-available`, which holds all the configured sites, and `/etc/nginx/sites-enabled` which contains links to the active sites in the `sites-available` directory. This enables us to disable certain configurations without having to delete the whole configuration file.
2. We want to create a new configuration file for our app. To do this excecute the following
   ```bash
   sudo nano /etc/nginx/sites-available/example.com
   ``` 
3. We need a new server block with couple of directives in our configuration file. We want nginx to listen on port 80 (http traffic), and we need a server name which is either our domain name or the server's IP address. You can also use both or even supply multiple domain names
   ```Nginx
   server {
        listen 80;
        server_name www.example.com example.com 89.45.12.123;
    }
   ```
4. Next, we add a root directory where our index.html file lies. We also tell nginx to assume `/index`, `/index.html` or `/index.htm` when no filename is specified. This makes it so we can visit example.com instead of example.com/index.html.:
   ```Nginx
    server {
        listen 80;
        server_name www.example.com example.com 89.45.12.123;

        root /var/www/html;

        index index.html index.htm;

    }   
   ```
5. We now add our location block, to tell nginx what to do when requests come in at example.com.
      ```Nginx
    server {
        listen 80;
        server_name www.example.com example.com 89.45.12.123;

        root /var/www/html;

        index index.html index.htm;


        location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
                try_files $uri $uri/ =404;
        }
    }   
   ```
6. As mentioned above, the `sites-available` directory only holds the configuration files. In order to enable them we have to link our newly created file into the `sites-enabled` directory. This can be achieved by running
   ```bash
   sudo ln -s /etc/nginx/sites-available/app /etc/nginx/sites-enabled
   ```
7. Before we relax, we want to make sure there are no syntax errors in our configuration file. To do this simply run `sudo nginx -t`, if everything is correct you should see the following message printed to stdout
    ```bash
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
    nginx: configuration file /etc/nginx/nginx.conf test is successful
    ```
8. We can now restart nginx to load our newly added configuration by running
   ```bash
   sudo systemctl restart nginx
   ```

We should now be able to visit example.com or the servers IP address and see our html files being served.

### HTTPS