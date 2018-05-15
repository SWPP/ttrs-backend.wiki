# TTRS app
```/ttrs/```
## [[Student|RESTful-API-Specification:-Student]]
- **[[students/|RESTful-API-Specification:-Student#list-resource]]**
  - *[[get|RESTful-API-Specification:-Student#get]]*: get student list
- **[[students/signup/|RESTful-API-Specification:-Student#create-resource]]**
  - *[[post|RESTful-API-Specification:-Student#post]]*: create new student
- **[[students/my/|RESTful-API-Specification:-Student#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Student#get-1]]*: get the student
  - *[[put|RESTful-API-Specification:-Student#put]]*: replace information of the student
  - *[[patch|RESTful-API-Specification:-Student#patch]]*: update information of the student
  - *[[delete|RESTful-API-Specification:-Student#delete]]*: delete the student 

## [[Course|RESTful-API-Specification:-Course]]
- **[[courses/|RESTful-API-Specification:-Course#list-resource]]**
  - *[[get|RESTful-API-Specification:-Course#get]]*: get course list
- **[[courses/\<int:pk\>/|RESTful-API-Specification:-Course#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Course#get-1]]*: get the course

## [[Lecture|RESTful-API-Specification:-Lecture]]
- **[[lectures/|RESTful-API-Specification:-Lecture#list-resource]]**
  - *[[get|RESTful-API-Specification:-Lecture#get]]*: get lecture list
- **[[lectures/\<int:pk\>/|RESTful-API-Specification:-Lecture#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Lecture#get-1]]*: get the lecture

## [[Evaluation|RESTful-API-Specification:-Evaluation]]
- **[[evaluations|RESTful-API-Specification:-Evaluation#list-resource]]**
  - *[[get|RESTful-API-Specification:-Evaluation#get]]*: get evaluation list
  - *[[post|RESTful-API-Specification:-Evaluation#post]]*: create new evaluation
- **[[evaluations/\<int:pk\>/|RESTful-API-Specification:-Evaluation#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Evaluation#get-1]]*: get the evaluation
  - *[[put|RESTful-API-Specification:-Evaluation#put]]*: replace the data of the evaluation
  - *[[patch|RESTful-API-Specification:-Evaluation#patch]]*: update the data of the evaluation
  - *[[delete|RESTful-API-Specification:-Evaluation#delete]]*: delete the evaluation
- **[[evaluations/\<int:pk\>/likeit/|RESTful-API-Specification:-Evaluation#like-it]]**
  - *[[get|RESTful-API-Specification:-Evaluation#get-2]]*: do 'like it' of the evaluation
  - *[[delete|RESTful-API-Specification:-Evaluation#delete-1]]*: cancel 'like it' of the evaluation

## [[MyTimeTable|RESTful-API-Specification:-MyTimeTable]]
- **[[my-time-tables/|RESTful-API-Specification:-MyTimeTable#list-resource]]**
  - *[[get|RESTful-API-Specification:-MyTimeTable#get]]*: get my time tables
  - *[[post|RESTful-API-Specification:-MyTimeTable#post]]*: create new my time table or overwrite existing my time table
- **[[my-time-tables/\<int:pk\>/|RESTful-API-Specification:-MyTimeTable#instance-resource]]**
  - *[[get|RESTful-API-Specification:-MyTimeTable#get-1]]*: get the my time table
  - *[[put/patch|RESTful-API-Specification:-MyTimeTable#putpatch]]*: update the my time table
  - *[[delete|RESTful-API-Specification:-MyTimeTable]]*: delete the my time table

## [[BookmarkedTimeTable|RESTful-API-Specification:-BookmarkedTimeTable]]
- **[[bookmarked-time-tables/|RESTful-API-Specification:-BookmarkedTimeTable#list-resource]]**
  - *[[get|RESTful-API-Specification:-BookmarkedTimeTable#get]]*: get bookmarked time tables
  - *[[post|RESTful-API-Specification:-BookmarkedTimeTable#post]]*: create new bookmarked time table
- **[[bookmarked-time-tables/\<int:pk\>/|RESTful-API-Specification:-BookmarkedTimeTable#instance-resource]]**
  - *[[get|RESTful-API-Specification:-BookmarkedTimeTable#get-1]]*: get the bookmarked time table
  - *[[put/patch|RESTful-API-Specification:-BookmarkedTimeTable#putpatch]]*: update the bookmarked time table
  - *[[delete|RESTful-API-Specification:-BookmarkedTimeTable]]*: delete the bookmarked time table

## [[ReceivedTimeTable|RESTful-API-Specification:-ReceivedTimeTable]]
- **[[received-time-tables/|RESTful-API-Specification:-ReceivedTimeTable#list-resource]]**
  - *[[get|RESTful-API-Specification:-ReceivedTimeTable#get]]*: get received time tables
- **[[received-time-tables/\<int:pk\>/|RESTful-API-Specification:-ReceivedTimeTable#instance-resource]]**
  - *[[get|RESTful-API-Specification:-ReceivedTimeTable#get-1]]*: get the received time table
  - *[[delete|RESTful-API-Specification:-ReceivedTimeTable]]*: delete the received time table
- **[[received-time-tables/\<int:pk\>/receive/|RESTful-API-Specification:-ReceivedTimeTable#receive]]**
  - *[[get|RESTful-API-Specification:-ReceivedTimeTable#get-2]]*: receive the time table

## [[TimeTables|RESTful-API-Specification:-TimeTables]]
- **[[time-tables/copy-to-my/|RESTful-API-Specification:-TimeTables#copy-to-my]]**
  - *[[post|RESTful-API-Specification:-TimeTables#post]]*: copy time table to my time table
- **[[time-tables/bookmark/|RESTful-API-Specification:-TimeTables#bookmark]]**
  - *[[post|RESTful-API-Specification:-TimeTables#post-1]]*: add time table to bookmarked time tables
- **[[time-tables/send/|RESTful-API-Specification:-TimeTables#send]]**
  - *[[post|RESTful-API-Specification:-TimeTables#post-2]]*: send time table to another user

## [[Semester|RESTful-API-Specification:-Semester]]
- **[[semesters/|RESTful-API-Specification:-Semester#list-resource]]**
  - *[[get|RESTful-API-Specification:-Semester#get]]*: get year, semester list

## [[College|RESTful-API-Specification:-College]]
- **[[colleges/|RESTful-API-Specification:-College#list-resource]]**
  - *[[get|RESTful-API-Specification:-College#get]]*: get college list
- **[[colleges/\<int:pk\>/|RESTful-API-Specification:-College#detail-resource]]**
  - *[[get|RESTful-API-Specification:-College#get-1]]*: get the college

## [[Department|RESTful-API-Specification:-Department]]
- **[[departments/|RESTful-API-Specification:-Department#list-resource]]**
  - *[[get|RESTful-API-Specification:-Department#get]]*: get department list
- **[[departments/\<int:pk\>/|RESTful-API-Specification:-Department#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Department#get-1]]*: get the department

## [[Major|RESTful-API-Specification:-Major]]
- **[[majors/|RESTful-API-Specification:-Major#list-resource]]**
  - *[[get|RESTful-API-Specification:-Major#get]]*: get major list
- **[[majors/\<int:pk\>/|RESTful-API-Specification:-Major#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Major#get-1]]*: get the major

## [[Recommend|RESTful-API-Specification:-Recommend]]
- **[[recommends/|RESTful-API-Specification:-Recommend#list-resource]]**
  - *[[get|RESTful-API-Specification:-Recommend#get]]*: get recommends

# Manager app
```/manager/```

**Note:** these API is only for the *admin users*

## [[Crawler|RESTful-API-Specification:-Crawler]]
- **[[crawlers/|RESTful-API-Specification:-Crawler#list-resource]]**
  - *[[get|RESTful-API-Specification:-Crawler#get]]*: get crawler list
  - *[[post|RESTful-API-Specification:-Crawler#post]]*: create new crawler and start
- **[[crawlers/\<int:pk\>/|RESTful-API-Specification:-Crawler#detail-resource]]**
  - *[[get|RESTful-API-Specification:-Crawler#get-1]]*: get the crawler
  - *[[put/patch|RESTful-API-Specification:-Crawler#putpatch]]*: cancel the crawler
  - *[[delete|RESTful-API-Specification:-Crawler#delete]]*: delete the crawler

## [[Table|RESTful-API-Specification:-Table]]
- **[[tables/|RESTful-API-Specification:-Table#list-resource]]**
  - *[[get|RESTful-API-Specification:-Table#get]]*: get counts of each tables
  - *[[post|RESTful-API-Specification:-Table#post]]*: delete all instances for given tables