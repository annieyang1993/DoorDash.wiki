Users Table

| Col. name       | Data type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| username        | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

index on username, unique: true
index on email, unique: true
index on session_token, unique: true

Restaurants Table
| Col. name       | Data type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null, indexed, unique |
| email           | string    | not null, indexed, unique |
| phone           | string    |                           |
| location        | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

Menus Table 
| Col. name       | Data type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| restaurant_id   | integer   | not null, indexed         |
| item_id         | integer   | not null, indexed         |

restaurant_id references restaurants
item_id references menu items

Menu Items Table
| Col. name       | Data type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| name            | string    | not null                  |
| quantity        | integer   | not null                  |

Orders Table

| Col. name       | Data type | Details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| restaurant_id   | string    | not null                  |
| item_id         | integer   | not null                  |
| quantity        | integer   | not null                  |

restaurant_id references Restaurants Table
item_id references Menu Items Table