This is the same regardless of environment, the only difference will be the server you apply changes to.

1. In My Sites -> Network Admin -> Sites. Add New Site.

![Pasted image 20240708150411](https://github.com/chipex-biscuits/wiki/assets/903045/117643ad-f516-4d22-bc7b-88cb17d8169d)

2. Fill in form, at this point it will ask you to enter a subdomain instead of a normal domain.  Just put anything in for now as we will be changing this later.

![Pasted image 20240708150557](https://github.com/chipex-biscuits/wiki/assets/903045/ce0a2300-1bff-4571-be14-2100a9e72614)

3. Go back to the page in step 1 which shows the list of sites. Click edit next to the new site and then change it's domain to the final or proper domain name.

4. In our DNS settings, set up an A record for this new domain, pointing to our server, 13.43.188.8

5. Add the domain as a ServerAlias to the vhost conf on the actual server. Edit both conf files.
  - chipex.conf
  - chipex-le-ssl.conf
6. Refresh/re request SSL cert `sudo certbot` on the server, choose all domains and the Expand option.

7. If it's not already set up, in the wp-config.php file, add the following define
- `define("COOKIE_DOMAIN", $_SERVER["HTTP_HOST"] );`

