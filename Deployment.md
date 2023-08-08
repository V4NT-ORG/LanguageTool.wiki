### ⚠️ LaungageTool Self-Hosted Version doesn't have Premium, If you want Premium just purchase their Premium Plan and support the developers. [Issue#5591](https://github.com/languagetool-org/languagetool/issues/5591) and [Issue#6750](https://github.com/languagetool-org/languagetool/issues/6750) Also, Currently there isn't a android app yet, But there is a iOS app... But it is outdated so just use the Browser Extensions for now to set your Custom URL. ⚠️

### Automatic Installs
```
https://github.com/WhateverItWorks/Watchtower
```

### €⁠20 [Hetzner Cloud](https://hetzner.cloud/?ref=eLtKhFK70n4h)
### [Cloudflare: 100% Green Renewal](https://blog.cloudflare.com/cloudflare-committed-to-building-a-greener-internet/)

### Deploy with Docker

```
apt install git
git clone https://github.com/WhateverItWorks/LanguageTool.git lang
cd lang
nano docker-compose.yml
docker-compose up -d
```

EXAMPLE NGINX
```
upstream language-tools {
  server 127.0.0.1:8010;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;
  
    server_name changethis;

    ssl_certificate /etc/letsencrypt/live/changethis/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/changethis/privkey.pem;
    ssl_trusted_certificate /etc/letsencrypt/live/changethis/chain.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
    ssl_stapling on;
    ssl_stapling_verify on;

    access_log /dev/null;
    error_log /dev/null;

        location / {
        # Restoring original visitor IPs (https://www.cloudflare.com/ips-v4)
        # - IPv4
        set_real_ip_from 103.21.244.0/22;
        set_real_ip_from 103.22.200.0/22;
        set_real_ip_from 103.31.4.0/22;
        set_real_ip_from 104.16.0.0/13;
        set_real_ip_from 104.24.0.0/14;
        set_real_ip_from 108.162.192.0/18;
        set_real_ip_from 131.0.72.0/22;
        set_real_ip_from 141.101.64.0/18;
        set_real_ip_from 162.158.0.0/15;
        set_real_ip_from 172.64.0.0/13;
        set_real_ip_from 173.245.48.0/20;
        set_real_ip_from 188.114.96.0/20;
        set_real_ip_from 190.93.240.0/20;
        set_real_ip_from 197.234.240.0/22;
        set_real_ip_from 198.41.128.0/17;

        # - IPv6
        # Restoring original visitor IPs (https://www.cloudflare.com/ips-v6)
        set_real_ip_from 2400:cb00::/32;
        set_real_ip_from 2606:4700::/32;
        set_real_ip_from 2803:f800::/32;
        set_real_ip_from 2405:b500::/32;
        set_real_ip_from 2405:8100::/32;
        set_real_ip_from 2a06:98c0::/29;
        set_real_ip_from 2c0f:f248::/32;

        real_ip_header CF-Connecting-IP;
        real_ip_recursive on;
        
        proxy_hide_header 'Access-Control-Allow-Origin';
        add_header 'Access-Control-Allow-Origin' '*';
        add_header 'Access-Control-Allow-Headers' 'Authorization,Accept,Origin,DNT,X-CustomHeader,Keep-Alive,User-Agent,
        X-Requested-With,If-Modified-Since,Cache-Control,Content-Type,Content-Range,Range';
        add_header 'Access-Control-Allow-Methods' 'GET,POST,OPTIONS,PUT,DELETE,PATCH';

        proxy_pass http://language-tools/;
        }

}

server {
    listen 80;
    listen [::]:80;
    server_name changethis;
    return 301 https://changethis$request_uri;
}
```

http://localhost:8010