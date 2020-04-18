Welcome to the airdcpp-webclient wiki!

## Proxy server configuration

Proxying the request can make sense if you have multiple web applications (or an existing web site) and you want them to be accessible from internet from a single, standard port (access to less commonly used port numbers can be blocked in some public networks). Using a proxy server will also simplify certificate management if you want all your web applications to be accessible via HTTPS with a trusted certificate.

[Example nginx site config](https://github.com/airdcpp-web/airdcpp-webclient/wiki/nginx-proxy-configuration)
[Example apache site config](https://github.com/airdcpp-web/airdcpp-webclient/wiki/apache-proxy-configuration)