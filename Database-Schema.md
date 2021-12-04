# [Database Diagram](link de la imagen)

## Users
| column          | data type | details               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| username        | varchar   | not null, unique      |
| email           | varchar   | not null, unique      |
| first_name      | varchar   | not null              |
| last_name       | varchar   | not null              |
| country         | varchar   | not null              |
| hashed_password | varchar   | not null              |

## Images
| column       | data type | details                |
|----------    |-----------|------------------------|
| id           | integer   | not null, primary key  |
| imagenTitle  | varchar   | not null               |
| imagenUrl    | varchar   | not null               |
| imageLocation| varchar   | not null               |
| imageBody    | text      | not null               |
| userId       | integer   | not null, foreign key  |
| albumId      | integer   | not null, foreign key  |
| albumId      | integer   | not null, foreign key  |

## Comments
| column       | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| userId       | integer   | not null, foreign key |
| imageId      | integer   | not null, foreign key |
| commentHeader| varchar   | not null              |
| commentBody  | text      | not null              |

## Albums
| column       | data type | details               |
|--------------|-----------|-----------------------|
| id           | integer   | not null, primary key |
| userId       | integer   | not null, foreign key |
| albumTitle   | varchar   | not null              |


* `userId` references `users` table
* `imageId` references `images` table
* `albumId` references `albums` table