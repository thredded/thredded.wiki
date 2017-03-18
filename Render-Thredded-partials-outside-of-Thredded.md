First, whitelist the parts of `rack.env` required to identify the current user in `ActionController::Renderer` ([more information](http://blog.bigbinary.com/2016/01/08/rendering-views-outside-of-controllers-in-rails-5.html)). If you use Devise, the key that you need to whitelist is `warden`:

```ruby
# config/initializers/application_controller_renderer.rb
ActionController::Renderer::RACK_KEY_TRANSLATION['warden'] ||= 'warden'
```

Now you can render any Thredded partial like so:

```ruby
<%= Thredded::ApplicationController.renderer.new(request.env)
      .render(partial: 'thredded/shared/nav') %>
```