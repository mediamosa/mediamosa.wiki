## Getting started with MediaMosa

### Getting MediaMosa
* Download our source code [here](http://mediamosa.org/downloads)
* Extract it to your web directory (typically /var/www/your-site or /srv/www/your-site).

### Requirements
* Standard LAMP will work fine. MediaMosa only works with MySQL databases, including variants like MariaDB.

### Installing MediaMosa
* Install LUA 5.1 (Higher version might work fine, but is untested) (required).
* Install lpeg plugin for LUA (lua-lpeg) (required)
* Install ffmpeg (required)
* Follow the [Drupal 7 installation guide](https://www.drupal.org/documentation/install) (MediaMosa is an Drupal distribution).
  * Choose the correct installation profiel during Drupal install to initiate the MediaMosa installation.

During installation of our installation profiel, MediaMosa will check your server setup and display warnings when your setup is incomplete. Some of the warnings will halt the installation until they are fixed.