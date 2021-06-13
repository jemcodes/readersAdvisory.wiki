## [📚 View the fabulously colorful version here 📚](https://drawsql.app/jemcodes/diagrams/the-readers-advisory)

## Main Features

### readers
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| email       | varchar(255) | not null, unique      |
| hashed_pw   | bytea        | not null              |
| created_at  | timestampz   | not null              |
| updated_at  | timestampz   | not null              |

### reader_preferences
| column        | data type    | details               |
|---------------|--------------|-----------------------|
| id            | integer      | not null, primary key |
| user_name     | varchar(100) | not null              |
| cover_choices | varchar(15)  | not null              |
| genre_choices | text[]       | not null              |
| author_choices| text[]       | not null              |
| other_choices | text         | not null              |
| reader_id     | integer      | not null, foreign key |
| created_at    | timestampz   | not null              |
| updated_at    | timestampz   | not null              |

### reader_subscriptions
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| subscription| varchar(15)  | not null              |
| * payment   | varchar(16)  |                       |
| reader_id   | integer      | not null, foreign key |
| created_at  | timestampz   | not null              |
| updated_at  | timestampz   | not null              |

### advisors
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| first_name  | varchar(100) | not null              |
| last_name   | varchar(100) | not null              |
| email       | varchar(255) | not null, unique      |
| hashed_pw   | bytea        | not null              |
| reader_id   | integer      | foreign key           |
| created_at  | timestampz   | not null              |
| updated_at  | timestampz   | not null              |

### orders
| column        | data type    | details               |
|---------------|--------------|-----------------------|
| id            | integer      | not null, primary key |
| cover_options | varchar(15)  | not null              |
| genre_options | varchar(50)  | not null              |
| author_options| varchar(100) | not null              |
| reader_id     | integer      | not null, foreign key |
| advisor_id    | integer      | not null, foreign key |
| product_id    | integer      | not null, foreign key |
| created_at    | timestampz   | not null              |
| updated_at    | timestampz   | not null              |

### order_products
| column        | data type    | details               |
|---------------|--------------|-----------------------|
| id            | integer      | not null, primary key |
| order_id      | integer      | not null, foreign key |
| product_id    | integer      | not null, foreign key |
| created_at    | timestampz   | not null              |
| updated_at    | timestampz   | not null              |

### products

| column        | data type    | details               |
|---------------|--------------|-----------------------|
| id            | integer      | not null, primary key |
| cover_type    | varchar(15)  | not null              |
| genres        | text[]       | not null              |
| author        | varchar(100) | not null              |
| created_at    | timestampz   | not null              |
| updated_at    | timestampz   | not null              |

### messages
| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| subject     | varchar(255) | not null              |
| message     | text         | not null              |
| reader_id   | integer      | not null, foreign key |
| advisor_id  | integer      | not null, foreign key |
| created_at  | timestampz   | not null              |
| updated_at  | timestampz   | not null              |
---

*in a real-world app, would never store payment info this way for security reasons

![DB Schema Image](https://github.com/jemcodes/readersAdvisory/blob/main/react-app/src/images/db-schema.png)