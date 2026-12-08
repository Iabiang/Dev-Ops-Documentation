# Nginx Configuration

## Nginx Configuration for UAT Server

### Steps needed for nginx configuration file:

### 1. Update and Install Nginx:
```
sudo apt update && sudo apt install nginx
```
### 2. Navigate to the following location:
```
cd /etc/nginx/sites-available
```

### 3. Open the Configuration File (default)

```
sudo nano default
```
Here's an example of how the default configuration file looks like:
```bash
# Default server configuration
#
#server {
#       listen 80 default_server;
#       listen [::]:80 default_server;
.
.
.
#       server_name _;

#       location / {
                # First attempt to serve request as file, then
                # as directory, then fall back to displaying a 404.
#               try_files $uri $uri/ =404;
#       }
```
### 4. Changes needed to make in the `default` file:

In the Default server configuration section uncomment the following lines:

```bash
# Default server configuration
#
server {
        listen 80 default_server;
        listen [::]:80 default_server;
```
In the `server_name_;` section uncomment and add the following lines:
```bash
    server_name _;

    location / {
            # First attempt to serve request as file, then
            # as directory, then fall back to displaying a 404.
            # try_files $uri $uri/ =404;
            proxy_pass http://[ip_address]:7000/;
            proxy_buffering off;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-Host $host;
            proxy_set_header X-Forwarded-Port $server_port;
    }
```
*NOTE :* Make sure to replace `[ip_address]` with the actual IP address of the server or service you want to proxy requests to.

### 5. Test the configuration for syntax errors :

After adding this configuration to your Nginx server block, test the configuration for syntax errors using:

```bash
sudo nginx -t
```
### 6. Apply the new configuration
If the test is successful,y ou can either restart or reload Nginx to apply the new configuration:
```
sudo systemctl restart nginx
```
OR

```
sudo systemctl reload nginx
```

## Nginx Configuration for Server that has an SSL certificate

### 1. Install Nginx:
```
sudo apt install nginx
```

### 2. Download the Let’s Encrypt Client

Update server :
```
apt-get update
```
Download the Let’s Encrypt client, certbot
```
sudo apt-get install certbot
```
```
apt-get install python3-certbot-nginx
```
### 3. Set Up NGINX
Create a file in the `/etc/nginx/conf.d` directory named domain‑name.conf.

*NOTE: The SSL name used here is `simdemo.sonicbolt.com.conf`. Change accordingly as needed*

```
sudo nano simdemo.sonicbolt.com.conf
```
Add the following lines in the `simdemo.sonicbolt.com.conf` file 

Specify your domain name (and variants, if any) with the server_name directive:

```bash
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    root /var/www/html;
    server_name simdemo.sonicbolt.com.conf;
}
```
*NOTE: Certbot can automatically configure NGINX for SSL/TLS. It looks for and modifies the server block in your NGINX configuration that contains a server_name directive with the domain name you’re requesting a certificate for.*

### 4. Test the configuration for syntax errors :

After adding this configuration to your Nginx server block, test the configuration for syntax errors using:

```bash
sudo nginx -t
```
### 5. Apply the new configuration

If the test is successful,you can either restart or reload Nginx to apply the new configuration:
```
sudo systemctl restart nginx
```
OR

```
sudo systemctl reload nginx
```
### 6. Obtain the SSL/TLS Certicate

The NGINX plug‑in for certbot takes care of reconfiguring NGINX and reloading its configuration whenever necessary.

1. Run the following command to generate certificates with the NGINX plug‑in:
    ```
    sudo certbot --nginx -d simdemo.sonicbolt.com
    ```
2. Respond to prompts from certbot to configure your HTTPS settings accordingly. 

    When certificate generation completes, NGINX reloads with the new settings. certbot generates a message indicating that certificate generation was successful and specifying the location of the certificate on your server.

    The following messaged will be displayed.

    ```less
    Congratulations! You have successfully enabled https://simdemo.sonicbolt.com and https://simdemo.sonicbolt.com

    -------------------------------------------------------------------------------------
    IMPORTANT NOTES: 

    Congratulations! Your certificate and chain have been saved at: 
    /etc/letsencrypt/live/simdemo.sonicbolt.com/fullchain.pem 
    Your key file has been saved at: 
    /etc/letsencrypt/live/simdemo.sonicbolt.com//privkey.pem
    Your cert will expire on 2017-12-12.
    ```
### 7. SSL Configuration for simdemo.sonicbolt.com.  
Now if we look at the `simdemo.sonicbolt.com.conf` configuration file certbot will have modified it:
```bash
server {
#    root /var/www/html;
    server_name simdemo.sonicbolt.com;

    listen [::]:443 ssl ipv6only=on; # managed by Certbot
    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/simdemo.sonicbolt.com/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/simdemo.sonicbolt.com/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
    location / {
       proxy_pass http://10.10.0.134:7000/;
       proxy_buffering off;
       proxy_set_header X-Real-IP $remote_addr;
       proxy_set_header X-Forwarded-Host $host;
       proxy_set_header X-Forwarded-Port $server_port;
   }
}
server {
    if ($host = simdemo.sonicbolt.com) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80 default_server;
    listen [::]:80 default_server;
    server_name simdemo.sonicbolt.com;
    return 404; # managed by Certbot


}
```
### 8. Automatically Renew Let’s Encrypt Certificates

Let’s Encrypt certificates expire after 90 days. Add a cron job to an existing crontab file to to renew your certificates automatically.

1. Open the crontab file.

    ```
    crontab -e
    ```
2. Add the certbot command to run daily.
    ```
    0 12 * * * /usr/bin/certbot renew --quiet
    ```
   * This command runs every day at noon. 
   * The command checks to see if the certificate on the server will expire within the next 30 days, and renews it if so. 
   * The `--quiet` directive tells certbot not to generate output.

3. Save and close the file. All installed certificates will be automatically renewed and reloaded.

---

# Manage the Nginx service

### 1. Start Nginx:

To start the Nginx service, use the following command:

```
sudo systemctl start nginx
```
### 2. Stop Nginx:

To stop the Nginx service, use the following command:

```
sudo systemctl stop nginx
```

### 3. Restart Nginx:

To restart the Nginx service, use the following command:
```
sudo systemctl restart nginx
```
### 4. Reload Nginx:

To apply configuration changes without stopping the service, use the following command:

```
sudo systemctl reload nginx
```
### 5. Enable Nginx at Boot:

To configure Nginx to start automatically when the system boots, use the following command:

```
sudo systemctl enable nginx
```
### 6. Disable Automatic Startup:

To prevent Nginx from starting automatically at boot, use the following command:

```
sudo systemctl disable nginx
```
### 7. Check the Status of Nginx:

To view the current status of the Nginx service, use the following command:

```
sudo systemctl status nginx
```
This command will display information about whether Nginx is running, any errors, and the last time it was started or stopped.

### 8. View Nginx Logs:

You can view Nginx logs to monitor server activity and troubleshoot issues. The main access and error logs are often located in `/var/log/nginx/`.

* Access log:

    ```
    sudo tail -f /var/log/nginx/access.log
    ```
* Error log:

    ```
    sudo tail -f /var/log/nginx/error.log
    ```