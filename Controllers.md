# Controllers

`src/controllers/my_demo_controller.cr`

The Controller inherits from HTTP::Handler which is the middleware similar to
Rack's middleware.  The handlers are chained together in a linked-list and
each will perform some action against the HTTP::Server::Context and then call
the next handler in the chain.  The router will continue this chain for a
specific route.  The final handler should return the String that will be
rendered as the body and then the chain will unwind and perform post handling.


An example of a controller:
```
# src/controllers/my_demo_controller.cr

require "../models/post"

module MyDemoController
  class Index < Kemalyst::Controller
    def call(context)
      posts = Post.all("ORDER BY created_at DESC")
      render "post/index.ecr", "main.ecr"
    end
  end
end
```

There are several helper macros that set content type and response.  
```
  render "filename.ecr" # renders an .ecr template
  render "filename.ecr", "layout.ecr" # renders an .ecr template with layout
  redirect "path" # redirect to path
  text "body", 200 #render text/plain response with status code of 200
  json "{}".to_json, 200 #render application/json with status code of 200
  html "<html></html>", 200 #render text/html with status code of 200
```
