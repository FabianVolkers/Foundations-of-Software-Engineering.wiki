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