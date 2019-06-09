# hsvdotbeer

[![Build Status](https://travis-ci.org/hsv-dot-beer/hsvdotbeer.svg?branch=master)](https://travis-ci.org/hsv-dot-beer/hsvdotbeer)
[![Built with](https://img.shields.io/badge/Built_with-Cookiecutter_Django_Rest-F7B633.svg)](https://github.com/agconti/cookiecutter-django-rest)

Collate ALL the Huntsville beers. Check out the project's [documentation](http://hsv-dot-beer.github.io/hsvdotbeer/).

# Prerequisites

- [Docker](https://docs.docker.com/docker-for-mac/install/)
# Initialize the project

Start the dev server for local development:

```bash
docker-compose up
```

Create a superuser to login to the admin:

```bash
docker-compose run --rm web ./manage.py createsuperuser
```


# Continuous Deployment

Deployment automated via Heroku. When builds pass on the master branch, Heroku will catch the webhook from GitHub and automatically deploy.