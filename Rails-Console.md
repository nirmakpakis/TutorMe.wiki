## View Existing Tables:

This will go to rails database console.

```bash
rails db
```

Pretty print your query output:

```bash
.headers on
.mode columns
```
Show the tables:
```bash
.table
```

## Drop Table:

Go inside console:
```bash
rails console
```
Type in:
```bash
ActiveRecord::Migration.drop_table(:table_name)
```
Exit Console:
```bash
exit()
```












