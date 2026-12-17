## 自动化仓库配置

```shell
sudo apt install -y postgresql-common

```

```
Get:1 http://mirrors.cloud.aliyuncs.com/debian trixie InRelease [140 kB]
Get:2 http://mirrors.cloud.aliyuncs.com/debian trixie-updates InRelease [47.3 kB]
Get:3 http://mirrors.cloud.aliyuncs.com/debian trixie-backports InRelease [54.0 kB]
Get:4 http://mirrors.cloud.aliyuncs.com/debian-security trixie-security InRelease [43.4 kB]
Get:5 http://mirrors.cloud.aliyuncs.com/debian trixie/main Sources [10.5 MB]
Get:6 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 Packages [9,678 kB]
Get:7 http://mirrors.cloud.aliyuncs.com/debian trixie/main Translation-en [6,486 kB]
Get:8 http://mirrors.cloud.aliyuncs.com/debian trixie-updates/main Sources [1,840 B]
Get:9 http://mirrors.cloud.aliyuncs.com/debian trixie-updates/main amd64 Packages [4,412 B]
Get:10 http://mirrors.cloud.aliyuncs.com/debian trixie-updates/main Translation-en [2,496 B]
Get:11 http://mirrors.cloud.aliyuncs.com/debian trixie-backports/main Sources [311 kB]
Get:12 http://mirrors.cloud.aliyuncs.com/debian trixie-backports/main amd64 Packages [324 kB]
Get:13 http://mirrors.cloud.aliyuncs.com/debian trixie-backports/main Translation-en [237 kB]
Get:14 http://mirrors.cloud.aliyuncs.com/debian-security trixie-security/main Sources [230 kB]
Get:15 http://mirrors.cloud.aliyuncs.com/debian-security trixie-security/main amd64 Packages [262 kB]
Get:16 http://mirrors.cloud.aliyuncs.com/debian-security trixie-security/main Translation-en [160 kB]
Fetched 28.5 MB in 3s (10.3 MB/s)                              
123 packages can be upgraded. Run 'apt list --upgradable' to see them.
root@iZv6yj98prgnznZ:/etc/apt/sources.list.d# sudo apt install -y postgresql-common
Installing:                     
  postgresql-common

Installing dependencies:
  libcommon-sense-perl  libio-pty-perl  libipc-run-perl  libjson-perl  libjson-xs-perl  libtypes-serialiser-perl  postgresql-client-common  postgresql-common-dev  ssl-cert

Summary:
  Upgrading: 0, Installing: 10, Removing: 0, Not Upgrading: 123
  Download size: 597 kB
  Space needed: 1,847 kB / 37.8 GB available

Get:1 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libjson-perl all 4.10000-1 [87.5 kB]
Get:2 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 postgresql-client-common all 278 [47.1 kB]
Get:3 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libio-pty-perl amd64 1:1.20-1+b3 [34.3 kB]
Get:4 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libipc-run-perl all 20231003.0-2 [101 kB]
Get:5 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 postgresql-common-dev all 278 [72.4 kB]
Get:6 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 ssl-cert all 1.1.3 [16.8 kB]
Get:7 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 postgresql-common all 278 [112 kB]
Get:8 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libcommon-sense-perl amd64 3.75-3+b5 [22.9 kB]
Get:9 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libtypes-serialiser-perl all 1.01-1 [12.2 kB]
Get:10 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libjson-xs-perl amd64 4.040-1~deb13u1 [91.0 kB]
Fetched 597 kB in 0s (4,336 kB/s)           
Preconfiguring packages ...
Selecting previously unselected package libjson-perl.
(Reading database ... 56737 files and directories currently installed.)
Preparing to unpack .../0-libjson-perl_4.10000-1_all.deb ...
Unpacking libjson-perl (4.10000-1) ...
Selecting previously unselected package postgresql-client-common.
Preparing to unpack .../1-postgresql-client-common_278_all.deb ...
Unpacking postgresql-client-common (278) ...
Selecting previously unselected package libio-pty-perl.
Preparing to unpack .../2-libio-pty-perl_1%3a1.20-1+b3_amd64.deb ...
Unpacking libio-pty-perl (1:1.20-1+b3) ...
Selecting previously unselected package libipc-run-perl.
Preparing to unpack .../3-libipc-run-perl_20231003.0-2_all.deb ...
Unpacking libipc-run-perl (20231003.0-2) ...
Selecting previously unselected package postgresql-common-dev.
Preparing to unpack .../4-postgresql-common-dev_278_all.deb ...
Unpacking postgresql-common-dev (278) ...
Selecting previously unselected package ssl-cert.
Preparing to unpack .../5-ssl-cert_1.1.3_all.deb ...
Unpacking ssl-cert (1.1.3) ...
Selecting previously unselected package postgresql-common.
Preparing to unpack .../6-postgresql-common_278_all.deb ...
Adding 'diversion of /usr/bin/pg_config to /usr/bin/pg_config.libpq-dev by postgresql-common'
Unpacking postgresql-common (278) ...
Selecting previously unselected package libcommon-sense-perl:amd64.
Preparing to unpack .../7-libcommon-sense-perl_3.75-3+b5_amd64.deb ...
Unpacking libcommon-sense-perl:amd64 (3.75-3+b5) ...
Selecting previously unselected package libtypes-serialiser-perl.
Preparing to unpack .../8-libtypes-serialiser-perl_1.01-1_all.deb ...
Unpacking libtypes-serialiser-perl (1.01-1) ...
Selecting previously unselected package libjson-xs-perl.
Preparing to unpack .../9-libjson-xs-perl_4.040-1~deb13u1_amd64.deb ...
Unpacking libjson-xs-perl (4.040-1~deb13u1) ...
Setting up postgresql-client-common (278) ...
Setting up libio-pty-perl (1:1.20-1+b3) ...
Setting up libcommon-sense-perl:amd64 (3.75-3+b5) ...
Setting up ssl-cert (1.1.3) ...
Setting up libipc-run-perl (20231003.0-2) ...
Setting up libtypes-serialiser-perl (1.01-1) ...
Setting up libjson-perl (4.10000-1) ...
Setting up postgresql-common-dev (278) ...
Setting up libjson-xs-perl (4.040-1~deb13u1) ...
Setting up postgresql-common (278) ...
Creating config file /etc/postgresql-common/createcluster.conf with new version
Building PostgreSQL dictionaries from installed myspell/hunspell packages...
Removing obsolete dictionary files:
Created symlink '/etc/systemd/system/multi-user.target.wants/postgresql.service' → '/usr/lib/systemd/system/postgresql.service'.
Processing triggers for man-db (2.13.1-1) ...
```



```shell
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh

```

```
This script will enable the PostgreSQL APT repository on apt.postgresql.org on
your system. The distribution codename used will be trixie-pgdg.

Press Enter to continue, or Ctrl-C to abort.

Using keyring /usr/share/postgresql-common/pgdg/apt.postgresql.org.gpg
Writing /etc/apt/sources.list.d/pgdg.sources ...

Running apt-get update ...
Hit:1 http://mirrors.cloud.aliyuncs.com/debian trixie InRelease
Hit:2 http://mirrors.cloud.aliyuncs.com/debian trixie-updates InRelease
Hit:3 http://mirrors.cloud.aliyuncs.com/debian trixie-backports InRelease
Hit:4 http://mirrors.cloud.aliyuncs.com/debian-security trixie-security InRelease
Get:5 https://apt.postgresql.org/pub/repos/apt trixie-pgdg InRelease [241 kB]
Get:6 https://apt.postgresql.org/pub/repos/apt trixie-pgdg/main amd64 Packages [857 kB]                                                                                                                 
Fetched 1,098 kB in 1min 13s (15.1 kB/s)                                                                                                                                                                
Reading package lists... Done

You can now start installing packages from apt.postgresql.org.

Have a look at https://wiki.postgresql.org/wiki/Apt for more information;
most notably the FAQ at https://wiki.postgresql.org/wiki/Apt/FAQ
```

### 安装

```shell
apt install --no-install-recommends -y 'postgresql-16'

# --auto-remove 
```

```
Installing:                     
  postgresql-16

Installing dependencies:
  libicu76  libllvm19  libpq5  libxslt1.1  libz3-4  postgresql-client-16

Suggested packages:
  libpq-oauth  postgresql-doc-16

Summary:
  Upgrading: 0, Installing: 7, Removing: 0, Not Upgrading: 123
  Download size: 62.9 MB
  Space needed: 265 MB / 37.7 GB available

Continue? [Y/n] y
Get:1 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libicu76 amd64 76.1-4 [9,722 kB]
Get:2 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libz3-4 amd64 4.13.3-1 [8,560 kB]
Get:3 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libllvm19 amd64 1:19.1.7-3+b1 [26.0 MB]
Get:4 http://mirrors.cloud.aliyuncs.com/debian trixie/main amd64 libxslt1.1 amd64 1.1.35-1.2+deb13u3 [233 kB]
Get:5 https://apt.postgresql.org/pub/repos/apt trixie-pgdg/main amd64 libpq5 amd64 18.6-1.pgdg13+2 [266 kB]
Get:6 https://apt.postgresql.org/pub/repos/apt trixie-pgdg/main amd64 postgresql-client-16 amd64 16.15-1.pgdg13+2 [1,973 kB]
Get:7 https://apt.postgresql.org/pub/repos/apt trixie-pgdg/main amd64 postgresql-16 amd64 16.15-1.pgdg13+2 [16.1 MB]                                                                                    
Fetched 62.9 MB in 14min 24s (72.8 kB/s)                                                                                                                                                                
Preconfiguring packages ...
Selecting previously unselected package libicu76:amd64.
(Reading database ... 56921 files and directories currently installed.)
Preparing to unpack .../0-libicu76_76.1-4_amd64.deb ...
Unpacking libicu76:amd64 (76.1-4) ...
Selecting previously unselected package libz3-4:amd64.
Preparing to unpack .../1-libz3-4_4.13.3-1_amd64.deb ...
Unpacking libz3-4:amd64 (4.13.3-1) ...
Selecting previously unselected package libllvm19:amd64.
Preparing to unpack .../2-libllvm19_1%3a19.1.7-3+b1_amd64.deb ...
Unpacking libllvm19:amd64 (1:19.1.7-3+b1) ...
Selecting previously unselected package libpq5:amd64.
Preparing to unpack .../3-libpq5_18.6-1.pgdg13+2_amd64.deb ...
Unpacking libpq5:amd64 (18.6-1.pgdg13+2) ...
Selecting previously unselected package libxslt1.1:amd64.
Preparing to unpack .../4-libxslt1.1_1.1.35-1.2+deb13u3_amd64.deb ...
Unpacking libxslt1.1:amd64 (1.1.35-1.2+deb13u3) ...
Selecting previously unselected package postgresql-client-16.
Preparing to unpack .../5-postgresql-client-16_16.15-1.pgdg13+2_amd64.deb ...
Unpacking postgresql-client-16 (16.15-1.pgdg13+2) ...
Selecting previously unselected package postgresql-16.
Preparing to unpack .../6-postgresql-16_16.15-1.pgdg13+2_amd64.deb ...
Unpacking postgresql-16 (16.15-1.pgdg13+2) ...
Setting up libpq5:amd64 (18.6-1.pgdg13+2) ...
Setting up libz3-4:amd64 (4.13.3-1) ...
Setting up libxslt1.1:amd64 (1.1.35-1.2+deb13u3) ...
Setting up libicu76:amd64 (76.1-4) ...
Setting up libllvm19:amd64 (1:19.1.7-3+b1) ...
Setting up postgresql-client-16 (16.15-1.pgdg13+2) ...
update-alternatives: using /usr/share/postgresql/16/man/man1/psql.1.gz to provide /usr/share/man/man1/psql.1.gz (psql.1.gz) in auto mode
Setting up postgresql-16 (16.15-1.pgdg13+2) ...
Creating new PostgreSQL cluster 16/main ...
/usr/lib/postgresql/16/bin/initdb -D /var/lib/postgresql/16/main --auth-local peer --auth-host scram-sha-256 --no-instructions
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.UTF-8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /var/lib/postgresql/16/main ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Asia/Shanghai
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok
Processing triggers for postgresql-common (293.pgdg13+1) ...
Building PostgreSQL dictionaries from installed myspell/hunspell packages...
Removing obsolete dictionary files:
Processing triggers for libc-bin (2.41-12+deb13u2) ...

```


```
Creating new PostgreSQL cluster 16/main ...
/usr/lib/postgresql/16/bin/initdb -D /var/lib/postgresql/16/main --auth-local peer --auth-host scram-sha-256 --no-instructions
The files belonging to this database system will be owned by user "postgres".
This user must also own the server process.

The database cluster will be initialized with locale "en_US.UTF-8".
The default database encoding has accordingly been set to "UTF8".
The default text search configuration will be set to "english".

Data page checksums are disabled.

fixing permissions on existing directory /var/lib/postgresql/16/main ... ok
creating subdirectories ... ok
selecting dynamic shared memory implementation ... posix
selecting default max_connections ... 100
selecting default shared_buffers ... 128MB
selecting default time zone ... Asia/Shanghai
creating configuration files ... ok
running bootstrap script ... ok
performing post-bootstrap initialization ... ok
syncing data to disk ... ok
Ver Cluster Port Status Owner    Data directory              Log file
16  main    5432 down   postgres /var/lib/postgresql/16/main /var/log/postgresql/postgresql-16-main.log

```



### 配置

#### 监听地址

```shell
cat /etc/postgresql/16/main/postgresql.conf | grep '#listen'
#listen_addresses = 'localhost'		# what IP address(es) to listen on;

# TO
listen_addresses = '*'		# what IP address(es) to listen on;
```

#### 内网远程登录

```shell
echo 'host all all 192.168.200.0/24 scram-sha-256' >> /etc/postgresql/16/main/pg_hba.conf

# /etc/postgresql/16/main/pg_hba.conf 文件追加下行内容
# host all all 221.181.179.52/32 scram-sha-256
```

#### 修改密码

```
sudo -u postgres psql

psql (16.15 (Debian 16.15-1.pgdg13+2))
Type "help" for help.

postgres=# alter user postgres with password 'XXXX';
ALTER ROLE

```

#### 检查修改结果

```
sudo -u postgres psql

psql (16.15 (Debian 16.15-1.pgdg13+2))
Type "help" for help.

postgres=# select usename, passwd from pg_shadow;
 usename  |                                                                passwd                                                                 
----------+---------------------------------------------------------------------------------------------------------------------------------------
 postgres | SCRAM-SHA-256$4096:38Im5tIKv98s4MTzAhL6BQ==$7ZseaybUTliiQUPdtq9bSRxCFFWCJC4i+tvITFIj5o4=:PlTANsrutdC3mQbTMfUEVTQBEHeMPtuG7yBvi2wYoPQ=
(1 row)
```

#### 修改数据目录
```
mkdir -p /data/postgresql/16/main
chown postgres:postgres /data/postgresql/16/main
chmod 700 /data/postgresql/16/main
systemctl stop postgresql@16-main
mv /var/lib/postgresql/16/main/* /data/postgresql/16/main

nano /etc/fstab
  /data/postgresql/16/main /var/lib/postgresql/16/main none bind 0 0

systemctl daemon-reload
mount -a
```


### 备份

```
cd /data/backup

# 备份数据库 james 为文件 james.dump 
# -F c 自定义文件格式
# -O 跳过所有者设置 (不执行 ALTER ... OWNER TO ... 这类语句)
# -f james.dump 备份文件
# -d james 数据库名称
sudo pg_dump -h localhost -p 5432 -U postgres -F c -O -f james.dump -d james


# =============
# && gzip -kf james.tar 备份成功后再压缩
sudo pg_dump -h localhost -p 5432 -U postgres -F t -O -f james.tar -d james && gzip -kf james.tar

```

### 恢复

```
sudo -u postgres psql

# LOGIN 登录权限
# NOSUPERUSER 非超级用户
# INHERIT 从父类继承权限
# CREATEDB 创建数据库权限
# NOCREATEROLE 无创建角色权限
# REPLICATION 复制备份权限
# PASSWORD 密码
CREATE ROLE jamesmail WITH
  LOGIN
  NOSUPERUSER
  INHERIT
  CREATEDB
  NOCREATEROLE
  REPLICATION
  PASSWORD 'XXXX';

# --role=jamesmail 
# -v -v 输出更详细的调试信息(并非所有版本都支持) OR 使用 --verbose 选项
# -C -d postgres 使用备份文件中的创建数据库命令 -d postgres 作为跳板连接数据库使用
# james.dump 备份文件
pg_restore -h localhost -p 5432 -U postgres -F c --role=jamesmail -v -v -C -d postgres james.dump 


# ON Windows 10 Postgresql 16 used DataGrip 2026.2.6 log
"C:/Program Files/PostgreSQL/16/bin/pg_restore.exe" --dbname=postgres --format=t --single-transaction --username=postgres --host=localhost --port=5432 C:\Users\chensheng\Desktop\z\postgres_localhost-2026_10_15_23_28_29-dump.tar
```

## pgAdmin4

```
windows7支持的版本v4.30

参考地址
https://pgadmin-archive.postgresql.org/pgadmin4/v4.30/windows/pgadmin4-4.30-x64.exe


```

## 表行数视图

```
# 查看登录用户全部表
root@debian13:/usr/bin# su - postgres
postgres@debian13:~$ psql
psql (16.15 (Debian 16.15-1.pgdg13+2))
Type "help" for help.

postgres=# \c james
You are now connected to database "james" as user "postgres".

james=# \d pg_catalog.pg_tables;
              View "pg_catalog.pg_tables"
   Column    |  Type   | Collation | Nullable | Default 
-------------+---------+-----------+----------+---------
 schemaname  | name    |           |          | 
 tablename   | name    |           |          | 
 tableowner  | name    |           |          | 
 tablespace  | name    |           |          | 
 hasindexes  | boolean |           |          | 
 hasrules    | boolean |           |          | 
 hastriggers | boolean |           |          | 
 rowsecurity | boolean |           |          | 

postgres=# select tablename from pg_catalog.pg_tables where tableowner = 'james';
           tablename            
--------------------------------
 james_domain
 james_mail_property
 james_mail_userflag
 james_mailbox_annotation
 james_mail_repos
 james_mail_store
 james_max_domain_message_count
 james_max_domain_storage
 james_max_global_message_count
 james_max_global_storage
 james_max_user_message_count
 james_max_user_storage
 james_quota_currentquota
 james_recipient_rewrite
 james_sieve_quota
 james_sieve_script
 james_subscription
 james_user
 openjpa_sequence_table
 james_mailbox
 james_mail
(21 rows)

james=# \d information_schema.tables;
                                 View "information_schema.tables"
            Column            |               Type                | Collation | Nullable | Default 
------------------------------+-----------------------------------+-----------+----------+---------
 table_catalog                | information_schema.sql_identifier |           |          | 
 table_schema                 | information_schema.sql_identifier |           |          | 
 table_name                   | information_schema.sql_identifier |           |          | 
 table_type                   | information_schema.character_data |           |          | 
 self_referencing_column_name | information_schema.sql_identifier |           |          | 
 reference_generation         | information_schema.character_data |           |          | 
 user_defined_type_catalog    | information_schema.sql_identifier |           |          | 
 user_defined_type_schema     | information_schema.sql_identifier |           |          | 
 user_defined_type_name       | information_schema.sql_identifier |           |          | 
 is_insertable_into           | information_schema.yes_or_no      |           |          | 
 is_typed                     | information_schema.yes_or_no      |           |          | 
 commit_action                | information_schema.character_data |           |          | 


```



```
# pgAdmin4 query tool 

-- drop view if exists james_table_rows_view;
create or replace view james_table_rows_view as 
select 'james_domain' as tablename,count(1) as rownum from james_domain union 
select 'james_mail_property' as tablename,count(1) as rownum from james_mail_property union 
select 'james_mail_userflag' as tablename,count(1) as rownum from james_mail_userflag union 
select 'james_mailbox_annotation' as tablename,count(1) as rownum from james_mailbox_annotation union 
select 'james_mail_repos' as tablename,count(1) as rownum from james_mail_repos union 
select 'james_mail_store' as tablename,count(1) as rownum from james_mail_store union 
select 'james_max_domain_message_count' as tablename,count(1) as rownum from james_max_domain_message_count union 
select 'james_max_domain_storage' as tablename,count(1) as rownum from james_max_domain_storage union 
select 'james_max_global_message_count' as tablename,count(1) as rownum from james_max_global_message_count union 
select 'james_max_global_storage' as tablename,count(1) as rownum from james_max_global_storage union 
select 'james_max_user_message_count' as tablename,count(1) as rownum from james_max_user_message_count union 
select 'james_max_user_storage' as tablename,count(1) as rownum from james_max_user_storage union 
select 'james_quota_currentquota' as tablename,count(1) as rownum from james_quota_currentquota union 
select 'james_recipient_rewrite' as tablename,count(1) as rownum from james_recipient_rewrite union 
select 'james_sieve_quota' as tablename,count(1) as rownum from james_sieve_quota union 
select 'james_sieve_script' as tablename,count(1) as rownum from james_sieve_script union 
select 'james_subscription' as tablename,count(1) as rownum from james_subscription union 
select 'james_user' as tablename,count(1) as rownum from james_user union 
select 'openjpa_sequence_table' as tablename,count(1) as rownum from openjpa_sequence_table union 
select 'james_mailbox' as tablename,count(1) as rownum from james_mailbox union 
select 'james_mail' as tablename,count(1) as rownum from james_mail; 
```

```

james=# select table_catalog,table_schema,table_name,table_type from information_schema.tables where table_schema = 'public' and  table_catalog = 'james';
select table_catalog,table_schema,table_name,table_type from information_schema.tables where table_schema = 'public' and  table_catalog = 'james';
 table_catalog | table_schema |           table_name           | table_type 
---------------+--------------+--------------------------------+------------
 james         | public       | james_domain                   | BASE TABLE
 james         | public       | james_mail_property            | BASE TABLE
 james         | public       | james_mail_userflag            | BASE TABLE
 james         | public       | james_mailbox_annotation       | BASE TABLE
 james         | public       | james_mail_repos               | BASE TABLE
 james         | public       | james_mail_store               | BASE TABLE
 james         | public       | james_max_domain_message_count | BASE TABLE
 james         | public       | james_max_domain_storage       | BASE TABLE
 james         | public       | james_max_global_message_count | BASE TABLE
 james         | public       | james_max_global_storage       | BASE TABLE
 james         | public       | james_max_user_message_count   | BASE TABLE
 james         | public       | james_max_user_storage         | BASE TABLE
 james         | public       | james_quota_currentquota       | BASE TABLE
 james         | public       | james_recipient_rewrite        | BASE TABLE
 james         | public       | james_sieve_quota              | BASE TABLE
 james         | public       | james_sieve_script             | BASE TABLE
 james         | public       | james_subscription             | BASE TABLE
 james         | public       | james_user                     | BASE TABLE
 james         | public       | openjpa_sequence_table         | BASE TABLE
 james         | public       | james_mailbox                  | BASE TABLE
 james         | public       | james_mail                     | BASE TABLE
 james         | public       | james_table_rows_view          | VIEW
 (22 rows)

```

## 增量备份前提

```
# pgAdmin4 query tool
# all tables add column updated_at

ALTER TABLE IF EXISTS public.james_domain 
ADD COLUMN updated_at timestamp without time zone NOT NULL DEFAULT localtimestamp;

# 未验证
--table='james_*' --where="james_*:updated_at > '2024-01-01'"
```

### 活动连接数

```
SELECT
    (SELECT * FROM pg_stat_activity) AS current_connections,
    current_setting('max_connections')::int AS max_connections;
```

### 常用方法

```
select now() as now;
-- 2026-11-27 07:37:41.536823 +00:00

select gen_random_uuid();
-- 8ef6650b-3470-4c7c-9060-aec9bd9006fa


-- 配置
show all;

select * from pg_settings where name like '%data%';

-- 空间整理
vacuum full ;

-- 空间退还给操作系统，且不停服
# 1. 数据库内创建扩展（需提前在操作系统安装对应版本的 pg_repack 包）
psql -d 数据库名 -c "CREATE EXTENSION IF NOT EXISTS pg_repack;"

# 2. 在服务器终端执行在线重组（--no-kill-backend 可避免强杀长事务）
pg_repack -d 数据库名 -t 你的表名 --no-kill-backend


-- 自动空间整理检查
-- autovacuum: on, track_counts: on
SELECT name, setting, unit, short_desc
FROM pg_settings
WHERE name IN ('autovacuum', 'track_counts', 'autovacuum_max_workers', 'autovacuum_naptime'); 

-- 最大行数后删除旧记录(环形滚动存储)
SELECT count(1) INTO row_count FROM temp_record;

-- IF row_count >= 100000 THEN
DELETE FROM temp_record
WHERE record_id IN (
    SELECT record_id FROM temp_record ORDER BY record_id ASC LIMIT 1000
)
-- END IF;

-- 读取预写式日志设置（Write-Ahead Logging，简称 WAL）
select * from pg_settings where name IN ('max_wal_size','wal_keep_size');
-- 预写式日志配置
ALTER SYSTEM SET max_wal_size = '4GB';
ALTER SYSTEM SET wal_keep_size = '1GB';
SELECT pg_reload_conf();

-- 分页
SELECT
    ROW_NUMBER() OVER (ORDER BY user_id ASC) AS row_number,
    user_id,
    user_name,view_name
FROM sys_user limit 10 offset 0;

-- row_num: rowNumber 1
-- limit: pageSize 10
-- offset: pageNumber 1, (pageNumber-1)*pageSize


-- Timezone
select * from pg_timezone_names where name like 'Africa/Nairobi';
select * from pg_timezone_abbrevs; -- 时区缩写
set timezone to 'Africa/Nairobi'; -- EAT
set timezone to 'Asia/Shanghai'; -- CST

```

### 查询列

```sql
SELECT 
    table_schema AS 模式名,
    table_name AS 表名,
    ordinal_position AS 列序号,
    column_name AS 列名,
    data_type AS 数据类型,
    character_maximum_length AS 字符最大长度,
    numeric_precision AS 数值精度,
    numeric_scale AS 小数位数,
    is_nullable AS 是否允许为空,
    column_default AS 默认值
FROM 
    information_schema.columns
WHERE 
    -- table_schema NOT IN ('information_schema', 'pg_catalog')
	table_schema = 'public' 
	and column_name in ('create_at','modify_at') 
	and data_type = 'timestamp without time zone'
	-- and data_type = 'timestamp with time zone'
ORDER BY 
    table_schema, 
    table_name, 
    ordinal_position;

-- 批量修改 data_type 
-- ALTER TABLE public.{table_name} ALTER COLUMN {column_name} TYPE timestamp with time zone ;
```

### 查询表定义

```
SELECT 
    *
FROM 
    information_schema.tables
WHERE 
	table_schema = 'public' 
ORDER BY 
    table_name, 
    table_type;
```

### 清理

```
# 查看数据存储目录
SHOW data_directory;
-- /Users/chensheng/Library/Application Support/Postgres/var-16

# 查看目录占用空间
du -sh var-16
-- 293M var-16

# 表行数统计
select count(*) from temp_record;

# 删除表记录
delete from temp_record;

# 清理表
vacuum full temp_record;

```

```
VACUUM [ ( option [, ...] ) ] [ table_and_columns [, ...] ]
VACUUM [ FULL ] [ FREEZE ] [ VERBOSE ] [ ANALYZE ] [ table_and_columns [, ...] ]

其中option可以是以下之一：

    FULL [ boolean ]
    FREEZE [ boolean ]
    VERBOSE [ boolean ]
    ANALYZE [ boolean ]
    DISABLE_PAGE_SKIPPING [ boolean ]
    SKIP_LOCKED [ boolean ]
    INDEX_CLEANUP { AUTO | ON | OFF }
    PROCESS_MAIN [ boolean ]
    PROCESS_TOAST [ boolean ]
    TRUNCATE [ boolean ]
    PARALLEL integer
    SKIP_DATABASE_STATS [ boolean ]
    ONLY_DATABASE_STATS [ boolean ]
    BUFFER_USAGE_LIMIT size

并且table_and_columns是：

    table_name [ ( column_name [, ...] ) ]

```




## ~~变更服务单元(未完成)~~

```shell
cat /usr/lib/systemd/system/postgresql@.service

## 脚本问题？
ExecStart=-/usr/bin/pg_ctlcluster --skip-systemctl-redirect %i start





sudo systemctl edit postgresql@16-main.service
# 添加内容
[Service]
Type=notify
NotifyAccess=all
#TimeoutStartSec=30
#TimeoutStopSec=60
#TimeoutSec=infinity

sudo systemctl daemon-reload

# 查看结果
sudo systemctl cat postgresql@16-main.service

sudo systemctl show postgresql@16-main.service | grep Timeout
# 输出内容
TimeoutStartUSec=infinity
TimeoutStopUSec=2min
TimeoutAbortUSec=2min
TimeoutStartFailureMode=terminate
TimeoutStopFailureMode=terminate
TimeoutCleanUSec=infinity
JobTimeoutUSec=infinity
JobRunningTimeoutUSec=infinity
JobTimeoutAction=none


sudo systemctl restart postgresql@16-main.service
# 输出内容
● postgresql@16-main.service - PostgreSQL Cluster 16-main
     Loaded: loaded (/usr/lib/systemd/system/postgresql@.service; enabled-runtime; preset: enabled)
    Drop-In: /etc/systemd/system/postgresql@16-main.service.d
             └─override.conf
     Active: active (running) since Sun 2026-09-20 05:25:27 UTC; 8min ago
 Invocation: 3287bd8f1fef45c48bf27b771267ff35
   Main PID: 1731 (postgres)
      Tasks: 6 (limit: 19132)
     Memory: 19.1M (peak: 27.4M)
        CPU: 314ms
     CGroup: /system.slice/system-postgresql.slice/postgresql@16-main.service
             ├─1731 /usr/lib/postgresql/16/bin/postgres -D /var/lib/postgresql/16/main -c config_file=/etc/postgresql/16/main/postgresql.conf
             ├─1732 "postgres: 16/main: checkpointer "
             ├─1733 "postgres: 16/main: background writer "
             ├─1735 "postgres: 16/main: walwriter "
             ├─1736 "postgres: 16/main: autovacuum launcher "
             └─1737 "postgres: 16/main: logical replication launcher "

Sep 20 05:25:25 debian13 systemd[1]: Starting postgresql@16-main.service - PostgreSQL Cluster 16-main...
Sep 20 05:25:27 debian13 systemd[1]: Started postgresql@16-main.service - PostgreSQL Cluster 16-main.



```



## ~~禁用集群~~

```shell
cat /etc/postgresql-common/createcluster.conf | grep '^create_main_cluster';
#create_main_cluster = true

nano /etc/postgresql-common/createcluster.conf
create_main_cluster = false

```


## ~~创建集群~~

```shell
sudo pg_createcluster 16 main
```