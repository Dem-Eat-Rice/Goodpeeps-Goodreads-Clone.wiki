# Users
 
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| username        | string(15)| not null, unique      |
| email           | string    | not null, unique      |
| hashed password | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# Movies

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| title           | string    | not null, unique      |
| synopsis        | string    | not null, unique      |
| actors          | string    | not null              |
| status          | ENUM      | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# MovieShelf

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | string    | not null              |
| reviews         | text      | not null              |
| userId          | integer   | foreign key           |
| movieId         | string    | foreign key           |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

