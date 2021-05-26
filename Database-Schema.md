# Trails Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| name        | STRING    | NOT NULL              |
| img         | STRING    |                       |
| length      | NUMERIC   | NOT NULL              |
| difficulty  | DECIMAL   | NOT NULL              |
| stateID     | INTEGER   | NOT NULL, FOREIGN KEY |
| crossState | BOOLEAN   | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* References State


# State Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| stateCode   | STRING    | NOT NULL              |
| stateName   | STRING    | NOT NULL              |
| created_at  | DATETIME  | NOT NULL              |
| updated_at  | DATETIME  | NOT NULL              |

* Referenced by Trails


# Users Table
| Column Name    | Data Type      | Details                 |
|----------------|----------------|-------------------------|
| id             | INTEGER        | NOT NULL, PRIMARY KEY   |
| username       | STRING         | NOT NULL, UNIQUE        |
| email          | STRING         | NOT NULL, INDEX, UNIQUE |
| hashedPassword | STRING, BINARY | NOT NULL                |
| created_at     | DATETIME       | NOT NULL                |
| updated_at     | DATETIME       | NOT NULL                |

* Referenced by Collections 

# Collections Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| userId      | INTEGER   | NOT NULL, FOREIGN KEY |
| trailId     | INTEGER   | NOT NULL, FOREIGN KEY |
| visited     | BOOLEAN   |                       |
| wantToVisit | BOOLEAN   |                       |
| created_at  | DATETIME       | NOT NULL                |
| updated_at  | DATETIME       | NOT NULL                |

* References Users, Trails

# Reviews Table
| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| id          | INTEGER   | NOT NULL, PRIMARY KEY |
| review      | TEXT      | NOT NULL              |
| userId      | INTEGER   | NOT NULL, FOREIGN KEY |
| trailId     | INTEGER   | NOT NULL, FOREIGN KEY |
| created_at  | DATETIME       | NOT NULL                |
| updated_at  | DATETIME       | NOT NULL                |

* References 