I wanted the Angular application to use HTTPS protocol so I modified the angular.json file.

`... "serve": {
          ...
          "options": {
            "ssl": true
          }
..
} ...`

Now the application was running at https://localhost:4200/, but the connection was not secure. 
So I generated an SSL certificate using [OpenSSL](https://slproweb.com/products/Win32OpenSSL.html).

I created a [certificate.cnf](https://github.com/mzsb/Moviebase/blob/main/Moviebase.WebClient/ssl/certificate.cnf) file and generate cert like.

`openssl req -new -x509 -newkey rsa:2048 -sha256 -nodes -keyout localhost.key -days 3560 -out localhost.crt -config certificate.cnf`

The generated certificate was not yet trusted, so I imported it into the trusted root certification authorities (solely for development purposes) using the Certificate Manager Tool.

And I added it to the angular.json file.

`... "serve": {
          ...
          "options": {
            "ssl": true,
            "sslKey": "../../ssl/localhost.key",
            "sslCert": "../../ssl/localhost.crt",
          }
..
} ...`

### [Next Page](https://github.com/mzsb/Moviebase/wiki/Docker)




