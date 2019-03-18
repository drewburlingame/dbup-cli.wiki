## Using Variables in Your Scripts

You can use variables in your scripts, which will be substituted with their real values. Suppose, we have a script with the following content:

```sql
-- 004.sql
print '$message$'
```

You should enclose variable name between '$' signs when using it in a script. Each of the used variables should be declared in your configuration file:

```yaml
  vars:
    message: Here you can write what you want to
```

Run `dbup upgrade` to see the result:

```bash
> dbup upgrade

Beginning transaction
Beginning database upgrade
Checking whether journal table exists..
Fetching list of already executed scripts.
Executing Database Server script '004.sql'
Checking whether journal table exists..
Here you can write what you want to

Upgrade successful
```

> Note! To see the script output in the console don't forget to turn this on in your config file (this is disabled by default):

```yaml
  logScriptOutput: yes
```

## Using Environment Variables

What if you want to use environment variables in your scripts? You can't do this directly, but you can use them in your configuration file. Let's see an example:

```yaml
    message: $env_var$
```

You can use environment variables as a value of variables, declared in the config file. Create a new file script with the same content as in the example above:

```sql
-- 005.sql
print '$message$'
```

Set the environment variable 'env_var' and run migration to see the result:

```bash
> SET env_var=Hello from environment!
> dbup upgrade

Beginning transaction
Beginning database upgrade
Checking whether journal table exists..
Fetching list of already executed scripts.
Executing Database Server script '005.sql'
Checking whether journal table exists..
Hello from environment!

Upgrade successful
```

> Note. If you are wondering, why do not use environment variables directly in the scripts, this is because of security reasons. You can use only specified variables and can steal no variable from environment inadvertantly or intentionally.

## Using .env files

You can use '.env' file (or files) to store environment variables' values. Format of the file is pretty simple. Each line of the file contains a variable's name and value separated by the sign '=', for example:

```bash
VAR1=VALUE1
VAR2=VALUE2
```

DbUp-Cli uses all the sources of environment variables in certain order:

* OS (process) environment variables;
* '.env' in the current folder;
* '.env' next to a configuration file, whether default 'dbup.yml' file or specified via command line;
* Additional files, specified in the command line. In this case you should use '-e' or '--env' option to specify one or more files, each of them can have any name:

```bash
dbup upgrade -e "file.1.env" "relative-path/file.2.txt" "absolute-path\file.3.txt"
```

An environment variable will be overriden with the variable with the same name declared in the '.env' file in the current directory, which will be overriden by the next one from the '.env', placed next to the configuration file, and then will have been overriden by variables in files 'file.1.env', 'file.2.txt' and so on. The last ones are applying in order of occurence in a command line.