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
| title           | string    | not null              |
| description     | text      | not null              |
| actors          | string    | not null              |
| director        | string    | not null              |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

# Shelves

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| name            | string    | not null              |
| userId          | integer   | foreign key           |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

Shelves belongs to Users

# MoviesShelves

| Column Name     | Data Type | Details               |
|-----------------|-----------|-----------------------|
| ID (pk)         | integer   | not null, primary key |
| shelfId         | integer   | foreign key           |
| movieId         | integer   | foreign key           |
| status          | string    |                       |
| review          | text      |                       |
| created at      | datetime  | not null              |
| updated at      | datetime  | not null              |

MoviesShelves belongs to Movies
MoviesShelves belongs to Shelves
