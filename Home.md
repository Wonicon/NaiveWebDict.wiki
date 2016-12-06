环境要求：

1. MySQL
1. 自行创建的数据库 DICT
1. DICT 中包含 count, dict, user, user_like 四张关系表

count 内含结构为
```
{
  char[20] word;  //被点赞的单词
  int dict_id;    //来源的代号
  int count;      //被点赞次数
}
```

dict内含结构为
```
{
  int dict_id;         //来源代号
  char[30] dict_name;  //来源名字
}
```

user内含结构为
```
{
  char[20] username;
  char[20] password;
  bool login;
}
```
	  
user_like内含结构为
```
{
  char[20] username;
  char[20] word;
  int dict_id;
}
```

补充资料

```sql
grant all privileges on DICT.* to 'root'@'%'; //这个是设置远程可以使用 root 以不用密码的形式访问 DICT 库中的所有表
flush priviledges;                               //使得上面的改变生效
```
[Create a normal user to access MySQL](http://stackoverflow.com/a/36190905/5164297)