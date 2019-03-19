## Installation

First of all, you should install [.Net Core Runtime](https://dotnet.microsoft.com/download) 2.1 or later. You can choose the appropriate version for your operating system.

From console run the following command:

```bash
dotnet tool install --global dbup-cli
```

The tool is available now anyware in your system. You can check this by typing:

```bash
dbup --version
```

To uninstall the tool type the following command:

```bash
dotnet tool uninstall -g dbup-cli
```

## Getting Started

Go to any empty folder and put there one or more SQL-scripts. Each of the scripts should have an extension ".sql". Each script can contain any SQL instruction supported by your DBMS. The scripts wil be executed one by one in alphabetical order. Thus, you should chose script naming convensions first. E.g. let's add two files. You can leave them empty for learning puposes.

```bash
001.sql
002.sql
```

Next step is to create a configuration file. Open console, go to the scripts folder and run [init](../Command-Line-Options#init) command:

```bash
dbup init
```

This command creates a default configuration file for migrations named dbup.yml. Open the file to see it. It contains something like this:

```yaml
dbUp:
  version: 1
  provider: sqlserver
  connectionString: $CONNSTR$
# ... other options
```

In case you are using MS SQL Server as a database server you can just set up an environment variable with a connection string to a database to upgrade without touching the config itself. For example:

```bash
SET CONNSTR=Data Source=(localdb)\dbup;Initial Catalog=MyDb;Integrated Security=True
```

Or you can put connection string to the configuration file directly if you want. 
Let's run a migration and see what happens:

```bash
> dbup upgrade

Cannot open database "MyDb" requested by the login. The login failed.
Login failed for user 'yourname'.
```

You see that we used [upgrade](../Command-Line-Options#upgrade) command and it said the database cannot be opened. This is because the database is not created yet. To create it simply put:

```bash
> dbup upgrade --ensure

Master ConnectionString => Data Source=(localdb)\dbup;Initial Catalog=master;Integrated Security=True;Password=
Created database MyDb
Beginning transaction
Beginning database upgrade
Checking whether journal table exists..
Journal table does not exist
Executing Database Server script '001.sql'
Checking whether journal table exists..
Creating the [SchemaVersions] table
The [SchemaVersions] table has been created
Executing Database Server script '002.sql'
Upgrade successful
```

Voila! The engine had created the database for us and than have executed our scripts. An option `--ensure` allow engine to create a new database if it doesn't exist. You can find more information [here](../Command-Line-Options#upgrade).  Try to run the same command one more time:

```bash
> dbup upgrade

Beginning transaction
Beginning database upgrade
Checking whether journal table exists..
Fetching list of already executed scripts.
No new scripts need to be executed - completing.
```

As you can see, no scripts have been executed. At any time you can use [status](../Command-Line-Options#status) command to check your database status:

```bash
> dbup status

Database is up-to-date. Upgrade is not required.
```

Add one more script file `003.sql` and run [status](../Command-Line-Options#status) comman again to see what happens:

```bash
> dbup status

Database upgrade is required.
You have 1 more scripts to execute.
```

If you want more detailed information, you can use additional options `-x` and `-n`:

```bash
> dbup status -x -n

Database upgrade is required.
You have 1 more script(-s) to execute.

These scripts will be executed:
    003.sql

Already executed scripts:
    001.sql
    002.sql
```

It may be happen so that you have already run `003.sql` on database and don't want to run it again as part of your migration process. You can mark scripts as executed without actually executing them with the [mark-as-executed](../Command-Line-Options#mark-as-executed) command. Just replace `update` with `mark-as-executed`:

```bash
> dbup mark-as-executed

Beginning transaction
Checking whether journal table exists..
Fetching list of already executed scripts.
Checking whether journal table exists..
Marking script 003.sql as executed
Script marking successful

> dbup status

Database is up-to-date. Upgrade is not required.
```

The last thing left to see. Suppose, you want to re-create your database. You can use [drop](../Command-Line-Options#drop) command with followed [upgrade](../Command-Line-Options#upgrade) with `--ensure` option. Let's do it:

```bash
> dbup drop

Master ConnectionString => Data Source=(localdb)\dbup;Initial Catalog=master;Integrated Security=True;Password=

Dropped database MyDb

> dbup upgrade --ensure
Master ConnectionString => Data Source=(localdb)\dbup;Initial Catalog=master;Integrated Security=True;Password=
Created database MyDb
Beginning transaction
Beginning database upgrade
Checking whether journal table exists..
Journal table does not exist
Executing Database Server script '001.sql'
Checking whether journal table exists..
Creating the [SchemaVersions] table
The [SchemaVersions] table has been created
Executing Database Server script '002.sql'
Executing Database Server script '003.sql'
Upgrade successful
```

That's all. Getting started is finished. Let's see at the more elaborate options.

## Configuration File

Let's take a closer look at a configuration file content and what else we can do with it. Just after completing the [init](../Command-Line-Options#init) command it looks like as this:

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

As it was mentioned earlier, you can create this file by [init](../Command-Line-Options#init) command:

```bash
dbup init
```

In this case the file will be created with the name 'dbup.yml' in the current directory, or you can specify the file name:

```bash
dbup init path/to/your/file.yml
```

The path can be absolute or relative against a current directory.

### Required options

Let's see at the top level options in the file. The only required ones are:

* `dbUp` - the root of a configuration;
* `version` - should be 1 for now;
* `provider` - the only supported provider is 'sqlserver' for now;
* `connectionString` - provider-specific connection string to database. You can use environment variables here, whether the whole string as in the example or the part of it (e.g. '`Data Source=myserver;Initial Catalog=mydb;Persist Security Info=True;User ID=user;Password=$PWD$`').

All other parameters are optional including `scripts` section, and have default values.

### Transaction Related Options

You can choose one of three modes by putting the value for the `transaction` option:

* `Single` - This mode will be used by default. All scripts will be executed in one transaction scope. If one of the scripts will be failed, all changes will be rolled back. Be careful with this mode because not all of the instructions can be rolled back. It depends on a database provider.
* `PerScript` - A new transaction will be created for each of the scripts.
* `None` - A transaction will not be used.

### Logging Options

You can enable or disable console output from DbUp engine and from scripts separately:

* logToConsole - yes by-default or no, if you don't want to see output from DbUp engine;
* logScriptOutput - no by-default or yes, if you want to see script output, for example the string `PRINT 'Hello from SQL-script'`in your SQL-script will print `Hello from SQL-script` to the console.

### Script selection

By-default, the tool finds only the `*.sql` files from a current directory, but you can use more complicated scenarious. You can have more than one group of scripts. Each of these groups has its own section under `scripts`. You can add as much groups as you want. To see, what the scripts actually will be executed with your settings, you can use [status](../Command-Line-Options#status) command, as we did earlier.

Let's continue our example. Create a new folder with name `views`, create a script with name '004.sql' inside it. Add a new script group to your config file. It is looks like this now:

```yaml
# other lines is ommited
  scripts:
    -   folder:                 # absolute or relative (to this file) path to a folder with *.sql files
        subFolders: no          # yes / no (default)
        order: 100              # script group order, default 100
        runAlways: no           # yes / no (default)
        encoding: utf-8         # scripts' encoding, default utf-8
        filter:                 # Wildcard or regex filter. Regex should be surrounded by forward slashes - for example /\d2\.sql/. By default, all scripts are included
        matchFullPath: no       # yes / no (default). If yes, then the filter is applied to a full file path
# ADDED LINE. Notice the dash sign:
    -   folder: views
```

The section `scripts` contains an array of objects with the following parameters:

* `folder` - a path to a folder that contains scripts. The path can be absolute or relative against to the configuration file folder.
* `subFolders` - `yes`, if you want to include subfolders, or `no` if you don't (this is the default behaviour).
* `encoding` - script files' encoding. You can use any supported encoding but I recommend to use 'utf-8' (which is by-default) or 'utf-16' encoding.
* `order` - order of the whole group of scripts, described by this section (folder and subfolders). See explanation below about script ordering.
* `runAlways` - if you want to run these scripts each time when the `dbup upgrade` command is executed, set this option to `yes`. This is a good idea to have a distinct folder with idempotent scripts to create or update views, stored procedures and so on and run them all after each upgrade.
* `filter` - Contains wildcard filter or regular expression. Notice, that you can grab only `*.sql` files regardless the fileter because the DbUp engine filters out `*.sql` files at first, and then applies the filter. The filter should match the whole file name including an extension, for example, `*_views.sql`. Of course, you can write something like the `*_views.*` and it finds the same `*.sql` files, but the `003_views.pl` file will not be found. If you want to use a regular expression, you should surround the filter by forward slashes. The file name is matched as a whole string, so you don't need to add '^' or '$' signs, but you still need to add a file extension, for example, `/\d{3}_[^\.]+\.sql/`, or ignore it (`/\d{3}_.+/`). The filter consider only a file name without an extension. You can set the `matchFullPath` option to `yes` to change this and force engine to use the full absolute file path in comparison.
* `matchFullPath` - Used with conjunction with `filter` option.

Notes about script ordering. The DbUp engine gathers all scripts into a plain list regardless their directories. Each script has an order and a file name without extension. The engine sorts all the scripts by the order at first and than by the name. All scripts in one group has the same order as you can see above.

## Variables section

The full explanation is provided in [Using Variables](Using-Variables.md) section.

