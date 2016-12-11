将 MySQL 的 JDBC driver 和 Jsoup 的 jar 添加到 classpath 中（或在 IDE 中添加库）。

以 Intellij Idea 为例，将项目代码放在 'src' 目录下，结构如下图所示：

![img](https://ooo.0o0.ooo/2016/12/11/584d0bf674010.png)

在 MySQL 中准备一个不需 ROOT 权限即可登录的用户，保证没有名为 DICT 的数据库。

在 MySQL 中执行 'DB/create_table.sql' 里的 SQL 代码（通过 'source' 命令），创建需要使用的若干表格。

启动 'Communication.Server'，在命令行参数中提供数据库用户名和密码。

启动 'GUI.App' 显示图形前端。

输入用户名和密码，点击 register 注册，点击 login 登录。其他操作需要在登录状态进行。要再进行注册需要先登出。

like 按钮重复点击即为取消”赞“。