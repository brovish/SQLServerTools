# SQL Server Scripts Repository

Репозиторий содержит полезные скрипты для анализа, разработки и обслуживания информационных систем на Microsoft SQL Server.

## Repository Structure

The repository has been restructured to support modular development with clear separation of concerns:

- **[src/](src/)** - All SQL scripts and modules
- **[docs/](docs/)** - High-level documentation, guides, and tutorials
- **[tools/](tools/)** - Helper scripts and utilities

## Available Modules

| № | Module | Description |
| - | ------ | ----------- |
| 1 | [common-info](src/common-info) | Скрипты общего назначения для просмотра состояния и настроек инстанса |
| 2 | [data-model-info](src/data-model-info) | Просмотр модели данных и других связанных объектов |
| 3 | [databases-info](src/databases-info) | Информация о базах данных |
| 4 | [statistics](src/statistics) | Информация об статистиках, вопросах производительности и их анализе |
| 5 | [indexes](src/indexes) | Информация об индексах, вопросах производительности и их анализе |
| 6 | [file-groups](src/file-groups) | Информация о файловых группах |
| 7 | [partitioned-tables-indexes](src/partitioned-tables-indexes) | Секционирование таблиц и индексов |
| 8 | [performance](src/performance) | Производительность и оптимизация запросов, настроек сервера и поиск узких мест |
| 9 | [backup-info](src/backup-info) | Резервное копирование и восстановление данных |
| 10 | [maintenance](src/maintenance) | Обслуживание баз данных и сервера |
| 11 | [oneC-extended-settings](src/oneC-extended-settings) | Инструмент для поддержки произвольных индексов, изменение существующих объектов, сжатия таблиц и индексов для баз 1С:Предприятия |
| 12 | [bcp](src/bcp) | Работа с утилитой Bulk Insert Program (BCP) |
| 13 | [alwayson](src/alwayson) | О работе с группами высокой доступности AlwaysOn, настройке WSFC |
| 14 | [diagnostics](src/diagnostics) | Диагностика работы SQL Server |
| 15 | [fulltext-search](src/fulltext-search) | Полнотекстовый поиск и все что с ним связано |
| 16 | [replication](src/replication) | Репликация данных в SQL Server |

## Getting Started

1. Browse the [src/](src/) directory to find scripts relevant to your needs
2. Check the [docs/](docs/) directory for detailed documentation and guides
3. Use [tools/](tools/) for helper scripts and utilities

## Module Navigation

Each module contains T-SQL scripts for specific SQL Server functionality:

- **common-info** - Server instance information, active connections, and general settings
- **data-model-info** - Schema information, dependencies, tables, views, and stored procedures
- **databases-info** - Database configuration and properties
- **statistics** - Statistics management and analysis
- **indexes** - Index maintenance, fragmentation analysis, and optimization
- **file-groups** - File group management and optimization
- **partitioned-tables-indexes** - Table and index partitioning
- **performance** - Query performance tuning, CPU/IO analysis, and wait statistics
- **backup-info** - Backup history and configuration
- **maintenance** - Database maintenance plans and jobs
- **oneC-extended-settings** - Custom tools for 1C:Enterprise database extensions
- **bcp** - Bulk Copy Program utilities
- **alwayson** - High availability and disaster recovery
- **diagnostics** - Extended Events, Performance Counters, and diagnostics
- **fulltext-search** - Full-text search configuration and maintenance
- **replication** - Replication monitoring and management

# Полезные ссылки

* [MS SQL Server](https://docs.microsoft.com/ru-ru/sql/) - вся официальная информация о СУБД MS SQL Server
* [Tigertoolbox](https://github.com/Microsoft/tigertoolbox) - репозиторий с полезными инструментами от Tiger Team ([MSSQL Tiger Team](https://blogs.msdn.microsoft.com/sql_server_team/))
* [SQL-Server-First-Responder-Kit](https://github.com/BrentOzarULTD/SQL-Server-First-Responder-Kit) - скрипты и другая полезная информация от великого и ужасного (в хорошем смысле!) [Brent Ozar](https://github.com/BrentOzar) и [его команды](https://github.com/BrentOzarULTD)
* [Exploring Your SQL Server Databases with T-SQL](https://www.red-gate.com/simple-talk/sql/database-administration/exploring-your-sql-server-databases-with-t-sql/) - статья о исследование сервера MS SQL Server с помощью T-SQL ([Scott Swanberg](https://www.red-gate.com/simple-talk/author/scott-swanberg/))
* [Утки, Таиланд и T-SQL… или что может подстерегать программистов при работе с SQL Server?](https://habrahabr.ru/post/315142/) - все что нужно знать о странностях MS SQL Server ([Sergey Syrovatchenko](https://habrahabr.ru/users/AlanDenton/))
* [Useful links, scripts, tools and best practice for Microsoft SQL Server Database](https://github.com/ktaranov/sqlserver-kit) - полезные материалы из разряда "best practice" для MS SQL Server ([Konstantin Ktaranov](https://github.com/ktaranov))
* [Статистика ожиданий SQL Server'а или пожалуйста, скажите мне, где болит](https://habrahabr.ru/post/216309/) - Интересная информация об ожиданиях MS SQL Server ([Алексей Бородин](https://habrahabr.ru/users/minamoto/))
* [Улучшения tempdb в SQL Server 2016](http://sqlcom.ru/dba-tools/tempdb-in-sql-server-2016/) - Информация по оптимизации базы TempDB и мониторинга проблем с ней ([Зайцев Дмитрий](http://sqlcom.ru/author/sqlcom/))
* [Оптимизация временной БД (tempdb)](https://minyurov.com/2016/07/24/mssql-tempdb-opt/) - Дополнительные сведения по оптимизации базы TempDB ([Сергей Минюров](https://minyurov.com/author/minyurov/))
* [Стандарт оформления T-SQL](https://github.com/lestatkim/opensql/blob/master/tsql_standart.md) - Оформление кода T-SQL ([Lestat Kim](https://github.com/lestatkim))
* [Утилиты для MS SQL Server DBA](https://github.com/jobgemws/Projects-MS-SQL-Server-DBA) - Утилиты для DBA MS SQL Server ([Evgeniy Gribkov](https://github.com/jobgemws))
* [Данные JSON в SQL Server 2016/2017](https://docs.microsoft.com/ru-ru/sql/relational-databases/json/json-data-sql-server) - Работа с JSON в MS SQL Server
* [Создаем свои индексы для баз 1С. Со своей структурой и настройками!](https://infostart.ru/public/936914/) - Статья об использовании собственных индексов в информационных базах 1С:Предприятие 8.x. ([Permitin Yury](https://github.com/YPermitin))
* [Файловые группы MS SQL Server и 1С:Предприятие 8.x](https://ypermitin.github.io/FileGroupsAnd1C) - Описание примера использования файловых групп в информационой базе 1С:Предприятия 8.x ([Permitin Yury](https://github.com/YPermitin))
* [Секционирование таблиц и индексов в мире 1С](https://infostart.ru/public/975144/) - Использование секционирования для баз 1С, сложности и подводные камни. ([Permitin Yury](https://github.com/YPermitin))
* [Cannot insert duplicate key. Кто виноват и что делать](https://infostart.ru/public/1010017/) - Информация по ошибке дублирования записи в уникальном индексе в контексте платформы 1С:Предприяние. ([Permitin Yury](https://github.com/YPermitin))
* [Быстрее чем INSERT! BULK-операции и примеры использования](https://infostart.ru/public/1009357/) - Использование BULK-операций в контексте платформы 1С:Предприятие и не только. ([Permitin Yury](https://github.com/YPermitin))
* [Как разбить базу на файлы и не сойти с ума](https://infostart.ru/public/1039011/) - Описание разбиения базы данных на отдельные файлы с помощью файловых групп и нюансы для баз 1С. ([Permitin Yury](https://github.com/YPermitin))
* [Самый быстрый шринк на Диком Западе](https://infostart.ru/public/1031815/) - о шринке баз данных и связанная полезная информация.

# Информация о производительности

* [Мониторинг Microsoft SQL Server «на коленке»](https://habrahabr.ru/post/317426/) - пример решения, когда мониторинг SQL Server'а нужно настроить еще вчера. ([IndiraGandhi](https://habrahabr.ru/users/IndiraGandhi/))
* [Высокая нагрузка дисковой подсистемы на сервере СУБД MS SQL Server](https://its.1c.ru/db/metod8dev#content:5813:hdoc)
* [Высокая нагрузка на CPU MS SQL Server](https://its.1c.ru/db/metod8dev/content/5861/hdoc)
* [Running SQL Server on Machines with More Than 8 CPUs per NUMA Node May Need Trace Flag 8048](https://blogs.msdn.microsoft.com/psssql/2015/03/02/running-sql-server-on-machines-with-more-than-8-cpus-per-numa-node-may-need-trace-flag-8048/) - оптимизация SQL Server при наличии более 8 логических процессоров.

## Блог [Paul S. Randal](https://www.sqlskills.com/blogs/paul/)

* [Advanced SQL Server performance tuning](https://www.sqlskills.com/blogs/paul/advanced-performance-troubleshooting-waits-latches-spinlocks/)
* [A SQL Server DBA myth a day: (12/30) tempdb should always have one data file per processor core](https://www.sqlskills.com/blogs/paul/a-sql-server-dba-myth-a-day-1230-tempdb-should-always-have-one-data-file-per-processor-core/)
* [Inside The Storage Engine: GAM, SGAM, PFS and other allocation maps](https://www.sqlskills.com/blogs/paul/inside-the-storage-engine-gam-sgam-pfs-and-other-allocation-maps/)
* [Inside the Storage Engine: Using DBCC PAGE and DBCC IND to find out if page splits ever roll back](https://www.sqlskills.com/blogs/paul/inside-the-storage-engine-using-dbcc-page-and-dbcc-ind-to-find-out-if-page-splits-ever-roll-back/)

# Отказ от ответственности

Все содержимое репозитория предоставляется "AS-IS". Автор не несет ответственности за использование предоставленного материала.
