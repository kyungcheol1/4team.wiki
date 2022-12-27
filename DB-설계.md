# DB 테이블
![image](https://user-images.githubusercontent.com/83705076/209607902-95c3ad09-6f71-493f-a192-99fb9b39b787.png)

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
  `phone` VARCHAR(11) NOT NULL,
  `tel` VARCHAR(11),
  `level` INT DEFAULT "1",
  `registerDate` DATETIME DEFAULT (now())
);

```

링크 : [DB][(https://dbdiagram.io/d/63aa56a17d39e42284e7a0ff)](https://dbdiagram.io/d/63aa56a17d39e42284e7a0ff)