### ประเทศที่ใช้ภาษาอังกฤษมากสุด10อันดับ 
SELECT DISTINCT country.Name,country.Population FROM `city` 
INNER JOIN country ON city.CountryCode=country.Code
INNER JOIN countrylanguage ON country.Code=countrylanguage.CountryCode
WHERE countrylanguage.language="English"
ORDER BY country.Population DESC
LIMIT 10
