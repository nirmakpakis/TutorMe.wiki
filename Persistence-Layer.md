Creating table and model:
'''bash
rails generate model User
'''
** Adding columns ** to a table can be done from migrate file (It is created using the command above).

'''ruby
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
'''




We can manipulate database using migrate files. 

``` bash
rails console 
```

