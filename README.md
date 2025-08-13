# Analyze-Twitch-Gaming-Data

/*
Start by getting a feel for the stream table and the chat table.

Select the first 20 rows from each of the two tables.

What are the column names? */
SELECT * 
FROM chat
LIMIT 20;

SELECT * 
FROM stream
LIMIT 20;

/* What are the unique games in the stream table? */

SELECT DISTINCT game
FROM stream;
/* What are the unique channels in the stream table? */

SELECT DISTINCT channel
FROM stream;

/* What are the most popular games in the stream table?

Create a list of games and their number of viewers using GROUP BY. */

SELECT game, COUNT(*)
FROM stream
GROUP BY game
ORDER BY COUNT(*) DESC;

/* Where are these LoL stream viewers located?

Create a list of countries and their number of LoL viewers using WHERE and GROUP BY. */

SELECT country, COUNT(*)
FROM stream
WHERE game = 'League of Legends'
GROUP BY country
ORDER BY COUNT(*) DESC;

/* The player column contains the source the user is using to view the stream (site, iphone, android, etc).

Create a list of players and their number of streamers. */

SELECT player, COUNT(*)
FROM stream
GROUP BY 1
ORDER BY 2;


ALTER TABLE stream
ADD COLUMN genre TEXT;
/* Create a new column named genre for each of the games.

Group the games into their genres: Multiplayer Online Battle Arena (MOBA), First Person Shooter (FPS), Survival, and Other. */
UPDATE stream
SET genre = CASE
  WHEN game = 'League of Legends' THEN 'MOBA'
  WHEN game = 'Dota 2' THEN 'MOBA'
  WHEN game = 'Heroes of the Storm' THEN 'MOBA'
  WHEN game = 'Counter-Strike: Global Offensive' THEN 'FPS'
  WHEN game = 'DayZ' THEN 'Survival'
  WHEN game = 'ARK: Survival Evolved' THEN 'Survival'
  ELSE 'Other'
END;
/*  Let’s write a query that returns two columns:

  1. The hours of the time column
  2. The view count for each hour
Lastly, filter the result with only the users in your country using a WHERE clause. */

SELECT time
FROM stream
LIMIT 10;

SELECT time,
   strftime('%S', time)
FROM stream
GROUP BY 1
LIMIT 20;

SELECT time, 
  strftime('%H', time), COUNT(strftime('%H', time))
FROM stream
WHERE country = 'US'
GROUP BY 1
ORDER BY COUNT(strftime('%H', time)) DESC;

/* The stream table and the chat table share a column: device_id.

Let’s join the two tables on that column. */

SELECT *
FROM stream
JOIN chat
  ON stream.device_id = chat.device_id;

