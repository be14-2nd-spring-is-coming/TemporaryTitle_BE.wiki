# 🌸 봄이 5조 백엔드 프로젝트 위키입니다. 🌸

## 개발자 커뮤니티의 위키

## 개발 기간
2025.03. ~ 2025.03.26

## 사용 스택 및 협업 툴

## DDL
```sql
DROP TABLE IF EXISTS report_type;
DROP TABLE IF EXISTS likes;
DROP TABLE IF EXISTS report;
DROP TABLE IF EXISTS comment;
DROP TABLE IF EXISTS post_hashtag;
DROP TABLE IF EXISTS hashtag;
DROP TABLE IF EXISTS post;
DROP TABLE IF EXISTS user_template;
DROP TABLE IF EXISTS template;
DROP TABLE IF EXISTS template_repository;
DROP TABLE IF EXISTS category;
DROP TABLE IF EXISTS user_roles;
DROP TABLE IF EXISTS authority;
DROP TABLE IF EXISTS notice;
DROP TABLE IF EXISTS user_profile_image;
DROP TABLE IF EXISTS subscribe;
DROP TABLE IF EXISTS user;

CREATE TABLE user (
    id INT PRIMARY KEY AUTO_INCREMENT,
    email VARCHAR(255) NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(255) NOT NULL,
    nickname VARCHAR(255) NOT NULL,
    birthday VARCHAR(255) NOT NULL,
    image VARCHAR(255),
    status VARCHAR(255) NOT NULL DEFAULT 'is_active',
    black_date VARCHAR(255),
    assigned_date VARCHAR(255) NOT NULL,
    delete_date VARCHAR(255),
    report_count INT DEFAULT 0,
    is_terms BOOLEAN NOT NULL,
    UNIQUE(email),
    UNIQUE(nickname),
    CHECK ( status in ('is_active', 'is_delete', 'is_black') )
) ENGINE = INNODB;

CREATE TABLE subscribe (
    id INT PRIMARY KEY AUTO_INCREMENT,
    is_notification CHAR NOT NULL,
    subscriber_id INT,
    subscribed_id INT,
    CHECK ( is_notification in ('Y', 'N') ),
    CONSTRAINT FOREIGN KEY (subscriber_id) REFERENCES user(id),
    CONSTRAINT FOREIGN KEY (subscribed_id) REFERENCES user(id),
    UNIQUE(subscriber_id, subscribed_id)
) ENGINE = INNODB;

CREATE TABLE user_profile_image (
    user_id INT PRIMARY KEY,
    id INT NOT NULL AUTO_INCREMENT,
    URL VARCHAR(255),
    UNIQUE(id),
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id)
) ENGINE = INNODB;

CREATE TABLE notice (
    id INT PRIMARY KEY AUTO_INCREMENT,
    send BOOLEAN NOT NULL DEFAULT FALSE,
    date VARCHAR(255) NOT NULL,
    content VARCHAR(255) NOT NULL,
    user_id INT,
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id)
) ENGINE = INNODB;

CREATE TABLE authority (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name varchar(255) NOT NULL
) ENGINE = INNODB;

CREATE TABLE user_roles(
    user_id INT PRIMARY KEY,
    authority_id INT,
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id),
    CONSTRAINT FOREIGN KEY (authority_id) REFERENCES authority(id)
) ENGINE = INNODB;

CREATE TABLE category (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL,
    user_id INT,
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id)
) ENGINE = INNODB;

CREATE TABLE template_repository(
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    user_id INT NOT NULL,
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id)
) ENGINE = INNODB;

CREATE TABLE template (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    content VARCHAR(255) NOT NULL,
    written_date VARCHAR(255) NOT NULL,
    delete_date VARCHAR(255),
    usage_count INT NOT NULL DEFAULT 0,
    writer_id INT NOT NULL
) ENGINE = INNODB;

CREATE TABLE user_template(
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    content VARCHAR(255) NOT NULL,
    visibility VARCHAR(255) NOT NULL DEFAULT 'public',
    written_date VARCHAR(255) NOT NULL,
    delete_date VARCHAR(255),
    usage_count INT NOT NULL DEFAULT 0,
    is_copy CHAR NOT NULL DEFAULT 'N',
    repository_id INT,
    CONSTRAINT FOREIGN KEY (repository_id) REFERENCES template_repository(id),
    CHECK ( visibility IN ('public','private','subonly') ),
    CHECK ( is_copy IN ('Y','N'))
) ENGINE = INNODB;

CREATE TABLE post (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(255) NOT NULL,
    content VARCHAR(255) NOT NULL,
    written_date VARCHAR(255) NOT NULL,
    delete_date VARCHAR(255),
    visibility VARCHAR(255) NOT NULL DEFAULT 'public',
    user_id INT,
    category_id INT,
    CHECK ( visibility IN ('public', 'private', 'subonly')),
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id),
    CONSTRAINT FOREIGN KEY (category_id) REFERENCES category(id)
) ENGINE = INNODB;

CREATE TABLE hashtag (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(255) NOT NULL
) ENGINE = INNODB;

CREATE TABLE post_hashtag (
    post_id INT NOT NULL,
    hashtag_id INT NOT NULL,
    PRIMARY KEY (post_id),
    CONSTRAINT FOREIGN KEY (post_id) REFERENCES post(id),
    CONSTRAINT FOREIGN KEY (hashtag_id) REFERENCES hashtag(id)
) ENGINE = INNODB;

CREATE TABLE report (
    id INT PRIMARY KEY AUTO_INCREMENT,
    content VARCHAR(255) NOT NULL,
    status BOOLEAN NOT NULL DEFAULT FALSE,
    date VARCHAR(255) NOT NULL,
    user_id INT NOT NULL,
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user(id)
) ENGINE = INNODB;

CREATE TABLE comment
(
    id           INT PRIMARY KEY AUTO_INCREMENT,
    content      VARCHAR(255) NOT NULL,
    written_date VARCHAR(255) NOT NULL,
    modify_date  VARCHAR(255),
    is_deleted   BOOLEAN NOT NULL DEFAULT false,
    type         INT NOT NULL DEFAULT 1,
    above_id     INT,
    user_id      INT,
    post_id      INT,
    CHECK ( type IN (1, 2) ),
    CONSTRAINT FOREIGN KEY (user_id) REFERENCES user (id)
) ENGINE = INNODB;

CREATE TABLE likes (
   id INT PRIMARY KEY AUTO_INCREMENT,
   type VARCHAR(255) NOT NULL,
   post_id INT,
   comment_id INT,
   CONSTRAINT FOREIGN KEY (post_id) REFERENCES post(id),
   CONSTRAINT FOREIGN KEY (comment_id) REFERENCES comment(id)
) ENGINE = INNODB;

CREATE TABLE report_type (
    id INT PRIMARY KEY AUTO_INCREMENT,
    report_id INT NOT NULL,
    comment_id INT,
    post_id INT,
    template_id INT,
    CONSTRAINT FOREIGN KEY (report_id) REFERENCES report(id),
    CONSTRAINT FOREIGN KEY (comment_id) REFERENCES comment(id),
    CONSTRAINT FOREIGN KEY (post_id) REFERENCES post(id),
    CONSTRAINT FOREIGN KEY (template_id) REFERENCES template(id)
) ENGINE = INNODB;


```

## Dummy Data
### 회원
```sql
INSERT INTO user
(
  email
, password
, name
, nickname
, birthday
, assigned_date
, is_terms
) VALUES
    (
      "user01@gmail.com"
    , "pass01"
    , "변우석"
    , "커피좋아"
    , "99/07/18"
    , "25/03/19"
    , TRUE
    );

INSERT INTO user
(
  email
, password
, name
, nickname
, birthday
, assigned_date
, is_terms
) VALUES
    (
      "user02@gmail.com"
    , "pass02"
    , "정승환"
    , "음악좋아"
    , "00/03/09"
    , "25/03/19"
    , TRUE
    );

INSERT INTO user
(
  email
, password
, name
, nickname
, birthday
, assigned_date
, is_terms
) VALUES
    (
      "user03@gmail.com"
    , "pass03"
    , "조아연"
    , "고양이좋아"
    , "98/07/15"
    , "25/03/19"
    , TRUE
    );

INSERT INTO user
(
  email
, password
, name
, nickname
, birthday
, assigned_date
, is_terms
) VALUES
    (
      "user04@gmail.com"
    , "pass04"
    , "조삼모"
    , "산책좋아"
    , "91/01/18"
    , "25/03/19"
    , TRUE
    );

INSERT INTO user
(
  email
, password
, name
, nickname
, birthday
, assigned_date
, is_terms
) VALUES
    (
      "user05@gmail.com"
    , "pass05"
    , "조윤상"
    , "과자좋아"
    , "00/11/04"
    , "25/03/19"
    , TRUE
    );

```
