```ruby
    +----------------+
    | user           |
    +----------------+
+---> id             |
|   | name           |
|   | email          |
|   | password       |
|   | remember_token |
|   | created_at     |
|   | modified_at    |
|   +----------------+
|
|
|   +--------------+          +--------------+         +-------------+
|   | post         |          | routes       |         | points      |
|   +--------------+          +--------------+         +-------------+
|   | id           <-----+    | id           <----+    | id          |
+---+ author_id    |     +----+ post_id      |    +----+ route_id    |
    | title        |          | type         |         | lng         |
    | body         |          | published_at |         | lat         |
    | published_at |          | created_at   |         | bearing     |
    | created_at   |          | modified_at  |         | speed       |
    | modified_at  |          +--------------+         | altitude    |
    +--------------+                                   | hdop        |
                                                       | recorded_at |
                                                       | created_at  |
                                                       | modified_at |
                                                       +-------------+
```