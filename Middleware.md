### Middleware HTTP::Handlers

There are 6 handlers that are pre-configured for Kemalyst:
 - Logger.instance(@logger) - Logs all requests/responses to the `@logger` provided
 - Error.instance - Handles any Exceptions and renders a response.
 - Static.instance - Delivers any static assets from the `./public` folder.
 - Session.instance - Provides a Cookie Session that can be accessed from the `context.session`
 - Params.instance - Unifies the parameters into `context.params`
 - Router.instance - Routes requests to other handlers\controllers based on the HTTP method and path.

You may want to add, replace or remove handlers based on your situation.  You can do that in the
Application configuration `config/application.cr`:

```
Kemalyst::Application.config do |config|
  # handlers will be chained in the order provided
  config.handlers = [
    Kemalyst::Handler::Logger.instance(config.logger),
    Kemalyst::Handler::Error.instance,
    # Kemalyst::Handler::Static.instance, # Disable Static and Session handlers since this is a REST Service
    # Kemalyst::Handler::Session.instance,
    Kemalyst::Handler::Params.instance,
    Kemalyst::Handler::Cors.instance, # Enable CORS for cross site capabilities
    Kemalyst::Handler::Router.instance
  ]
end
```
