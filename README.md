# World-Life-Expectancy


Data Cleaning
Identifying Duplicates
No country should have a duplicated year in this data set
```sql
#identifying duplicated values
SELECT *
FROM
	(
	SELECT 
			row_id, 
			country, 
			year, 
			ROW_NUMBER() OVER(PARTITION BY country, year, ORDER BY country) AS row_num
	FROM world_life_expectancy
	) AS dupe_finder
WHERE row_num > 1
;

#deleting the duplicated values
DELETE FROM world_life_expectancy
WHERE row_id IN (
		SELECT row_id
		FROM
			(
			SELECT 	
				row_id,
				country, 
				year,
				(ROW_NUMBER() OVER(PARTITION BY country, year ORDER BY country)) as row_num
			FROM world_life_expectancy
			) AS duplicate_check
		WHERE row_num > 1
		)
;
```
Filling Blank Values
I used the `Country` column to fill missing values in the `Status` column by substituting them with existing values from other rows in the same country
```sql
#identifying blank cells
SELECT *
FROM world_life_expectancy
WHERE status = ''
;

#identifying countries that have a status of 'Developing'
SELECT DISTINCT(country)
FROM world_life_expectancy
WHERE status = 'Developing'
;

#updating the table to replace the blank values with 'Developing'
UPDATE world_life_expectancy t1
JOIN world_life_expectancy t2
	ON t1.country = t2.country
SET t1.status = 'Developing'
	WHERE t1.status = ''
    AND t2.status <> ''
    AND t2.status = 'Developing'
;

#updating the table to replace the blank values with 'Developed'
UPDATE world_life_expectancy t1
JOIN world_life_expectancy t2
	ON t1.country = t2.country
SET t1.status = 'Developed'
	WHERE t1.status = ''
    AND t2.status <> ''
    AND t2.status = 'Developed'
;
```
I identified a missing value in the `Life Expectancy` column for Afghanistan. There was a clear trend in the data showing that life expectancy generally increased over the years. Although I could have estimated the missing value by calculating the average of the preceding and following years, I chose to leave it and turn it into a null value instead. My reasoning was that, while interpolation may seem reasonable, it could introduce inaccuracies. For example, an unexpected event such as a pandemic or another significant health crisis could have affected life expectancy during that year, making the true value differ from the surrounding trend. Leaving the value as null avoids introducing a potentially misleading estimate into the dataset.
```sql
SELECT *
FROM world_life_expectancy
WHERE `Life expectancy` = '' OR `Life expectancy` IS NULL
; 

UPDATE world_life_expectancy
SET `Life expectancy` = NULL
WHERE `Life expectancy` = ''
;
```
Exploratory  Data Analysis
