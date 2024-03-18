This project was created as a way for me to explore personal interests in web technologies. The app could be called an Apple Notes clone at a very early stage. So far basic note functionality, very basic sharing functionality, and real-time shared updates have been implemented.

My main goal with this application is not to create a fully functioning Apple Notes clone, but to create a minimum viable product, and then continue exploring things around the application like testing frameworks, learning Vue best practices, setting up deployment pipelines (with a view to CI/CD), and architecting AWS services.

The project only has a couple of weeks' worth of dev time at the time of writing, but I have been looking into Cypress test framework and have implemented real-time updates using Symfony Mercure connector.

# Installation

I have been using Docker Compose to serve the application during development which I will share in a separate repository. The set up I have been using is to put `sharepad/` folder on the same level as `docker_dev/` but with small edits to the `docker-compose.yml` you can mount the project from wherever you have it saved.


### Symfony App Initialisation

Install the project dependencies
```
composer install
```

Initialise the db schema
```
php bin/console doctrine:schema:create
```
Run the migrations to further set up data structures
```
php bin/console doctrine:migrations:migrate
```
Load up local test user for aid in development
```
php bin/console doctrine:fixtures:load
```

### Vue App Initialisation

Install npm packages
```
npm install
```

Run the vue app
```
npm run watch
```
### Testing

To open cypress test suite
```
npx cypress open
```

See an example image [showing a working spec](https://pasteboard.co/9o48aWdV2buP.png)


# Project Roadmap

As mentioned in the aims I don't plan to continue to push the actual functionality of the app in the near future. Here is a list of features and updates I would like to add in the future.

## General
* Updating everything! PHP, Symfony, MySql and Vue are out of date. I initialized the project 2 years ago and only started working on it again recently.

## Vue
* Integrating Vuex or some sort of state management for Vue and refactoring the note save functionality to update things based on watching local storage
* Checking out the possibility of using server-side rendering like Nuxt
* Updating to use Typescript

## Deployment
* Setting up a pipeline to run all tests and linting - convert repo to only accept pull requests
* Tidying up
  * Adding logging
  * Increased coverage in the test suite and focus on error handling
  * Secret management using Symfony Secrets component
* Creating secure functioning EC2 instances of the application

Other topics I would like to use the app to play with are
* Kubernetes
* Serverless / Lambda functions
* Microservices - Would swapping Symfony out for another implementation of the API with the same routes be possible
* Machine learning
