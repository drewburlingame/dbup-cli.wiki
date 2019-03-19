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

Go to any empty folder and put there one or more SQL-scripts. Each of the scripts should have an extension ".sql". Each script can contain any SQL instruction supported by your DBMS. The scripts wil be executed one by one in alphabetical order. Thus, you should chose script naming convensions first. For example, you can name your scripts as these:

```bash
001.sql
002.sql
003.sql

and so on
```

Next step is to create a configuration file. Run console, go to the scripts folder and type the following:

```bash
dbup init
```

This command creates a default configuration file for migrations named dbup.yml. More options see [here](Command-Line-Options.md#init). Open the file to see it. It contains something like this:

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

