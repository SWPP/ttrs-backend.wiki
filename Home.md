# Introduction
**TTRS** is a time table recommendation service of *Seoul National University*

# API
## [[Student|RESTful-API-Specification:-Student]]
- **[[student/|RESTful-API-Specification:-Student#list-resource]]**
  - *get*: get student list
  - *post*: create new student
- **[[student/\<int:pk\>/|RESTful-API-Specification:-Student#instance-resource]]**
  - *get*: get the student
  - *put*: replace information of the student
  - *patch*: update information of the student
  - *delete*: delete the student 

## Crawler
**Note:** this api is only for the *admin users*
- **crawlers/**
  - *get*: get crawler list
  - *post*: create new crawler and start
- **crawlers/\<int:pk\>/**
  - *get*: get the crawler
  - *put/patch*: cancel the crawler
  - *delete*: delete the crawler
