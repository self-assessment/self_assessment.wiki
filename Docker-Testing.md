Easy way is to create a `docker-compose.yml` file within the repository containing:

```yaml
version: "3.2"

services:
    drupal:
        image: drupal:7.66-apache
        ports:
          - "8080:80"
        volumes:
          - ./:/var/www/html/sites/all/modules/custom/self_assessment/
          - drupal_modules:/var/www/html/modules
          - drupal_profiles:/var/www/html/profiles
          - drupal_themes:/var/www/html/themes
          - drupal_sites:/var/www/html/sites

volumes:
    drupal_modules:
    drupal_profiles:
    drupal_themes:
    drupal_sites:
```