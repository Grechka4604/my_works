1. Create table
```
CREATE TABLE clients (
    id SERIAL PRIMARY KEY,
    first_name VARCHAR(64) NOT NULL,
    last_name VARCHAR(64) NOT NULL,
    age INTEGER CHECK (age BETWEEN 1 AND 100),
    gender CHAR(1) CHECK (gender IN ('м', 'ж'))
)
```


2. Insert data
```
INSERT INTO clients (first_name, last_name, age, gender) VALUES
('Владимир','Петрова',9,'м'),
('Валентина','Васильев',80,'м'),
('Сергей','Михайлов',88,'ж'),
('Георгий','Максимов',95,'ж'),
('Павел','Сидоров',16,'м'),
('Сергей','Сидоров',6,'м'),
('Татьяна','Петрова',40,'ж'),
('Игорь','Сидоров',87,'ж'),
('Владимир','Фёдорова',8,'м'),
.....
```

3. Query without index
```
SELECT *
FROM clients
WHERE age BETWEEN 16 AND 65
```
Query complete 00:00:00.263

4. Create index
```
CREATE INDEX age_index ON clients (age)
```

5. Query with index
Query complete 00:00:00.127

**Conclusion**
применение индекса кратно ускорило скорость выборки данных