Apache
======

The Apache HTTP Server is the world's most used web server (according to
Wikipedia). It is open source, mature and reliable.

To serve a Sulu website with Apache, you need to adapt your `hosts` file, create
a virtual host configuration file and restart your server.

Host Name Configuration
-----------------------

Add the domain of your site to the `hosts` file. Depending on your operating
system, this file can be found in different places:

* Unix: ``/etc/hosts``
* Windows: ``%SystemRoot%\System32\drivers\etc\hosts``

On a development machine, we could use the domain `sulu.lo` or `sulu.localhost` ("lo" stands for
"local"). Add that domain to the end of the `hosts` file:

.. code-block:: text

    # ...

    127.0.0.1  example.org

When you type the URL http://example.org in your browser, the browser will now
load the page from your computer.

.. note::

    You may need to restart your browser after changing the `hosts` file.

But before it works, we need to tell Apache what to do when that URL is loaded.

Virtual Host Configuration
--------------------------

Let's add the Apache configuration file for the `example.org` domain.
The example shows a common production ready virtual host using HTTPS via Letsencrypt
(requires ``mod_ssl`` and ``mod_headers``: ``a2enmod ssl headers``). It redirects all requests from HTTP to HTTPS and also forces
all future requests to HTTPS via the `Strict-Transport-Security` header.

Create the file ``/etc/apache2/sites-available/example.org.conf`` and enable it with
``a2ensite example.org``. On systems without ``sites-available`` (e.g. RHEL) use
``/etc/httpd/conf.d/example.org.conf``.

.. code-block:: apache

  <VirtualHost *:80>
      ServerName example.org

      # answer requests with an unknown Host header with 400 instead of redirecting them
      StrictHostCheck On

      Redirect permanent / https://example.org/
  </VirtualHost>

  <VirtualHost *:443>
      DocumentRoot "/var/www/example.org/public"
      ServerName example.org

      # answer requests with an unknown Host header with 400 instead of serving them
      # (protects e.g. password reset links from host header poisoning), requires Apache 2.4.49 or higher
      StrictHostCheck On

      # hosts Symfony accepts as one regular expression, see "Trusted Hosts" below (requires mod_env)
      SetEnv TRUSTED_HOSTS "^example\.org$"

      SSLEngine on
      # managed by Certbot
      SSLCertificateFile /etc/letsencrypt/live/example.org/fullchain.pem
      SSLCertificateKeyFile /etc/letsencrypt/live/example.org/privkey.pem
      Include /etc/letsencrypt/options-ssl-apache.conf

      <Directory "/var/www/example.org/public">
          Options Indexes FollowSymLinks
          AllowOverride All
          Require all granted
          # For Apache 2.2 instead of 'Require all granted' the following is needed:
          # Order allow,deny
          # Allow from all

          <IfModule mod_expires.c>
              ExpiresActive On
              ExpiresByType image/gif "access plus 1 year"
              ExpiresByType image/png "access plus 1 year"
              ExpiresByType image/svg+xml "access plus 1 year"
              ExpiresByType image/svg "access plus 1 year"
              ExpiresByType image/jpeg "access plus 1 year"
              ExpiresByType image/jpg "access plus 1 year"
              ExpiresByType image/avif "access plus 1 year"
              ExpiresByType image/webp "access plus 1 year"
              ExpiresByType image/x-icon "access plus 1 year"
              ExpiresByType image/vnd.microsoft.icon "access plus 1 year"
              ExpiresByType application/javascript "access plus 1 year"
              ExpiresByType text/javascript "access plus 1 year"
              ExpiresByType text/css "access plus 1 year"
              ExpiresByType font/woff2 "access plus 1 year"
              ExpiresByType font/woff "access plus 1 year"
              ExpiresByType font/eot "access plus 1 year"
              ExpiresByType font/ttf "access plus 1 year"
              ExpiresByType video/mp4 "access plus 1 year"
          </IfModule>

          <IfModule mod_headers.c>
              <filesMatch ".(ico|css|js|gif|webp|avif|jpe?g|png|svg|woff|woff2|eot|ttf|mp4)$">
                  Header set Cache-Control "public, max-age=31536000, immutable"
              </filesMatch>

              # recommended security headers
              # see: https://en.wikipedia.org/wiki/HTTP_Strict_Transport_Security
              Header set Strict-Transport-Security "max-age=15552000; preload"
              Header set X-Content-Type-Options "nosniff"
              Header set X-Frame-Options "sameorigin"
              Header set X-XSS-Protection "1; mode=block"
          </IfModule>

          <IfModule mod_deflate.c>
              AddOutputFilterByType DEFLATE text/html
              AddOutputFilterByType DEFLATE application/atom+xml
              AddOutputFilterByType DEFLATE application/javascript
              AddOutputFilterByType DEFLATE application/json
              AddOutputFilterByType DEFLATE application/rss+xml
              AddOutputFilterByType DEFLATE application/vnd.ms-fontobject
              AddOutputFilterByType DEFLATE application/x-font-opentype
              AddOutputFilterByType DEFLATE application/x-font-truetype
              AddOutputFilterByType DEFLATE application/x-font-ttf
              AddOutputFilterByType DEFLATE application/x-javascript
              AddOutputFilterByType DEFLATE application/xhtml+xml
              AddOutputFilterByType DEFLATE application/xml
              AddOutputFilterByType DEFLATE font/eot
              AddOutputFilterByType DEFLATE font/opentype
              AddOutputFilterByType DEFLATE font/otf
              AddOutputFilterByType DEFLATE font/truetype
              AddOutputFilterByType DEFLATE image/svg+xml
              AddOutputFilterByType DEFLATE image/vnd.microsoft.icon
              AddOutputFilterByType DEFLATE image/x-icon
              AddOutputFilterByType DEFLATE image/x-win-bitmap
              AddOutputFilterByType DEFLATE text/css
              AddOutputFilterByType DEFLATE text/javascript
              AddOutputFilterByType DEFLATE text/plain
              AddOutputFilterByType DEFLATE text/xml
          </IfModule>
      </Directory>
  </VirtualHost>

Check the configuration and reload Apache afterwards:

.. code-block:: bash

    apachectl configtest && systemctl reload apache2

On RHEL the service is called ``httpd``:

.. code-block:: bash

    apachectl configtest && systemctl reload httpd

.. note::
    For local development without certificates, remove the ``*:443`` virtual host
    and move its ``DocumentRoot``, ``StrictHostCheck``, ``SetEnv`` and ``<Directory>`` block into
    the ``*:80`` virtual host instead of the ``Redirect``.

.. note::
    ``StrictHostCheck`` only applies to the first virtual host of an address and port.
    With multiple sites on one server enable it globally in ``/etc/apache2/apache2.conf``
    (RHEL: ``/etc/httpd/conf/httpd.conf``).

.. note::
    It is a good practice to create a virtual host for each of your Sulu projects.
    They are separated by domain and you'll got full control on what you expose.

Trusted Hosts
-------------

``TRUSTED_HOSTS`` tells Symfony which hosts your application accepts, requests for any
other host are answered with ``400 Bad Request``. The password reset of the Sulu
administration is only available when it is configured.

The value is exactly one regular expression, not a comma-separated list. It has to match
every domain of your webspaces and of the administration. Combine multiple domains with ``|``:

.. code-block:: apache

    SetEnv TRUSTED_HOSTS "^(example\.org|www\.example\.org)$"

A value set in the virtual host takes precedence over the one in your ``.env`` files.

MAMP Pro
--------

In general you should configure your vHost like the `Apache`_ paragraph above describes it.

.. figure:: ../../img/sulu-mamp-pro-screen.jpg
	:align: center

.. include:: file-permissions.inc.rst
