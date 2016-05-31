# Models
`src/models/my_model.cr`

The models are a simple ORM mechanism that will map objects to tuples.  The
mapping is done using a `sql_mapping` macro.

An example `models/post.cr`
```
require "kemalyst"
require "kemalyst/adapter/pg"

class Post < Kemalyst::Model
  adapter pg

  sql_mapping({
    name: ["VARCHAR(255)", String],
    body: ["TEXT", String]
  })

end

```
The mapping will automatically create the id, created_at and updated_at column
mapping that follows the active_record convention in Rails.

There are several methods that are provided in the model.
- self.drop - "Drop table..."
- self.create - "Create table..."
- self.clear - "DELETE from table;"
- save - "Insert or Update depending on if ID is set"
- destroy - "Delete from table where id = this.id;"
- all(where) "Select * from table #{where};"
- find(id) - Select * from table where id = this.id limit 1;"
