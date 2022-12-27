# DB 테이블
![image](https://user-images.githubusercontent.com/83705076/209615336-18213d58-6301-4bdb-b29b-4254dc32d15c.png)

# DB 생성 코드
```SQl
CREATE DATABASE TEAM4 DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

USE TEAM4;

CREATE TABLE `board` (
  `index` INT PRIMARY KEY NOT NULL AUTO_INCREMENT,
  `title` VARCHAR(50) NOT NULL,
  `writer` VARCHAR(50) NOT NULL,
  `content` TEXT,
  `registerDate` DATETIME NOT NULL DEFAULT (CURRENT_TIMESTAMP),
  `hit` INT DEFAULT "0"
);

CREATE TABLE `user` (
  `id` VARCHAR(50) PRIMARY KEY,
  `pw` VARCHAR(50) NOT NULL,
  `name` VARCHAR(50) NOT NULL,
  `nickName` VARCHAR(50) NOT NULL,
  `birth` CHAR(10) NOT NULL,
  `gender` CHAR(4) DEFAULT "남자",
  `phone` VARCHAR(15) NOT NULL,
  `tel` VARCHAR(15),
  `level` INT DEFAULT 1,
  `registerDate` DATETIME DEFAULT (now()),
  `isUse` TINYINT(1) DEFAULT 1
);
```
# 테스트 데이터
```sql
INSERT INTO board (title, writer, content) VALUES ('테스트 제목', '관리자', '가나다라마바사');

INSERT INTO board (title, writer, content) VALUES ('테스트 제목2', '부관리자', '아자차카타파하');

INSERT INTO user (id, pw, name, nickName, birth, phone, isUse) VALUES ('dumy', '1234', 'dumy', 'trash', '00001122', '010-1234-5678', 0);

INSERT INTO user (id, pw, name, nickName, birth, phone, level) VALUES ('Team4_admin', 'team4admin!@', 'admin', '관리자', '00000101', '010-1234-5678', 3);

INSERT INTO user (id, pw, name, nickName, birth, phone, level) VALUES ('sub_admin', 'subadmin!@', 'sub_admin', '부관리자', '00000101', '010-1234-5678', 2);

INSERT INTO user (id, pw, name, nickName, birth, gender, phone) VALUES ('test', '1234', 'test_user', '테스트계정', '00000201', '여자', '010-1234-5678');
```


링크 : [DB](https://dbdiagram.io/d/63aa56a17d39e42284e7a0ff)