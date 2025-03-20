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

### 카테고리
```sql
INSERT INTO category (id, name, user_id)
VALUES (1, '개발 & 프로그래밍', 1)
     , (2, '여행 & 맛집', 2)
     , (3, '건강 & 운동', 3)
     , (4, '일상 & 자유게시판', 4);
```

### 게시글
```sql
INSERT INTO post
(title, content, written_date, delete_date, visibility, user_id, category_id)
VALUES ( '파이썬 기초 문법 정리'
       , '# 🐍 파이썬 기초 문법\n\n## 1. 변수 선언\n```python\nx = 10\ny = "hello"\n```\n변수는 위와 같이 선언할 수 있습니다.\n\n![파이썬 로고](https://example.com/images/python-logo.png)'
       , '2025-03-01', NULL, 'public', 1, 1)
     , ( '여행 준비 체크리스트 ✈️'
       , '# ✈️ 여행 준비 체크리스트\n\n여행을 떠나기 전, 다음 리스트를 꼭 확인하세요!\n\n- [x] 여권 챙기기\n- [x] 항공권 예매 확인\n- [x] 호텔 예약 완료\n\n![여행 이미지](https://example.com/images/travel-checklist.jpg)'
       , '2025-03-02', NULL, 'public', 2, 2)
     , ( '초보자를 위한 헬스 가이드 💪'
       , '# 💪 헬스 초보자 가이드\n\n## 1. 운동 루틴\n```\n월: 가슴 + 삼두\n화: 등 + 이두\n수: 하체\n```\n### 2. 기본적인 식단\n- 단백질 섭취 증가\n- 탄수화물 적절히 조절\n\n![운동 이미지](https://example.com/images/fitness-guide.jpg)'
       , '2025-03-03', NULL, 'public', 3, 3)
     , ( 'Django vs FastAPI 비교 분석 🆚'
       , '# 🆚 Django vs FastAPI\n\n| 프레임워크 | 속도 | 유연성 | 커뮤니티 |\n|-----------|------|------|------|\n| Django    | 중간 | 낮음  | 큼  |\n| FastAPI   | 빠름 | 높음  | 작음  |\n\nDjango와 FastAPI의 차이점을 비교하고 장단점을 분석해보았습니다.\n\n![Django vs FastAPI](https://example.com/images/django-fastapi.jpg)'
       , '2025-03-04', NULL, 'public', 1, 1)
     , ( '서울 핫플 카페 추천 ☕'
       , '# ☕ 서울 핫플 카페 추천\n\n요즘 뜨는 감성 카페를 소개합니다!\n\n1️⃣ **블루보틀 성수** - 미니멀한 인테리어와 퀄리티 높은 커피 ☕\n2️⃣ **펠트 커피** - 직접 로스팅한 원두의 깊은 맛\n\n![카페 이미지](https://example.com/images/seoul-cafes.jpg)'
       , '2025-03-05', NULL, 'public', 2, 2)
     , ( '운동 루틴 공유 (삭제됨)'
       , '# 🏋️ 운동 루틴 공유\n\n### 저의 개인 운동 루틴\n\n```\n월: 가슴, 삼두\n화: 등, 이두\n수: 하체\n목: 어깨\n금: 코어\n```\n\n운동을 함께 해봐요! 💪\n\n![운동 이미지](https://example.com/images/workout.jpg)'
       , '2025-03-06', '2025-03-10', 'public', 3, 3)
     , ( '개발자 포트폴리오 만들기 📁'
       , '# 📁 개발자 포트폴리오 가이드\n\n## 1. 필수 포함 항목\n- 프로젝트 소개\n- 기술 스택\n- 경험 및 성과\n\n**Tip**: 깃허브 링크와 블로그를 포함하면 좋아요! 👍\n\n![포트폴리오 예시](https://example.com/images/portfolio-guide.jpg)'
       , '2025-03-07', NULL, 'private', 1, 1)
     , ( '부산 맛집 투어 🍜'
       , '# 🍜 부산 맛집 투어\n\n부산에서 꼭 가봐야 할 맛집 리스트!\n\n📌 **돼지국밥** - 삼진국밥\n📌 **밀면** - 할매밀면\n📌 **회** - 자갈치시장\n\n![부산 맛집](https://example.com/images/busan-food.jpg)'
       , '2025-03-08', NULL, 'subonly', 2, 2)
     , ( 'AI 트렌드 분석 🤖'
       , '# 🤖 최신 AI 트렌드\n\n최근 AI 업계에서 주목할만한 기술과 흐름을 분석합니다.\n\n- OpenAI GPT-5 출시 예정?\n- Stable Diffusion 3.0, 새로운 이미지 생성 기술\n- 기업들이 AI 도입에 집중하는 이유\n\n![AI 트렌드](https://example.com/images/ai-trends.jpg)'
       , '2025-03-09', NULL, 'public', 1, 1)
     , ( '등산 초보자를 위한 코스 추천 🏔️'
       , '# 🏔️ 등산 초보자 추천 코스\n\n### 가볍게 등산할 수 있는 코스\n1️⃣ 북한산 둘레길\n2️⃣ 남산 둘레길\n3️⃣ 인왕산 정상까지 트레킹\n\n![등산 이미지](https://example.com/images/hiking-course.jpg)'
       , '2025-03-10', NULL, 'public', 3, 3);
```

### 댓글
```sql
INSERT INTO comment
(content, written_date, modify_date, is_deleted, type, above_id, user_id, post_id)
VALUES
     -- 기본 댓글
('좋은 정보 감사합니다! 😊', '2025-03-10', NULL, FALSE, 1, NULL, 2, 1)
     , ('여행 체크리스트 유용하네요!✈️', '2025-03-11', NULL, FALSE, 1, NULL, 3, 2)
     , ('운동 루틴 공유해주셔서 감사합니다!💪', '2025-03-12', NULL, FALSE, 1, NULL, 4, 3)
     ,

     -- 대댓글 (위 댓글에 대한 답변)
('저도 동의합니다! 정말 유익한 글이에요! 👍', '2025-03-13', NULL, FALSE, 2, 1, 3, 1)
     , ('혹시 여행 짐 싸는 팁도 있나요? 🎒', '2025-03-14', NULL, FALSE, 2, 2, 4, 2)
     ,

     -- 삭제된 댓글
('삭제된 댓글입니다.', '2025-03-15', '2025-03-16', TRUE, 1, NULL, 2, 3)
     ,

     -- 수정된 댓글
('수정 전 댓글', '2025-03-17', '2025-03-18', FALSE, 1, NULL, 1, 1)
     ,

     -- 자유 게시판 댓글 (카테고리 없는 게시물에 댓글)
('이 글 너무 재미있어요! 😂', '2025-03-19', NULL, FALSE, 1, NULL, 3, NULL);
```

### 좋아요
```sql
INSERT INTO likes (type, post_id, comment_id) VALUES
                                                   -- 게시글 좋아요
('post', 1, NULL),  -- 파이썬 기초 문법 글 좋아요
('post', 2, NULL),  -- 여행 체크리스트 글 좋아요
('post', 3, NULL),  -- 헬스 초보자 가이드 글 좋아요
('post', 4, NULL),  -- Django vs FastAPI 비교 분석 글 좋아요
('post', 5, NULL),  -- 서울 핫플 카페 추천 글 좋아요

                                                   -- 댓글 좋아요
('comment', NULL, 1),  -- "좋은 정보 감사합니다!" 댓글 좋아요
('comment', NULL, 2),  -- "여행 체크리스트 유용하네요!" 댓글 좋아요
('comment', NULL, 3),  -- "운동 루틴 공유 감사합니다!" 댓글 좋아요
('comment', NULL, 4),  -- "정말 유익한 글이에요!" 댓글 좋아요
('comment', NULL, 5);  -- "여행 짐 싸는 팁도 있나요?" 댓글 좋아요
```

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
    ('비방적인 댓글을 작성한 사용자입니다.', TRUE, '2025-02-14', 7), -- 추가된 신고 (junghoon.kim)
    ('허위 리뷰를 작성한 사용자입니다.', TRUE, '2025-02-13', 7), -- 추가된 신고 (junghoon.kim)
    ('욕설을 사용한 게시물입니다.', TRUE, '2025-02-12', 7), -- 추가된 신고 (junghoon.kim)
    ('다른 사람의 개인정보를 유출한 게시물입니다.', TRUE, '2025-02-11', 7), -- 추가된 신고 (junghoon.kim)
    ('불법적인 댓글을 작성한 사용자입니다.',  FALSE, '2025-02-10', 8), -- 8번 회원 신고 상태 변경 (yuna.song)
    ('불법적인 댓글을 작성한 사용자입니다.', TRUE, '2025-02-25', 10), -- 추가된 신고 (eunji.park)
    ('불법적인 댓글을 작성한 사용자입니다.', TRUE, '2025-02-26', 2), -- 추가된 신고 (jihye.kang)
    ('부적절한 이미지 공유한 사용자입니다.', TRUE, '2025-02-27', 6), -- 추가된 신고 (junghoon.kim)
    ('불법적인 광고를 게시한 사용자입니다.', TRUE, '2025-02-28', 3), -- 추가된 신고 (dongwoo.park)
    ('허위 정보 유포한 사용자입니다.', TRUE, '2025-02-28', 3); -- 추가된 신고 (dongwoo.park)

```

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

### 해시태그
```sql
INSERT INTO hashtag (name) VALUES
('여행'),       -- (post_id: 2)
('맛집'),       -- (post_id: 5, 8)
('운동'),       -- (post_id: 3, 6)
('일상'),       -- (post_id: 5, 10)
('개발자'),     -- (post_id: 1, 4, 7, 9)
('프론트엔드'), -- (post_id: 4)
('백엔드'),     -- (post_id: 1, 4)
('IT트렌드'),   -- (post_id: 1, 7, 9)
('다이어트'),   -- (post_id: 3)
('스포츠');     -- (post_id: 10)
```

### 게시글별 해시태그
```sql
INSERT INTO post_hashtag (post_id, hashtag_id) VALUES
(1, 5),  -- 파이썬 기초 문법 정리 -> 개발자
(1, 7),  -- 백엔드
(1, 8),  -- IT트렌드

(2, 1),  -- 여행 준비 체크리스트 -> 여행

(3, 3),  -- 초보자를 위한 헬스 가이드 -> 운동
(3, 9),  -- 다이어트

(4, 5),  -- Django vs FastAPI 비교 분석 -> 개발자
(4, 6),  -- 프론트엔드
(4, 7),  -- 백엔드

(5, 2),  -- 서울 핫플 카페 추천 -> 맛집
(5, 4),  -- 일상

(6, 3),  -- 운동 루틴 공유 -> 운동

(7, 5),  -- 개발자 포트폴리오 만들기 -> 개발자
(7, 8),  -- IT트렌드

(8, 2),  -- 부산 맛집 투어 -> 맛집

(9, 8),  -- AI 트렌드 분석 -> IT트렌드
(9, 5),  -- 개발자

(10, 10), -- 등산 초보자 추천 -> 스포츠
(10, 4);  -- 일상
```

### 회원별 템플릿 저장소
```sql

INSERT INTO template_repository (user_id)
VALUES
    (4),  -- 이서영 ('2023-05-10')
    (9),  -- 오서준 ('2023-07-15')
    (7),  -- 김정훈 ('2023-08-05')
    (3),  -- 박동우 ('2023-12-20')
    (6),  -- 한소연 ('2024-01-15')
    (5),  -- 최영호 ('2024-02-28')
    (1),  -- 윤민석 ('2024-03-01')
    (2),  -- 강지혜 ('2024-03-05')
    (8),  -- 송유나 ('2024-06-01')
    (10); -- 박은지 ('2024-09-10')
```


### 개인 템플릿
```sql
INSERT INTO user_template (title, content, visibility, written_date, delete_date, usage_count, is_copy, repository_id)
VALUES
    -- ✅ 기존 10개 (visibility = 'public')
    ('효율적인 공부법', '# 집중력을 높이는 공부법\n\n- **목표 설정**: 하루 공부 목표를 정하세요.', 'public', '2024-03-10', NULL, 5, 'N', 1),
    ('유럽 여행 가이드', '# 유럽 여행 준비 가이드 🛫\n\n1. **여권 & 비자 확인**', 'public', '2024-03-12', NULL, 3, 'N', 2),
    ('베이킹 초보자를 위한 가이드', '# 🍪 초보자를 위한 베이킹 가이드\n\n**쉬운 쿠키 레시피**', 'public', '2024-03-15', '2024-09-01', 7, 'N', 3),
    ('효율적인 코딩 습관', '# 🚀 개발 생산성을 높이는 습관\n\n- **매일 30분 알고리즘 문제 풀기**', 'public', '2024-03-18', NULL, 10, 'N', 4),
    ('독서 리스트 추천', '# 📚 이번 달 추천 도서\n\n1. **"미니멀 라이프"**', 'public', '2024-03-20', NULL, 2, 'N', 5),
    ('홈 트레이닝 루틴', '# 💪 집에서 하는 운동 루틴\n\n### 1. 상체 운동', 'public', '2024-03-22', '2024-12-01', 8, 'N', 6),
    ('일본 여행 팁', '# ✈ 일본 여행 체크리스트\n\n✔ **JR 패스 미리 구매하기**', 'public', '2024-03-25', NULL, 5, 'N', 7),
    ('사진 촬영 기초', '# 📷 DSLR 초보자를 위한 가이드\n\n- **셔터 스피드**', 'public', '2024-03-27', NULL, 4, 'N', 8),
    ('건강한 식습관', '# 🥗 건강한 식습관 가이드\n\n- **아침: 단백질 + 탄수화물 섭취**', 'public', '2024-03-30', NULL, 3, 'N', 9),
    ('자취생을 위한 간편 요리', '# 🍳 간단한 자취 요리 레시피\n\n### ✅ 참치마요 덮밥', 'public', '2024-04-01', NULL, 6, 'N', 10),

    -- ✅ 새로운 10개 (visibility = 'private' 또는 'subonly')
    ('효율적인 시간 관리', '# ⏳ 시간 관리를 잘하는 법\n\n- **우선순위 설정하기**', 'private', '2024-04-05', NULL, 4, 'N', 1),
    ('개발자 포트폴리오 작성법', '# 💻 좋은 포트폴리오의 조건\n\n1. **깔끔한 UI**', 'subonly', '2024-04-07', NULL, 5, 'N', 2),
    ('1년 동안 영어 실력 늘리기', '# 📖 영어 공부 루틴\n\n- **매일 영어 뉴스 읽기**', 'private', '2024-04-10', NULL, 3, 'N', 3),
    ('가성비 좋은 노트북 추천', '# 🖥 2024년 노트북 가이드\n\n- **M1 vs M2 비교**', 'subonly', '2024-04-12', NULL, 6, 'N', 4),
    ('초보자를 위한 투자 전략', '# 💰 장기 투자를 위한 팁\n\n- **ETF부터 시작하기**', 'private', '2024-04-15', NULL, 2, 'N', 5),
    ('셀프 인테리어 가이드', '# 🏡 집 꾸미기 팁\n\n- **벽지 고르는 법**', 'subonly', '2024-04-18', '2024-10-01', 4, 'N', 6),
    ('자기계발 추천 도서', '# 📚 자기계발 필독서\n\n1. **"성공하는 사람들의 7가지 습관"**', 'private', '2024-04-20', NULL, 5, 'N', 7),
    ('스마트폰 사진 잘 찍는 법', '# 📸 핸드폰 사진 강의\n\n- **노출 조절하기**', 'subonly', '2024-04-23', NULL, 3, 'N', 8),
    ('유튜브 시작하기', '# 🎬 유튜브 채널 운영 가이드\n\n- **콘텐츠 기획법**', 'private', '2024-04-25', NULL, 7, 'N', 9),
    ('여행 경비 절약 팁', '# 🌍 저렴하게 여행하는 법\n\n- **LCC 항공권 활용하기**', 'subonly', '2024-04-28', NULL, 4, 'N', 10);
```


### 공용 템플릿
```sql
INSERT INTO template (title, content, written_date, delete_date, usage_count, writer_id)
VALUES
    ('효율적인 공부법',
     '# 집중력을 높이는 공부법\n\n- **목표 설정**: 하루 공부 목표를 정하세요.\n- **뽀모도로 기법**: 25분 집중 + 5분 휴식 반복하기\n- **적극적인 복습**: 공부 후 24시간 내에 복습하기',
     '2024-03-10', NULL, 5, 2),

    ('유럽 여행 가이드',
     '# 유럽 여행 준비 가이드 :airplane_departure:\n\n1. **여권 & 비자 확인**\n2. **환전 및 카드 준비**\n3. **필수 어플 다운로드**\n   - Google Maps\n   - Rome2Rio\n   - TripAdvisor',
     '2024-03-12', NULL, 3, 3),

    ('베이킹 초보자를 위한 가이드',
     '# :cookie: 초보자를 위한 베이킹 가이드\n\n**쉬운 쿠키 레시피**\n```markdown\n1. 버터 100g + 설탕 50g 섞기\n2. 계란 1개 추가 후 섞기\n3. 밀가루 200g 넣고 반죽\n4. 180℃에서 15분 굽기\n```',
     '2024-03-15', '2024-09-01', 7, 4),

    ('효율적인 코딩 습관',
     '# :rocket: 개발 생산성을 높이는 습관\n\n- **매일 30분 알고리즘 문제 풀기**\n- **코드 리뷰 적극 참여하기**\n- **Git 커밋 메시지 규칙 지키기**\n\n```bash\n# 좋은 커밋 예시\ngit commit -m "feat: 사용자 로그인 기능 추가"\n```',
     '2024-03-18', NULL, 10, 5),

    ('독서 리스트 추천',
     '# :books: 이번 달 추천 도서\n\n1. **"미니멀 라이프" - 필요 없는 것 줄이기**\n2. **"The Pragmatic Programmer" - 실용주의 개발자**\n3. **"부의 추월차선" - 경제적 자유 얻기**',
     '2024-03-20', NULL, 2, 6),

    ('홈 트레이닝 루틴',
     '# :muscle: 집에서 하는 운동 루틴\n\n### 1. 상체 운동\n- 푸쉬업 20회 × 3세트\n- 덤벨 숄더프레스 12회 × 3세트\n\n### 2. 하체 운동\n- 스쿼트 20회 × 3세트\n- 런지 15회 × 3세트',
     '2024-03-22', '2024-12-01', 8, 7),

    ('일본 여행 팁',
     '# ✈ 일본 여행 체크리스트\n\n✔ **JR 패스 미리 구매하기**\n✔ **교통카드(Suica, Pasmo) 챙기기**\n✔ **일본어 기본 표현 익히기**\n```markdown\nこんにちは (Konnichiwa) - 안녕하세요\nありがとう (Arigatou) - 감사합니다\n```',
     '2024-03-25', NULL, 5, 8),

    ('사진 촬영 기초',
     '# :camera: DSLR 초보자를 위한 가이드\n\n- **셔터 스피드**: 빠르게 설정하면 움직임이 정지됨\n- **조리개(F값)**: 낮추면 배경이 흐려짐\n- **ISO**: 어두운 환경에서 높이면 밝아짐',
     '2024-03-27', NULL, 4, 9),

    ('건강한 식습관',
     '# :salad: 건강한 식습관 가이드\n\n- **아침: 단백질 + 탄수화물 섭취** (예: 오트밀, 삶은 계란)\n- **점심: 균형 잡힌 식사** (예: 닭가슴살 샐러드)\n- **저녁: 가벼운 식사** (예: 연어구이 + 현미밥)',
     '2024-03-30', NULL, 3, 10),

    ('자취생을 위한 간편 요리',
     '# :cooking: 간단한 자취 요리 레시피\n\n### :white_check_mark: 참치마요 덮밥\n```markdown\n1. 밥 한 공기에 참치캔 + 마요네즈 + 간장 넣기\n2. 잘 섞어서 김가루 뿌리면 완성!\n```',
     '2024-04-01', NULL, 6, 2);
```

### 신고별 구분
```sql
INSERT INTO report_type (report_id, comment_id, post_id, template_id) VALUES  -- 게시글 신고
(1, NULL, 2, NULL),  -- report_id 1: "여행 체크리스트" 게시글 신고
(2, NULL, 4, NULL),  -- report_id 2: "Django vs FastAPI 비교" 게시글 신고                                                                           -- 댓글 신고
(3, 1, NULL, NULL),  -- report_id 3: "좋은 정보 감사합니다!" 댓글 신고
(4, 3, NULL, NULL),  -- report_id 4: "운동 루틴 공유 감사합니다!" 댓글 신고                                                                           -- 템플릿 신고
(5, NULL, NULL, 1),  -- report_id 5: 템플릿 ID 1 신고
(6, NULL, NULL, 2),  -- report_id 6: 템플릿 ID 2 신고  -- 혼합 신고 (게시글 & 댓글 둘 다 포함)
(7, 2, 5, NULL);  -- report_id 7: "여행 체크리스트 유용하네요!" 댓글 + "서울 핫플 카페 추천" 게시글 신고
```

### 권한
```sql
INSERT INTO authority (id, name)
VALUES 
    (1, 'ROLE_ADMIN'),
    (2, 'ROLE_MEMBER');
```

### 회원별 권한
```sql
INSERT INTO user_roles (user_id, authority_id)
VALUES 
    (1, 1),  -- 윤민석 (관리자)
    (2, 2),  -- 강지혜 (일반 회원)
    (3, 2),  -- 박동우 (일반 회원)
    (4, 2),  -- 이서영 (일반 회원)
    (5, 2),  -- 최영호 (일반 회원)
    (6, 2),  -- 한소연 (일반 회원)
    (7, 2),  -- 김정훈 (일반 회원)
    (8, 2),  -- 송유나 (일반 회원)
    (9, 2),  -- 오서준 (일반 회원)
    (10, 2); -- 박은지 (일반 회원)
```

### 회원별 프로필 사진 
```sql
INSERT INTO user_profile_image (user_id, url)
VALUES
    (1, 'https://example.com/images/user1_profile.jpg'),
    (2, 'https://example.com/images/user2_profile.jpg'),
    (3, NULL),
    (4, 'https://example.com/images/user4_profile.jpg'),
    (5, 'https://example.com/images/user5_profile.jpg'),
    (6, NULL),
    (7, 'https://example.com/images/user7_profile.jpg'),
    (8, 'https://example.com/images/user8_profile.jpg'),
    (9, NULL),
    (10, 'https://example.com/images/user10_profile.jpg');
```

