## データベース設定

## 蔵書情報(books)
|id|book_id|isbn|title|author|image|status|cate|regist_at|update_at|
|--|--|--|--|--|--|--|--|--|--|
|1|`book_id`|`isbn`|`TITLE`|`author`|`image_link`|`user_id`|`cate_num`|2017-09-04|2017-09-09|

## ユーザ情報(users)
|id|user_id|name|create_at|
|--|--|--|--|
|1|`user_id`|`user_name`|2017-09-03|

## 貸出履歴(lend)
|id|book_id|user_id|status|device|IP|at|
|--|--|--|--|--|--|--|
|1|`book_id`|`user_id`|`status`|`device(default:1)`|`ip_add`|2017-09-04|

status = 1 -> lend
status = 0 -> return


## カテゴリ管理(categories)
|id|cate_name|
|--|--|
|1|`cate_name`|


DB_NAME : alpha_book
PASS : password
host : localhost

```
create table lend (
id int not null auto_increment primary key,
book_id int,
user_id int,
status boolean,
device int,
ip_address text,
regist_at timestamp not null default current_timestamp
);
```

status
0->貸出可能
1->貸出中
2->

貸出->lendへの登録 && booksの更新 && 



```
create table books (
id int not null auto_increment primary key,
book_id int unique,
isbn bigint unique,
title varchar(255),
author varchar(255),
image text,
status int,
cate int,
regist_at timestamp not null default current_timestamp,
updated_at timestamp not null default current_timestamp on update current_timestamp
);
```

```
create table users (
id int not null auto_increment primary key,
user_id int unique,
name varchar(255),
regist_at timestamp not null default current_timestamp,
updated_at timestamp not null default current_timestamp on update current_timestamp
);
```

```
create table categories (
id int not null auto_increment primary key,
cate_name varchar(255),
regist_at timestamp not null default current_timestamp,
updated_at timestamp not null default current_timestamp on update current_timestamp
);
```
