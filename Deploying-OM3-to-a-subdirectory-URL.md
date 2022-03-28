In this example, we will be deploying to ht<span>tps://</span>oceansmap.com/**client_subdomain**

1. Add the subdirectory path to the [CircleCI Environment Variables](https://app.circleci.com/settings/project/github/asascience/oceansmap-3/environment-variables).  
_ex: `REACT_APP_SUBDIRECTORY_${CLIENT_NAME}` = client_subdomain_


2. Add this NGINX config where required.  
_For `oceansmap.com`, the nginx conf file is located on `comt.asa.rocks`, `/etc/nginx/conf.d/2_oceansmap.com.conf`_  
_For `dev.oceansmap.com`, the nginx conf file is located on `comt.asa.rocks`, `/etc/nginx/conf.d/2_dev.oceansmap.com.conf`_  

```
location /client_subdomain/ {
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Scheme $scheme;
        proxy_set_header X-Script-Name /client_subdomain;
        proxy_set_header Host $http_host;
        proxy_pass_request_headers on;
        proxy_redirect off;

        proxy_pass http://${LOCATION}/;
    }
```
Where `${LOCATION}` = Server location + the exposed port if needed.  
_ex: localhost:3000_


3. Test NGINX config with `sudo nginx -t`.  
4. If successful, then reload the NGINX service with `sudo nginx -s reload`