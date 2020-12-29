# Users
 
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string    | not null, unique      |
| email           | string    | not null, unique      |
| hashed password | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# Movies

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| title           | string    | not null, unique      |
| synopsis        | text      | not null              |
| actors          | string    | not null              |
| director        | string    | not null              |
| status          | ENUM      | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# Shelves

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | ENUM      | not null              |
| userId          | integer   | foreign key           |
| movieId         | integer   | foreign key           |
| review          | text      |                       |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# MoviesShelves

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| shelfId         | integer   | foreign key           |
| movieId         | integer   | foreign key           |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |
