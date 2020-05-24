Creating table and model:
```bash
rails generate model User
```
Adding columns to a table can be done from migrate file (It is created using the command above).

```ruby
class CreateUsers < ActiveRecord::Migration[6.0]
  def change
    create_table :users do |t|
      t.string :first_name
      t.string :last_name
      t.string :email
      t.string :password_digest
      t.timestamps
    end
  end
end
```
Migrating the table

```bash
bundle exec rake db:migrate
```

Accessing database:

``` bash
rails console 
```
To make the console pretty we type pry.

```bash
pry 
```

Now we can create a user.

```bash
User.create!(first_name: "a", last_name: "a", email: "a@dev.com", password: "a")
```

As we can see the ID is created even though we didn't specify it:
![](https://i.postimg.cc/rsY2nSzC/Screen-Shot-2020-05-23-at-7-57-05-PM.png)
