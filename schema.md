## Database name: 
- db-challenge

## Tables:
- users
- posts
- medias
- Likes
- media_posts
- comments




## Pivot Tables:
- likes
- media_posts





## Table: Users
- id        INT,PK,UNIQUE,AUTO INCREMENT,NOT NULL
- name      VARCHAR(50),NOT NULL
- surname   VARCHAR(50),NOT NULL
- password  VARCHAR(255), NOT NULL
- email     VARCHAR(255), UNIQUE, NOT NULL
- date_of_birth DATE,NOT NULL
- phone     VARCHAR(20),NOT NULL
- address   VARCHAR(255), NULL
- profile_picture VARCHAR(255), NULL
- created_at DATETIME, NOT NULL
- updated_at DATETIME, NOT NULL


## Table: Posts
- id        INT,PK,UNIQUE,AUTO INCREMENT,NOT NULL
- user_id   INT,FK,NOT NULL
- title     VARCHAR(150),NOT NULL
- content   TEXT, NULL
- created_at DATETIME, NOT NULL
- updated_at DATETIME, NOT NULL 


## Table: media_posts
- id        INT,PK,UNIQUE,AUTO INCREMENT,NOT NULL
- post_id   INT,FK,NOT NULL
- media_id  INT,FK,NOT NULL
- created_at DATETIME, NOT NULL
- updated_at DATETIME, NOT NULL


## Table: Likes
- id        INT,PK,UNIQUE,AUTO INCREMENT,NOT NULL
- post_id   INT,FK,NOT NULL
- user_id   INT,FK,NOT NULL
- created_at DATETIME, NOT NULL
- updated_at DATETIME, NOT NULL


## Table: Medias
- id        INT,PK,UNIQUE,AUTO INCREMENT,NOT NULL
- user_id   INT,FK,NOT NULL
- type      VARCHAR(50),NOT NULL
- url       VARCHAR(255), NOT NULL
- created_at DATETIME, NOT NULL
- updated_at DATETIME, NOT NULL

## Table: comments
- id              INT, PK, UNIQUE, AUTO_INCREMENT, NOT NULL 
- post_id         INT, FK, NOT NULL
- user_id         INT, FK, NOT NULL
- content         TEXT, NOT NULL
- created_at      DATETIME, NOT NULL
- updated_at      DATETIME, NOT NULL











![alt text](schema.png)