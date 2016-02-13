## sqlite3 dump
```sql
.mode csv 
-- use '.separator SOME_STRING' for something other than a comma.
.headers on 
.out file.dmp 
select * from MyTable;
```

## Nokogiri XPath search
```ruby
x.xpath '//div[@id="nav"]' # => [div1, div2]
x.at_css '//div[@id="nav"]' # => div1
```

## write script in rails
Simply require environment.rb in your script. If your script is located in the script directory of your Rails app do

```ruby
require File.expand_path('../../config/environment', __FILE__)
```

You can control the environment used (development/test/production) by setting the RAILS_ENV environment variable when running the script.
```bash
RAILS_ENV=production ruby script/test.rb
```