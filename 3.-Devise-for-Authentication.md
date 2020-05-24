Insert into Gem File:

```bash
gem 'devise'
```

Inside Terminal Run:
```bash
bundle install
```

Set up devise in the app:
```bash
rails g devise:install
```

This will create 2 classes:

* The Table:
![](https://i.postimg.cc/13F4c7XH/Screen-Shot-2020-05-24-at-2-10-48-PM.png)

* The Model
![App/Model/user.rb](https://i.postimg.cc/Pq2Hm1Wy/Screen-Shot-2020-05-24-at-2-15-29-PM.png)

In order to integrate the table create into the database, run the following on terminal:
```bash
rails db:migrate
```
The console will display:
![](https://i.postimg.cc/hjm1x1xQ/Screen-Shot-2020-05-24-at-2-38-09-PM.png)

