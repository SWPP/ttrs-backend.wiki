# Introduction
**TTRS** is a time table recommendation service of *Seoul National University*

# API
## [[Student|RESTful-API-Specification:-Student]]
- **[[student/|RESTful-API-Specification:-Student#list-resource]]**
  - *[[get|RESTful-API-Specification:-Student#get]]*: get student list
  - *[[post|RESTful-API-Specification:-Student#post]]*: create new student
- **[[student/\<int:pk\>/|RESTful-API-Specification:-Student#instance-resource]]**
  - *[[get|RESTful-API-Specification:-Student#get-1]]*: get the student
  - *[[put|RESTful-API-Specification:-Student#put]]*: replace information of the student
  - *[[patch|RESTful-API-Specification:-Student#patch]]*: update information of the student
  - *[[delete|RESTful-API-Specification:-Student#delete]]*: delete the student 

## Crawler
**Note:** this api is only for the *admin users*
- **crawlers/**
  - *get*: get crawler list
  - *post*: create new crawler and start
- **crawlers/\<int:pk\>/**
  - *get*: get the crawler
  - *put/patch*: cancel the crawler
  - *delete*: delete the crawler
