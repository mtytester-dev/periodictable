camper: /project$ ls
atomic_mass.txt
camper: /project$ psql --username=freecodecamp --dbname=periodic_table
psql (12.22 (Ubuntu 12.22-0ubuntu0.20.04.4))
Type "help" for help.

periodic_table=> ls
periodic_table-> \d
             List of relations
 Schema |    Name    | Type  |    Owner     
--------+------------+-------+--------------
 public | elements   | table | freecodecamp
 public | properties | table | freecodecamp
(2 rows)

periodic_table-> \c
You are now connected to database "periodic_table" as user "freecodecamp".
periodic_table-> SELECT * FROM elements;
ERROR:  syntax error at or near "ls"
LINE 1: ls
        ^
periodic_table=> SELECT * FROM elements;
 atomic_number | symbol |   name    
---------------+--------+-----------
             1 | H      | Hydrogen
             2 | he     | Helium
             3 | li     | Lithium
             4 | Be     | Beryllium
             5 | B      | Boron
             6 | C      | Carbon
             7 | N      | Nitrogen
             8 | O      | Oxygen
          1000 | mT     | moTanium
(9 rows)

periodic_table=> SELECT * FROM properties;
 atomic_number |   type    |  weight   | melting_point | boiling_point 
---------------+-----------+-----------+---------------+---------------
             1 | nonmetal  |  1.008000 |        -259.1 |        -252.9
             2 | nonmetal  |  4.002600 |        -272.2 |          -269
             3 | metal     |  6.940000 |        180.54 |          1342
             4 | metal     |  9.012200 |          1287 |          2470
             5 | metalloid | 10.810000 |          2075 |          4000
             6 | nonmetal  | 12.011000 |          3550 |          4027
             7 | nonmetal  | 14.007000 |        -210.1 |        -195.8
             8 | nonmetal  | 15.999000 |          -218 |          -183
          1000 | metalloid |  1.000000 |            10 |           100
(9 rows)

periodic_table=> ALTER TABLE properties RENAME weight TO atomic_mass;
ALTER TABLE
periodic_table=> ALTER TABLE properties RENAME melting_point TO melting_point_celcius;
ALTER TABLE
periodic_table=> ALTER TABLE properties RENAME boiling_point TO boiling_point_celcius;
ALTER TABLE
periodic_table=> SELECT * FROM properties;
 atomic_number |   type    | atomic_mass | melting_point_celcius | boiling_point_celcius 
---------------+-----------+-------------+-----------------------+-----------------------
             1 | nonmetal  |    1.008000 |                -259.1 |                -252.9
             2 | nonmetal  |    4.002600 |                -272.2 |                  -269
             3 | metal     |    6.940000 |                180.54 |                  1342
             4 | metal     |    9.012200 |                  1287 |                  2470
             5 | metalloid |   10.810000 |                  2075 |                  4000
             6 | nonmetal  |   12.011000 |                  3550 |                  4027
             7 | nonmetal  |   14.007000 |                -210.1 |                -195.8
             8 | nonmetal  |   15.999000 |                  -218 |                  -183
          1000 | metalloid |    1.000000 |                    10 |                   100
(9 rows)

periodic_table=> ALTER TABLE properties RENAME boiling_point_celcius TO boiling_point_celsius;
ALTER TABLE
periodic_table=> ALTER TABLE properties RENAME melting_point_celcius TO melting_point_celsius;
ALTER TABLE
periodic_table=> ALTER TABLE properties ALTER COLUMN boiling_point_celsius SET NOT NULL;
ALTER TABLE
periodic_table=> 
periodic_table=> 
periodic_table=> 
periodic_table=> ALTER TABLE properties ALTER COLUMN melting_point_celsius SET NOT NULL;
ALTER TABLE
periodic_table=> ALTER TABLE elements ADD UNIQUE(symbol);
ALTER TABLE
periodic_table=> ALTER TABLE elements ADD UNIQUE(name);
ALTER TABLE
periodic_table=> ALTER TABLE elements ALTER COLUMN symbol SET NOT NULL;
ALTER TABLE
periodic_table=> ALTER TABLE elements ALTER COLUMN name SET NOT NULL;
ALTER TABLE
periodic_table=> ALTER TABLE properties ADD FOREIGN KEY (atomic_number) REFERENCES elements (atomic_number);
ALTER TABLE
periodic_table=> CREATE TABLE types ( type_id SERIAL PRIMARY KEY, type VARCHAR(30) NOT NULL );
CREATE TABLE
periodic_table=> INSERT INTO types (type) VALUES ('metal'), ('nonmetal'), ('metalloid');
INSERT 0 3
periodic_table=> ALTER TABLE properties ADD COLUMN type_id INT;
ALTER TABLE
periodic_table=> UPDATE properties SET type_id = types.type_id FROM types WHERE properties.type = types.type;
UPDATE 9
periodic_table=> ALTER TABLE properties ALTER COLUMN type_id SET NOT NULL;
ALTER TABLE
periodic_table=> ALTER TABLE properties ADD FOREIGN KEY (type_id) REFERENCES types(type_id);
ALTER TABLE
periodic_table=> UPDATE elements SET symbol = UPPER(SUBSTRING(symbol FROM 1 FOR 1)) || SUBSTRING(symbol FROM 2);
UPDATE 9
periodic_table=> ALTER TABLE properties ALTER COLUMN atomic_mass TYPE DECIMAL;
ALTER TABLE
periodic_table=> ALTER TABLE properties ALTER COLUMN atomic_mass TYPE INT;
ALTER TABLE
periodic_table=> ALTER TABLE properties ALTER COLUMN atomic_mass TYPE DECIMAL;
ALTER TABLE
periodic_table=> SELECT * FROM properties;
 atomic_number |   type    | atomic_mass | melting_point_celsius | boiling_point_celsius | type_id 
---------------+-----------+-------------+-----------------------+-----------------------+---------
             4 | metal     |           9 |                  1287 |                  2470 |       1
             3 | metal     |           7 |                180.54 |                  1342 |       1
             8 | nonmetal  |          16 |                  -218 |                  -183 |       2
             7 | nonmetal  |          14 |                -210.1 |                -195.8 |       2
             6 | nonmetal  |          12 |                  3550 |                  4027 |       2
             2 | nonmetal  |           4 |                -272.2 |                  -269 |       2
             1 | nonmetal  |           1 |                -259.1 |                -252.9 |       2
          1000 | metalloid |           1 |                    10 |                   100 |       3
             5 | metalloid |          11 |                  2075 |                  4000 |       3
(9 rows)

periodic_table=> SELECT * FROM elements;
 atomic_number | symbol |   name    
---------------+--------+-----------
             1 | H      | Hydrogen
             2 | He     | Helium
             3 | Li     | Lithium
             4 | Be     | Beryllium
             5 | B      | Boron
             6 | C      | Carbon
             7 | N      | Nitrogen
             8 | O      | Oxygen
          1000 | MT     | moTanium
(9 rows)

periodic_table=> INSERT INTO elements (atomic_number, symbol, name) VALUES (9, 'F', 'Fluorine');
INSERT 0 1
periodic_table=> SELECT * FROM elements;
 atomic_number | symbol |   name    
---------------+--------+-----------
             1 | H      | Hydrogen
             2 | He     | Helium
             3 | Li     | Lithium
             4 | Be     | Beryllium
             5 | B      | Boron
             6 | C      | Carbon
             7 | N      | Nitrogen
             8 | O      | Oxygen
          1000 | MT     | moTanium
             9 | F      | Fluorine
(10 rows)

periodic_table=> SELECT * FROM properties;
 atomic_number |   type    | atomic_mass | melting_point_celsius | boiling_point_celsius | type_id 
---------------+-----------+-------------+-----------------------+-----------------------+---------
             4 | metal     |           9 |                  1287 |                  2470 |       1
             3 | metal     |           7 |                180.54 |                  1342 |       1
             8 | nonmetal  |          16 |                  -218 |                  -183 |       2
             7 | nonmetal  |          14 |                -210.1 |                -195.8 |       2
             6 | nonmetal  |          12 |                  3550 |                  4027 |       2
             2 | nonmetal  |           4 |                -272.2 |                  -269 |       2
             1 | nonmetal  |           1 |                -259.1 |                -252.9 |       2
          1000 | metalloid |           1 |                    10 |                   100 |       3
             5 | metalloid |          11 |                  2075 |                  4000 |       3
(9 rows)

periodic_table=> 
periodic_table=> INSERT INTO properties (atomic_number, type, atomic_mass, melting_point_celsius, boiling_point_celsius) VALUES (9, 'nonmetal', 18.998, -220, -188.1);
ERROR:  null value in column "type_id" violates not-null constraint
DETAIL:  Failing row contains (9, nonmetal, 18.998, -220, -188.1, null).
periodic_table=> INSERT INTO properties (atomic_number, type, atomic_mass, melting_point_celsius, boiling_point_celsius) VALUES (9, 'nonmetal', 18.998, -220, -188.1, 2);
ERROR:  INSERT has more expressions than target columns
LINE 1: ...nt_celsius) VALUES (9, 'nonmetal', 18.998, -220, -188.1, 2);
                                                                    ^
periodic_table=> INSERT INTO properties (atomic_number, type, atomic_mass, melting_point_celsius, boiling_point_celsius, type_id) VALUES (9, 'nonmetal'
, 18.998, -220, -188.1, 2);
INSERT 0 1
periodic_table=> SELECT * FROM properties;
 atomic_number |   type    | atomic_mass | melting_point_celsius | boiling_point_celsius | type_id 
---------------+-----------+-------------+-----------------------+-----------------------+---------
             4 | metal     |           9 |                  1287 |                  2470 |       1
             3 | metal     |           7 |                180.54 |                  1342 |       1
             8 | nonmetal  |          16 |                  -218 |                  -183 |       2
             7 | nonmetal  |          14 |                -210.1 |                -195.8 |       2
             6 | nonmetal  |          12 |                  3550 |                  4027 |       2
             2 | nonmetal  |           4 |                -272.2 |                  -269 |       2
             1 | nonmetal  |           1 |                -259.1 |                -252.9 |       2
          1000 | metalloid |           1 |                    10 |                   100 |       3
             5 | metalloid |          11 |                  2075 |                  4000 |       3
             9 | nonmetal  |      18.998 |                  -220 |                -188.1 |       2
(10 rows)

periodic_table=> INSERT INTO elements (atomic_number, symbol, name) VALUES (10, 'Ne', 'Neon');
INSERT 0 1
periodic_table=> INSERT INTO properties (atomic_number, type, atomic_mass, melting_point_celsius, boiling_point_celsius) VALUES (10, 'nonmetal', 20.18,
 -248.6, -246.1, 2);
ERROR:  INSERT has more expressions than target columns
LINE 1: ..._celsius) VALUES (10, 'nonmetal', 20.18, -248.6, -246.1, 2);
                                                                    ^
periodic_table=> INSERT INTO properties (atomic_number, type, atomic_mass, melting_point_celsius, boiling_point_celsius, type_id) VALUES (10, 'nonmetal
', 20.18, -248.6, -246.1, 2);
INSERT 0 1
periodic_table=> SELECT * FROM elements;
 atomic_number | symbol |   name    
---------------+--------+-----------
             1 | H      | Hydrogen
             2 | He     | Helium
             3 | Li     | Lithium
             4 | Be     | Beryllium
             5 | B      | Boron
             6 | C      | Carbon
             7 | N      | Nitrogen
             8 | O      | Oxygen
          1000 | MT     | moTanium
             9 | F      | Fluorine
            10 | Ne     | Neon
(11 rows)

periodic_table=> SELECT * FROM properties;
periodic_table=> SELECt * FROM properties;
periodic_table=> UPDATE properties SET atomic_mass = 1.008 WHERE atomic_number = 1;
UPDATE 1
periodic_table=> DELETE FROM properties WHERE atomic_number = 1000; DELETE FROM elements WHERE atomic_number = 1000;
DELETE 1
DELETE 1
periodic_table=> ALTER TABLE properties DROP COLUMN type;
ALTER TABLE
periodic_table=> 
