
## Connecting

```ruby
    @db = CouchRest.database("http://127.0.0.1:5984/couchrest-test")
    
```

CouchRest.database! creates the database if it doesn't already

```ruby
    @db = CouchRest.database!("http://127.0.0.1:5984/couchrest-test")
```

## Creating, saving, and fetching Documents

```ruby
    # create
    response = @db.save_doc({:key => 'value', 'another key' => 'another value'})
    # => {"ok"=>true, "id"=>"e0d70033da0fad3707fed320bd5e5de2", "rev"=>"1-cbb61d1f90f7c01b273737702265b6c8"}
    
    # fetch by id
    doc = @db.get(response['id'])
    # => #<CouchRest::Document _id: "e0d70033da0fad3707fed320bd5e5de2", _rev: "1-cbb61d1f90f7c01b273737702265b6c8", key: "value", another key: "another value">
    
    # update
    doc["boogie"] = true
    @db.save_doc(doc)
    # => {"ok"=>true, "id"=>"e0d70033da0fad3707fed320bd5e5de2", "rev"=>"2-3b067cc9f01fdf25814445088403382c"}
    
    doc["_rev"]
    # => "2-3b067cc9f01fdf25814445088403382c" <- notice it modified the doc _rev
```

## Manipulating a CouchRest::Document helper methods

### #to_json

```ruby
    doc.to_json
    # => "{\"_id\":\"e0d70033da0fad3707fed320bd5e5de2\",\"_rev\":\"1-cbb61d1f90f7c01b273737702265b6c8\",\"key\":\"value\",\"another key\":\"another value\"}"
```

### #to_hash
    
```ruby
    pp doc.to_hash
    # {"_id"=>"e0d70033da0fad3707fed320bd5e5de2",
    #  "_rev"=>"1-cbb61d1f90f7c01b273737702265b6c8",
    #  "key"=>"value",
    #  "another key"=>"another value"}
```
    
### #save

```ruby
    doc["_rev"]
    # => "1-cbb61d1f90f7c01b273737702265b6c8"
    
    doc["another key"] = "boogie"
    doc.save
    # => true
    
    # The _rev is automatically updated
    doc["_rev"]
    # => "2-3b067cc9f01fdf25814445088403382c"
```

## Bulk Save:

```ruby
    pp @db.bulk_save([
      {"wild" => "and random"},
      {"mild" => "yet local"},
      {"another" => ["set","of","keys"]}
    ])
    # [{"id"=>"e0d70033da0fad3707fed320bd5e5b5e",
    #   "rev"=>"1-ba668e67fa88ff8c39bb26f0023f5006"},
    #  {"id"=>"e0d70033da0fad3707fed320bd5e51fa",
    #   "rev"=>"1-8b763b91759b1db7cd9683eb5290b6a9"},
    #  {"id"=>"e0d70033da0fad3707fed320bd5e4a72",
    #   "rev"=>"1-9357f0bc3307f4e1391b82b263be637c"}]
```

## Creating and Querying Views:

```ruby
    @db.save_doc({
      "_id" => "_design/first", 
      :views => {
        :test => {
          :map => "function(doc){for(var w in doc){ if(!w.match(/^_/))emit(w,doc[w])}}"
          }
        }
      })
    puts @db.view('first/test')['rows'].inspect 
```
## Connecting

```ruby
    @db = CouchRest.database("http://127.0.0.1:5984/couchrest-test")
    
    # CouchRest.database! creates the database if it doesn't already
    @db = CouchRest.database!("http://127.0.0.1:5984/couchrest-test")
```

## Fetching Documents

```ruby
    response = @db.save_doc({:key => 'value', 'another key' => 'another value'})
    # => {"ok"=>true, "id"=>"e0d70033da0fad3707fed320bd5e5de2", "rev"=>"1-cbb61d1f90f7c01b273737702265b6c8"}
    
    doc = @db.get(response['id'])
    # => #<CouchRest::Document _id: "e0d70033da0fad3707fed320bd5e5de2", _rev: "1-cbb61d1f90f7c01b273737702265b6c8", key: "value", another key: "another value">
```

## Manipulating a CouchRest::Document helper methods

### #to_json, #to_hash

```ruby
    doc.to_json
    # => "{\"_id\":\"e0d70033da0fad3707fed320bd5e5de2\",\"_rev\":\"1-cbb61d1f90f7c01b273737702265b6c8\",\"key\":\"value\",\"another key\":\"another value\"}"
    
    pp doc.to_hash
    # {"_id"=>"e0d70033da0fad3707fed320bd5e5de2",
    #  "_rev"=>"1-cbb61d1f90f7c01b273737702265b6c8",
    #  "key"=>"value",
    #  "another key"=>"another value"}
    
```

### #save

```ruby
    doc["_rev"]
    # => "1-cbb61d1f90f7c01b273737702265b6c8"
    
    doc["another key"] = "boogie"
    doc.save
    # => true
    
    # The _rev is automatically updated
    doc["_rev"]
    # => "2-3b067cc9f01fdf25814445088403382c"
```

## Bulk Save:

```ruby
    pp @db.bulk_save([
      {"wild" => "and random"},
      {"mild" => "yet local"},
      {"another" => ["set","of","keys"]}
    ])
    # [{"id"=>"e0d70033da0fad3707fed320bd5e5b5e",
    #   "rev"=>"1-ba668e67fa88ff8c39bb26f0023f5006"},
    #  {"id"=>"e0d70033da0fad3707fed320bd5e51fa",
    #   "rev"=>"1-8b763b91759b1db7cd9683eb5290b6a9"},
    #  {"id"=>"e0d70033da0fad3707fed320bd5e4a72",
    #   "rev"=>"1-9357f0bc3307f4e1391b82b263be637c"}]
```

## Creating and Querying Views:

```ruby
    @db.save_doc({
      "_id" => "_design/first", 
      :views => {
        :test => {
          :map => "function(doc){for(var w in doc){ if(!w.match(/^_/))emit(w,doc[w])}}"
          }
        }
      })
    puts @db.view('first/test')['rows'].inspect 
```
