## Dummy Data
### 스키마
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
                      content LONGTEXT NOT NULL,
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
( email, password, name, nickname, birthday, image, status, black_date, assigned_date, delete_date, report_count
, is_terms)
VALUES ( 'minseok.yoon@example.com', 'hashed_password_01', '윤민석', '민석의하루', '1995-04-23'
       , 'https://example.com/images/minseok.jpg', 'is_active', NULL, '2024-03-01', NULL, 0, TRUE)
     , ( 'jihye.kang@example.com', 'hashed_password_02', '강지혜', '지혜로운생활', '1998-09-17'
       , 'https://example.com/images/jihye.jpg', 'is_active', NULL, '2024-03-05', NULL, 1, TRUE)
     , ( 'dongwoo.park@example.com', 'hashed_password_03', '박동우', '동우의여행기', '1992-06-30', NULL, 'is_black', '2025-02-15'
       , '2023-12-20', NULL, 5, TRUE)
     , ( 'seoyoung.lee@example.com', 'hashed_password_04', '이서영', '서영의공방', '2000-11-11'
       , 'https://example.com/images/seoyoung.jpg', 'is_delete', NULL, '2023-05-10', '2024-01-20', 0, TRUE)
     , ( 'youngho.choi@example.com', 'hashed_password_05', '최영호', '코딩하는영호', '1997-03-14'
       , 'https://example.com/images/youngho.jpg', 'is_active', NULL, '2024-02-28', NULL, 0, TRUE)
     , ( 'soyeon.han@example.com', 'hashed_password_06', '한소연', '소연의책방', '1994-12-05', NULL, 'is_active', NULL
       , '2024-01-15', NULL, 2, TRUE)
     , ( 'junghoon.kim@example.com', 'hashed_password_07', '김정훈', '정훈의운동일기', '1990-07-19'
       , 'https://example.com/images/junghoon.jpg', 'is_black', '2025-01-30', '2023-08-05', NULL, 7, TRUE)
     , ( 'yuna.song@example.com', 'hashed_password_08', '송유나', '유나의하루', '1996-03-27', NULL, 'is_active', NULL
       , '2024-06-01', NULL, 0, TRUE)
     , ( 'seojun.oh@example.com', 'hashed_password_09', '오서준', '서준의사진관', '1999-05-10'
       , 'https://example.com/images/seojun.jpg', 'is_delete', NULL, '2023-07-15', '2024-02-10', 0, TRUE)
     , ( 'eunji.park@example.com', 'hashed_password_10', '박은지', '은지의요리노트', '2001-01-22', NULL, 'is_active', NULL
       , '2024-09-10', NULL, 1, TRUE);
```
## Dummy Data
### 공지사항
```sql
INSERT INTO notice (send, date, content, user_id)
VALUES
    (TRUE, '2025-03-17', '회원 가입을 환영합니다!', 1),    -- 윤민석에게 알림
    (FALSE, '2025-03-17', '비밀번호 변경을 요청하셨습니다.', 2),  -- 강지혜에게 알림
    (TRUE, '2025-03-16', '새로운 이벤트가 시작되었습니다!', 3),  -- 박동우에게 알림
    (TRUE, '2025-03-15', '회원님의 게시물이 승인되었습니다.', 4),  -- 이서영에게 알림
    (FALSE, '2025-03-14', '회원님의 게시물이 거절되었습니다.', 5),  -- 최영호에게 알림
    (TRUE, '2025-03-13', '알림: 새로운 메시지가 도착했습니다.', 1),  -- 윤민석에게 알림
    (FALSE, '2025-03-12', '계정에 의심스러운 활동이 감지되었습니다.', 2),  -- 강지혜에게 알림
    (TRUE, '2025-03-11', '새로운 댓글이 작성되었습니다.', 3),  -- 박동우에게 알림
    (TRUE, '2025-03-10', '게시물이 좋아요를 받았습니다.', 4),  -- 이서영에게 알림
    (FALSE, '2025-03-09', '회원님의 계정이 일시적으로 정지되었습니다.', 5);  -- 최영호에게 알림
```
## Dummy Data
### 신고
```sql
INSERT INTO report (content, status, date, user_id)
VALUES
('비방적인 댓글을 작성한 사용자입니다.', TRUE, '2025-02-24', 7),
('욕설을 사용한 게시물입니다.', TRUE, '2025-02-23', 7),
('허위 정보가 포함된 콘텐츠입니다.', TRUE, '2025-02-22', 7),
('다른 사람의 개인정보를 유출한 게시물입니다.', TRUE, '2025-02-21', 3),
('불법적인 콘텐츠를 게시한 사용자입니다.', TRUE, '2025-02-20', 3),
('허위 리뷰를 작성한 사용자입니다.', TRUE, '2025-02-19', 3),
('불법 광고를 게시한 사용자입니다.', FALSE, '2025-02-18', 4),
('성희롱적인 발언을 한 사용자입니다.', TRUE, '2025-02-17', 6),
('음란물을 공유한 사용자입니다.', FALSE, '2025-02-16', 9),
('사기성 상품을 홍보한 게시물입니다.', TRUE, '2025-02-15', 8);
```
## Dummy Data
### 구독
```sql
INSERT INTO subscribe (is_notification, subscriber_id, subscribed_id)
VALUES
('Y', 1, 2),  -- 윤민석 -> 강지혜
('N', 3, 4),  -- 박동우 -> 이서영
('Y', 5, 6),  -- 최영호 -> 한소연
('N', 7, 8),  -- 김정훈 -> 송유나
('Y', 9, 10), -- 오서준 -> 박은지
('Y', 2, 1),  -- 강지혜 -> 윤민석
('N', 6, 3),  -- 한소연 -> 박동우
('Y', 8, 7),  -- 송유나 -> 김정훈
('Y', 4, 9),  -- 이서영 -> 오서준
('N', 10, 5); -- 박은지 -> 최영호
```