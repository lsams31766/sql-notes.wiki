SQL QUERY PRACTICE
JOINs, AGGREGATION and SUB QUERYS
From: https://sqlzoo.net/wiki/More_JOIN_operations

Schema
movie
<PK>id	title	yr	<FK>director	budget	gross
 
actor
<PK>id	name
 
casting
<PK><FK>movieid	<PK><FK>actorid	ord
--------------------------------------------------------------------
List the films where the yr is 1962 [Show id, title]

SELECT id, title
 FROM movie
 WHERE yr=1962
 
----------------------
Give year of 'Citizen Kane'.

SELECT yr from movie
where TITLE = 'Citizen Kane'

-----------------------
List all of the Star Trek movies, include the id, title and yr (all of these movies include the words Star Trek in the title). Order results by year.

SELECT id,title,yr FROM
movie WHERE title like '%Star Trek%'
ORDER BY yr

-----------------------
What id number does the actor 'Glenn Close' have?

SELECT id FROM actor
WHERE name = 'Glenn Close'

-----------------------
What is the id of the film 'Casablanca'

SELECT id FROM movie
WHERE title = 'Casablanca'

-----------------------
Obtain the cast list for 'Casablanca'.
what is a cast list?
Use movieid=11768, (or whatever value you got from the previous question)

SELECT name FROM actor
JOIN casting on id=actorid
WHERE movieid=11768

-----------------------
Obtain the cast list for the film 'Alien'

SELECT name FROM actor
JOIN casting on id=actorid
WHERE movieid = 
( SELECT id FROM movie where title = 'Alien')

    OR 

SELECT name FROM actor
JOIN casting on id=actorid
JOIN movie on movieid = movie.id
WHERE title = 'Alien'

-----------------------
List the films in which 'Harrison Ford' has appeared

SELECT title FROM movie
JOIN casting ON
movie.id=movieid
JOIN actor ON
actorid = actor.id
WHERE name='Harrison Ford'

-----------------------
List the films where 'Harrison Ford' has appeared - but not in the starring role. [Note: the ord field of casting gives the position of the actor. If ord=1 then this actor is in the starring role]

SELECT title FROM movie
JOIN casting ON
movie.id=movieid
JOIN actor ON
actorid = actor.id
WHERE name='Harrison Ford'
AND ord != 1

-----------------------
List the films together with the leading star for all 1962 films.

SELECT title,name FROM movie
JOIN casting ON
movie.id=movieid
JOIN actor ON
actorid = actor.id
WHERE yr=1962
AND ord = 1

-----------------------
Which were the busiest years for 'Rock Hudson', show the year and the number of movies he made each year for any year in which he made more than 2 movies.

SELECT yr, counter.count FROM
(
  SELECT yr, COUNT(*) as count FROM movie
  JOIN casting ON movie.id = movieid
  JOIN actor ON actor.id = actorid
  WHERE name = 'ROCK HUDSON'
  GROUP BY yr
) counter
WHERE counter.count > 2
ORDER BY counter.count

-----------------------
List the film title and the leading actor for all of the films 'Julie Andrews' played in.

SELECT title,name FROM movie
JOIN casting ON
movie.id=movieid
JOIN actor ON
actorid = actor.id
WHERE movieid in (
  SELECT movieid FROM casting
  WHERE actorid in 
  (
  SELECT id FROM actor WHERE
  name = 'Julie Andrews'
  )

-----------------------
Obtain a list, in alphabetical order, of actors who've had at least 15 starring roles.

SELECT name FROM actor
WHERE actor.id in (
  SELECT actorid  
  FROM casting
  WHERE ord= 1
  GROUP BY actorid
  HAVING COUNT( * ) > 14
)
ORDER by name

-----------------------
List all the people who have worked with 'Art Garfunkel'.

SELECT name from actor
JOIN casting ON
id = actorid
WHERE movieid IN
(
  SELECT movieid FROM casting
  JOIN actor ON
  id = actorid
  WHERE name = 'Art Garfunkel'
) AND name != 'Art Garfunkel'

