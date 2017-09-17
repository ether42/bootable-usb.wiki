#### Setup

On the rootfs:
```shell
apt-get install --no-install-recommends nginx-light
systemctl disable nginx
```

Avoid version number disclosure and setup logging, `/etc/nginx/nginx.conf`:
```
http {
  ...
  # avoid version number disclosure
  server_tokens off;
  # use sylosg
  error_log syslog:server=unix:/dev/log,nohostname;
  access_log syslog:server=unix:/dev/log,nohostname;
  ...
}
```
Note that even if nginx is configured to use syslog, it still needs `/var/log/nginx` (for the `error.log` file).

#### TLS

Refer to the initial [Let's Encrypt](Let's-Encrypt) setup.

Add a special URL to nginx's server configuration in order to authenticate the request:
```
server {
  listen 80 default_server;
  location ~ ^/\.well-known/acme-challenge/([-_a-zA-Z0-9]+)$ {
    default_type text/plain;
    return 200 "$1.<ACCOUNT_THUMBPRINT>";
  }
  location / {
    return 301 https://$host$request_uri;
  }
}
```
According to a [Certbot developper](https://community.letsencrypt.org/t/certbot-certonly-manual-not-removing-acme-challenge-token-after-successful-certificate-issuance/35329/2) it's safe to leave this here.

Issue the certificate (Let's Encrypt should support wildcard certifcates in [2018](https://letsencrypt.org/2017/07/06/wildcard-certificates-coming-jan-2018.html)):
```shell
acme.sh --stateless --issue --domain lorn.space --domain www.lorn.space --reloadcmd 'systemctl reload nginx'
```

Configure SSL as explained in [Let's Encrypt](Let's-Encrypt#ssl) and update the paths to the key, certificate and CA's certificate (it can be shared for all `server` blocks by putting it in the `http` block).

The configuration can be tested with:
```shell
nginx -t
```

#### Statistics

Under Debian, nginx is compiled with [ngx_http_stub_status_module](http://nginx.org/en/docs/http/ngx_http_stub_status_module.html) which allows to retrieve some poor statistics.

A possible configuration would be:
```
location ~ ^/nginx/stats/?$ {
  stub_status;
}
```
