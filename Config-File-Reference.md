## Overview

The overall structure of a configuration file is as follow:

```yaml
dbUp:
  version: 1                    # should be 1
  provider: sqlserver           # DB provider: sqlserver
  connectionString: $CONNSTR$   # Connection string to DB. For example, "Data Source=(localdb)\dbup;Initial Catalog=MyDb;Integrated Security=True" for sqlserver
  transaction: Single           # Single (default) / PerScript / None
  logScriptOutput: no           # yes / no (default)
  logToConsole: yes             # yes (default) / no
  scripts:
    -   folder:                 # absolute or relative (to this file) path to a folder with *.sql files
        subFolders: no          # yes / no (default)
        order: 100              # script group order, default 100
        runAlways: no           # yes / no (default)
        encoding: utf-8         # scripts' encoding, default utf-8
        filter:                 # Wildcard or regex filter. Regex should be surrounded by forward slashes - for example /\d2\.sql/. By default, all scripts are included
        matchFullPath: no       # yes / no (default). If yes, then the filter is applied to a full file path
  vars:                         # Variables substitution. You can use these variables in your scripts as $variable_name$
    # Var1: Value1
    # Var2: Value2
```

You can get this file by this command:

```bash
dbup init
```

In this case it will be created with the name 'dbup.yml' in the current directory, or you can specify the file name:

```bash
dbup init path/to/your/file.yml
```

The path can be absolute or relative against a current directory.

The only required options are:

* `dbUp` - the root of configuration;
* `version` - should be 1 for now;
* `provider` - the only supported provider is 'sqlserver' for now;
* `connectionString` - provider-specific connection string to database. You can use environment variables here whether the whole string as in the example or the part of it (for example: '`Data Source=myserver;Initial Catalog=mydb;Persist Security Info=True;User ID=user;Password=$PWD$`').

All other parameters are optional.

## Transaction Related Options

* `transaction` - You can choose one of the three modes:
  * `Single` - all scripts will be executed in one transaction scope. If one of the scripts will be failed, all changes will be rolled back. Be careful with this mode because not all of the instructions can be rolled back. It depends on database provider.
  * `PerScript` - Each script will be executed in his own transaction scope.
  * `None` - A transaction will not be used.

## Logging Options

You can enable or disable console output from DbUp engine and from scripts separately:

* logToConsole - yes by-default or no, if you don't want to see output from DbUp engine;
* logScriptOutput - no by-default or yes, if you want to see script output, for example the string `PRINT 'Hello from SQL-script'`in your SQL-script will print `Hello from SQL-script` to the console.

## Variables section

The full explanation is provided in [Using Variables](Using-Variables.md) section.

## Scripts section

By-default, the tool finds only the `*.sql` files from a current directory, but you can use more complicated conditions.

The section `scripts` contains an array of objects with the following parameters:

* `folder` - a path to a folder that contains scripts. The path can be absolute or relative against to the configuration file folder.
* `subFolders` - `yes`, if you want to include subfolders, or `no` if you don't (this is the default behaviour).
* `encoding` - script files' encoding. You can use any supported encoding but I recommend to use 'utf-8' (which is by-default) or 'utf-16' encoding.
* `order` - order of the whole group of scripts, described by this section (folder and subfolders). See explanation below about script ordering.
* `runAlways` - if you want to run these scripts each time when the `dbup upgrade` command is executed, set this option to `yes`. This is a good idea to have a distinct folder with idempotent scripts to create or update views, stored procedures and so on and run them all after each upgrade.
* `filter` - Contains wildcard filter or regular expression. Notice, that you can grab only `*.sql` files regardless the fileter because the DbUp engine filters out `*.sql` files at first, and then applies the filter. The filter should match the whole file name including an extension, for example, `*_views.sql`. Of course, you can write something like the `*_views.*` and it finds the same `*.sql` files, but the `003_views.pl` file will not be found. If you want to use a regular expression, you should surround the filter by forward slashes. The file name is matched as a whole string, so you don't need to add '^' or '$' signs, but you still need to add a file extension, for example, `/\d{3}_[^\.]+\.sql/`, or ignore it (`/\d{3}_.+/`). The filter consider only a file name without an extension. You can set the `matchFullPath` option to `yes` to change this and force engine to use the full absolute file path in comparison.
* `matchFullPath` - Used with conjunction with `filter` option.

Notes about script ordering. The DbUp engine gathers all scripts into a plain list regardless their directories. Each script has an order and a file name without extension. The engine sorts all the scripts by the order at first and than by the name. All scripts in one group has the same order as you can see above.