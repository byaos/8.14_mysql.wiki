今天要做的事情：
1.	将MySQL的修改字段和修改记录进行整理完
2.	将排序算法的快速排序算法完全搞明白（分治算法）
MySQL字段和列的定义相同，记录和行的定义相同。在数据库中，大多数时，表的“列”称为“字段” ，每个字段包含某一专题的信息。就像“通讯录”数据库中，“姓名”、“联系电话”这些都是表中所有行共有的属性，所以把这些列称为“姓名”字段和“联系电话”字段。

在创建数据表的时候，会给某些字段添加约束等



当创建完数据表之后，会对某些字段进行修改等：
一、添加删除字段
1.	添加字段：
ALTER TABLE users ADD age TINYINT UNSIGNED NOT NULL DEFAULT 10;
(自动在末尾添加一字段)
ALTER TABLE users ADD（
age TINYINT UNSIGNED NOT NULL DEFAULT 10,
id SAMLLINT UNSIGNED NOT NULL PRIMARY KEY,
……
）（添加多列）
2.	删除字段
ALTER TABLE users DROP age;（删除一列）
ALTER TABLE users DROP age,DROP username;（删除多列）

二、为字段添加删除约束
有一个字段为：id SMALLINT UNSINGNED,
1.	修改某字段添加/删除主键约束
ALTER TABLE users ADD PRIMARY KEY(id);
ALTER TABLEusers DROP PRIMARY KEY;(因为一张表只有一个主键约束)

2.	修改某字段添加/删除唯一约束
ALTER TABLE users ADD UNIQUE (id);
ALTER TABLE users DROP INDEX id;(注意这里变成了INDEX而不是UNIQUE)

3.	修改某字段添加/删除外键约束
ALTER TABLE users ADD FOREIGN KEY (pid) REFERENCES proninces (id)；
ALTER TABLE users DROP FOREIGN KEY fk_symbol;(这个fk_symbol需要查看才能找到)

4.	修改某字段添加/删除默认约束（两个ALTER）
ALTER TABLE users ALTER id SET DEFAULT 15；
ALTER TABLE users ALTER id DROP DEFAULT;

三、修改字段的定义和名称
1.	修改列位置
ALTER TABLE users MODIFY id SAMLLINT UNSIGNED FIRST；//将该字段放在表头
ALTER TABLE users MODIFY id SAMLLINT UNSIGNED AFTER age；//将该字段放在表中age后

2.	修改列数据类型
ALTER TABLE users MODIFY id TINYINT UNSIGNED FIRST；//将smallin修改为tinyint类型,这里可能存在数据的丢失

3.	修改列名称
ALTER TABLE users CHANGE id user_id TINYINT UNSIGNED NOT NULL;//将id修改为user_id

补充：修改数据表的名称：
ALTER TABLE users RENAME new_users;//将一个数据表的名称进行修改
RENAME TABLE users TO new_users, users1 TO new_users1;//将两个数据表名称进行修改



创建完数据表，添加删除修改完字段之后，就到了根据表结构，进行记录的插入操作：
1.	记录插入
INSERT users VALUES(NULL,’jone’,’123’,25,1);//这里要注意数据类型的匹配，除了默认为NULL或者有DEFAULT值时，其余值都要进行插入。

INSERT INTO users (username,password,age) 
VALUES(‘xiaoyu’,’666’,20),
VALUES(‘xiaosun’,’666’,21);//一次插多条记录

INSERT users SET username= ‘benyao’,password = ‘666’; 
//INSERT SET每次只可以插入一条记录，可以引发子查询

INSERT test(username) SELECT username FROM users WHERE age >= 25;
//将在一个表中查找到的结果，插入到另一个表中

2.	记录修改
UPDATE users SET age = age+5;//对某一个字段的记录的值全部修改
UPDATE users SET age = age+5,sex = 0;//将多个字段的记录的值进行修改
UPDATE users SET age = age+5 WHERE id%2 = 0；//对满足某一条件的记录进行修改

3.	记录删除
DELETE FROM users;//删除这个表中的所有记录
DELETE FROM users WHERE id = 4;//删除表中指定条件的记录

4.	记录查找(我们做的更多的是对记录进行的查找)
SELECT * FROM users;//查询表中的所有字段记录
SELECT username，id FROM users;//查询表中的部分字段记录
SELECT users.username,users.id FROM users;//多表连接(多表有相同名称的字段)时，这样查询
SELECT id AS u_id,uesrname AS u_username FROM users;//为字段赋予别名进行查询

5.	SELECT查找关键字
SELECT username FROM users WHERE id = 4;//条件查找

SELECT username FROM users GROUP BY age;//根据age对username查询结果进行分类，age相同的username为一类
SELECT username FROM users GROUP BY age HAVING age>25;// 根据age对username查询结果进行分类，age相同且age>25的username为一类
SELECT 

SELECT username FROM users ORDER BY id;//对查询的username结果按照id升序排序
SELECT username FROM users ORDER BY id DESC;//对查询的username结果按照id降序排序

SELECT username FROM users LIMIT 2；//返回前两条查询结果
SELECT username FROM users LIMIT 3,2；//从第四条记录开始返回前两条查询结果

多态：基类的指针指向子类的对象的时候，可以调用子类的成员函数。
使用该特性，可以实现一个接口，多种方法。其核心就是在于对父类方法的改写或对接口方法的实现，以取得在运行时不同的执行效果。
如果实现上面的情况，我们需要将父类的函数定义为虚函数。
但是因为我们创建的指针为父类指针，进行析构的时候，将只会调用父类的析构函数，此时就可能存在内存泄露的问题。由此引入了虚析构函数，对于父类的析构函数，在其前面加上virtual关键字，则再删除父类指针的时候，先调用子类的析构函数，再调用父类的析构函数。

函数的重载：在同一作用域内，函数名相同，参数不同，构成函数的重载
函数的隐藏：子类和父类中有同名函数，父类的同名函数被隐藏，称为函数的隐藏
函数的覆盖：在子类中对重新对父类的虚函数重新实现，函数名和参数都相同，但是函数的实现体不同。

纯虚函数：在虚函数体后面加上=0。
含有纯虚函数的类称为抽象类。
只含有纯虚函数的类称为接口类（表达的是一种协议）。 
含有纯虚函数的抽象类无法进行实例化。但是可通过其指针指定子类的对象，调用子类的成员函数。
