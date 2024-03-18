# Project aims

This project was created as a way for me to explore personal interests in web technologies. The app could be called an apple notes clone at a very early stage. So far basic note functionality, very basic sharing functionality and real time shared updates have been implemented.

My main goal with this application is not to create a fully functioning apple notes clone, but to create a minimum viable product, and then continue exploring things around the application like testing frameworks, learning vue best practices, setting up deployment pipelines (with a view to CI/CD) and architecting AWS services.

The project only has a couple of weeks worth of dev time at the time of writing, but I have been looking into cypress test framework and have implemented real time updates using symfony mercure connector.

# Installation

I have been using docker compose to serve the application during development which I can give out on request.

To set up the app you will need to run the following: 
* composer install
* create the db schema using doctrine commands
* run the doctrine migrations
* run project fixtures to set up test users

# Project road map

As mentioned in the aims I don't plan to continue to push the actual functionality of the app in the near future. Here is a list of features and updates I would like to add in the future.

## General
* Updating everything! PHP, symfony and vue are out of date as I initialised the project 2 years ago and only started working on it again recently.

## Vue
* Integrating Vuex or some sort of state management for vue and refactoring the note save functionality to update things based off watching local storage
* Checking out the possibility of using server side rendering like Nuxt
* Updating to use Typescript

## Deployment
* Setting up pipeline to run all tests and linting - convert repo to only accept pull requests
* Tidying up
* * Adding logging
* * Increased coverage in test suite and focus on error handling
* * Secret management using symfony secrets component
* Creating secure functioning EC2 instances of the application
