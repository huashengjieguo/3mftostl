# Preview
![3mf to stl](/website.png)

# Deployment
You can choose from two methods: a simple Python web server for quick deployment or Nginx for a more robust, production-ready setup.

---

### **Method 1: Using Python's Built-in HTTP Server**

1.  **Clone the repository**

    ```bash
    git clone https://github.com/huashengjieguo/3mftostl.git
    ```

2.  **Navigate to the project directory**
    Move into the directory that was just created.

    ```bash
    cd 3mftostl
    ```

3.  **Run the server**
    Execute the following command to start a server on port 80.

    ```bash
    python3 -m http.server 80
    ```
    *Note: Using port 80 may require administrative or root privileges. If you encounter a permission error, try using a different port, such as `8000` (`python3 -m http.server 8000`).*

Your website will be accessible at your server's IP address or `http://localhost`.

---

### **Method 2: Using Nginx**

This method is recommended for production environments due to Nginx's high performance and advanced features.

1.  **Clone the repository to a web directory**

    ```bash
    git clone https://github.com/huashengjieguo/3mftostl.git
    ```

2.  **Create an Nginx configuration file**
    Create a new server block configuration file.

    ```bash
    sudo nano /etc/nginx/sites-available/your-site-name.conf
    ```

3.  **Add the configuration content**
    Paste the following configuration into the file. Replace `your-site-name.com` with your domain and `your-site-name` with the directory name from the previous step.

    ```nginx
    server {
        listen 80;
        listen [::]:80;
        server_name your-site-name.com [www.your-site-name.com](https://github.com/huashengjieguo/3mftostl.git);

        root /var/www/your-site-name;
        index index.html index.htm;

        location / {
            try_files $uri $uri/ =404;
        }
    }
    ```

4.  **Enable the configuration and restart Nginx**
    Create a symbolic link to activate the configuration, test for errors, and restart the Nginx service.

    ```bash
    sudo ln -s /etc/nginx/sites-available/your-site-name.conf /etc/nginx/sites-enabled/
    sudo nginx -t
    sudo systemctl restart nginx
    ```

Your website is now deployed and will be live at your specified domain name.