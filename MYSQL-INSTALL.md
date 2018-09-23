[[UNINSTALL MAC MYSQL]]


苹果ー＞システム設定ー＞

按照向导安装完毕后，要修改 profile文件。

vi ~/.bash_profile
export PATH=$HOME/.nodebrew/current/bin:$PATH
export PATH="/usr/local/opt/php@5.6/bin:$PATH"
export PATH="/usr/local/opt/php@5.6/sbin:$PATH"
export PATH=$PATH:/usr/local/mysql/bin
~                                                                                                                
~                                           

问题解决： ERROR 1820 (HY000)
mysql> show databases;
ERROR 1820 (HY000): You must reset your password using ALTER USER statement before executing this statement.
mysql> `**set password = password('root');**`
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> 
