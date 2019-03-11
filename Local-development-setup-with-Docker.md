# Preprocess
install [Composer](https://getcomposer.org/doc/00-intro.md)

install [Docker](https://docs.docker.com/docker-for-mac/install/)

install [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git/)

# Initial setup 

** skip this and go to [Onboarding member](https://github.com/PRHC/segmentation/wiki/Local-development-setup-with-Docker#onboarding-member) if you're a onboarding member **

1. on ~/Sites directory, create a drupal project with composer
```
composer create-project drupal-composer/drupal-project:8.x-dev segmentation --no-interaction
```

2. on ~/Sites directory, clone docker container "docker4drupal"
```
git clone https://github.com/wodby/docker4drupal.git docker_drupal_server
```

3. remove .git folder in docker_drupal_server
```
rm -R docker_drupal_server/.git
```

4. copy everything in docker_drupal_server over to segmentation folder that was created from step 1.
```
cp -R docker_drupal_server segmentation
```

5. go to segmentation directory and open .env file in text editor (VS Code, sublime, etc)

6. edit the project name and base url
```
### PROJECT SETTINGS

PROJECT_NAME=segmentation
PROJECT_BASE_URL=segmentation.localhost
```

7. run docker container in terminal
```
docker-compose up -d
```

8. open browser and go to http://segmentation.localhost:8000

9. the Drupal site with docker is now up and running.

***

# Onboarding member

1. clone segmentation git repository under ~/Sites directory
```
git clone git@github.com:PRHC/segmentation.git segmentation
```

2. go to ~/Site/segmentation and run docker container in terminal
```
docker-compose up -d
```

3. install all composer dependencies 
```
composer install
```

4. open browser and go to http://segmentation.localhost:8000

5. synchronize Drupal configuration with Drush command
```
docker-compose exec php drush -r ./web cim -y
```

6. the Drupal site with docker is now up and running.

# Drush command
```
docker-compose exec php drush -r ./web [drush command]
```

# To install module
```
composer require drupal/[module_name]
```

***

## Reference documentation
* https://wodby.com/docs/stacks/drupal/local/#usage
* https://www.drupal.org/docs/develop/using-composer/using-composer-to-install-drupal-and-manage-dependencies
