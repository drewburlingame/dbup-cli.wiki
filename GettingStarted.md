# Getting Started

## Installation

First of all, you should install [.Net Core Runtime](https://dotnet.microsoft.com/download) 2.1 or later. You can choose the appropriate version for your operating system.

From console run the following command:

```console
dotnet tool install --global dbup-cli
```

The tool now is available anyware in your system. You can check this by typing:

```console
dbup --version
```

## Basic usage

Go to any empty folder and put there one or more SQL-scripts. Each of the scripts should have an extension ".sql". Each script can contain any SQL instruction supported by your DBMS. The scripts wil be executed one by one in alphabetical order. Thus, you should chose script naming convensions first. For example, you can name your scripts as these:

```console
001_initial_db.sql
002_add_new_table.sql
003_add_column_XXX_to_table_NNN.sql

and so on
```

Next step is to create a migration config file. Run console, go to scripts folder and type the following command:

```console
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

```console
SET CONNSTR=Data Source=(localdb)\dbup;Initial Catalog=MyDb;Integrated Security=True
```

Or you can put connection string to the configuration file directly if you want. The last step is to run a migration:

```console
dbup upgrade

TBD: Here should be console output
```

Try to run the same command one more time:

```console
dbup upgrade

TBD: Here should be console output
```

As you can see, no scripts have been executed.

## How to uninstall

Type the command:

```console
dotnet tool uninstall -g dbup-cli
```