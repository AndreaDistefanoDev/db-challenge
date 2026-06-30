## Database name: 
- db-challenge

## Tables:
- users
- posts
- comments
- Likes



## Table: Users
- id        INT,PK,UNIQUE,AUTO INCREMENT,NOT NULL
- name      VARCHAR(50),NOT NULL
- surname   VARCHAR(50),NOT NULL
- password  VARCHAR(255), NOT NULL
- email     VARCHAR(255), NOT NULL
- date_of_birth DATE,NOT NULL
- phone     VARCHAR(20),NOT NULL
