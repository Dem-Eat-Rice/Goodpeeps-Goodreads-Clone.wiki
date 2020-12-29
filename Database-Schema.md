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

# Shelf

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | string    | not null              |
| userId          | integer   | foreign key           |
| movieId         | integer    | foreign key          |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# ShelfMovies
| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | string    | not null              |
| shelfId         | integer   | foreign key           |
| movieId         | integer   | foreign key          |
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


