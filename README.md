\# Linux Server Administration \& Nginx Reverse Proxy



\## Project Overview



This project demonstrates Linux server administration, SSH security, firewall configuration, and Nginx reverse proxy setup using Ubuntu on WSL2.



The project also implements HTTPS using a self-signed SSL certificate.



\## Technologies Used



\- Ubuntu Linux (WSL2)

\- Nginx

\- OpenSSH

\- UFW Firewall

\- OpenSSL

\- Python HTTP Server

\- Windows PowerShell



\## Project Structure



```text

linux-nginx-reverse-proxy/

│

├── configs/

│   ├── reverse-proxy.conf

│   ├── reverse-proxy-global.conf

│   └── 99-hardening.conf

│

├── screenshots/

│

├── README.md

└── .gitignore

```



\## 1. Linux Server Setup



Installed the required packages:



```bash

sudo apt install openssh-server nginx ufw curl -y

```



Started the services:



```bash

sudo service ssh start

sudo service nginx start

```



\## 2. SSH Security Configuration



Configured SSH key-based authentication.



Security settings:



```text

PubkeyAuthentication yes

PasswordAuthentication no

PermitRootLogin no

```



Configuration file:



`/etc/ssh/sshd\_config.d/99-hardening.conf`



Verified SSH configuration using:



```bash

sudo sshd -T

```



\## 3. Firewall Configuration



Configured UFW to allow only the required incoming ports:



| Port | Purpose |

|---|---|

| 22 | SSH |

| 80 | HTTP |

| 443 | HTTPS |



Commands:



```bash

sudo ufw default deny incoming

sudo ufw default allow outgoing

sudo ufw allow 22/tcp

sudo ufw allow 80/tcp

sudo ufw allow 443/tcp

sudo ufw enable

sudo ufw status

```



\## 4. Backend Server



Created a simple Python HTTP server to act as the backend application.



```bash

mkdir -p \~/nginx-lab

cd \~/nginx-lab



echo '<h1>Welcome to My Linux Server</h1><p>Nginx Reverse Proxy is Working!</p>' > index.html



python3 -m http.server 3000 --bind 127.0.0.1

```



Backend address:



`http://127.0.0.1:3000`



\## 5. Nginx Reverse Proxy



Configured Nginx to forward incoming requests to the Python backend.



Backend:



`http://127.0.0.1:3000`



Nginx listens on ports 80 and 443.



Configuration files:



\- `configs/reverse-proxy.conf`

\- `configs/reverse-proxy-global.conf`



\## 6. Gzip Compression



Enabled Gzip compression to reduce response size.



```nginx

gzip on;

gzip\_min\_length 100;

gzip\_types text/plain text/css application/json application/javascript text/xml application/xml;

```



\## 7. Caching



Configured Nginx proxy caching.



```nginx

proxy\_cache my\_cache;

proxy\_cache\_valid 200 10m;

```



Added cache headers:



```nginx

add\_header Cache-Control "public, max-age=600";

add\_header X-Cache-Status $upstream\_cache\_status;

```



Verified caching using:



```bash

curl -I http://localhost

```



Observed:



```text

X-Cache-Status: HIT

```



\## 8. Rate Limiting



Configured rate limiting:



```nginx

limit\_req\_zone $binary\_remote\_addr zone=api\_limit:10m rate=5r/s;

```



Applied:



```nginx

limit\_req zone=api\_limit burst=10 nodelay;

```



Tested using multiple requests.



Observed HTTP 200 responses and HTTP 503 responses after exceeding the configured request limit.



\## 9. SSL/TLS Configuration



Generated a self-signed SSL certificate using OpenSSL.



```bash

sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \\

\-keyout /etc/nginx/ssl/nginx-selfsigned.key \\

\-out /etc/nginx/ssl/nginx-selfsigned.crt \\

\-subj "/CN=localhost"

```



Enabled HTTPS using:



```nginx

listen 443 ssl;



ssl\_certificate /etc/nginx/ssl/nginx-selfsigned.crt;

ssl\_certificate\_key /etc/nginx/ssl/nginx-selfsigned.key;



ssl\_protocols TLSv1.2 TLSv1.3;

```



HTTP requests are redirected to HTTPS.



\*\*Note:\*\* A self-signed certificate is used for this local sandbox project. It is not a publicly trusted production certificate.



\## 10. Testing



Check Nginx configuration:



```bash

sudo nginx -t

```



Reload Nginx:



```bash

sudo service nginx reload

```



Test HTTPS:



```bash

curl -k -I https://localhost

```



Test HTTP redirect:



```bash

curl -I http://localhost

```



Test backend response:



```bash

curl -k https://localhost

```



\## 11. Security Notes and Limitations



\- SSH password authentication is disabled.

\- Root SSH login is disabled.

\- SSH public-key authentication is enabled.

\- UFW allows incoming connections on ports 22, 80, and 443.

\- Private SSH and SSL keys must never be committed to GitHub.

\- This project uses WSL2 as a learning sandbox. Its UFW configuration is not a substitute for production host or cloud firewall controls.

\- Production deployments should use a trusted SSL certificate and appropriate server hardening.



\## Conclusion



Successfully configured a Linux server environment with SSH security, UFW firewall rules, Nginx reverse proxy, Gzip compression, caching, rate limiting, and SSL/TLS termination.



This project demonstrates practical Linux server administration and basic web server security concepts.

