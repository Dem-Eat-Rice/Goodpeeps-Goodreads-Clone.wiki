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
| status          | ENUM      | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# MovieShelf

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | string    | not null              |
| userId          | integer   | foreign key           |
| movieId         | integer    | foreign key           |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# Reviews
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| reviews         | text      | not null              |
| userId          | integer   | foreign key           |
| movieId         | integer   | foreign key           |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# Actors

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | string    | not null              |
| movieId         | integer   | foreign key           |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |


