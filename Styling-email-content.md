If you use [Roadie](https://github.com/Mange/roadie-rails), you can style the emails and apply some transforms to ensure the content looks OK.

First, the email template (`app/views/layouts/mailer.html.erb`):

```erb
<!DOCTYPE html>
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
  <%= stylesheet_link_tag 'email' %>
</head>
<body>
<div id="email-content">
  <%= yield %>
</div>
</body>
</html>
```

Email styles (`email.scss`):

```scss
@import "variables";
// @import "coderay"; // only if you use the CodeRay plugin
@import "thredded/base";
@import "thredded/components/post";
@import "thredded/components/onebox";

#email-content {
  font-family: $thredded-base-font-family;
  color: $text-color;
  -webkit-font-smoothing: antialiased;
  font-size: 16px;
  line-height: 1.5;
}

a {
  @extend %thredded--link;
}

blockquote.thredded--post--content {
  margin: 0 0 0.75rem;
  border-left: solid 5px $thredded-blockquote-border-color;
  padding: ($thredded-small-spacing / 2) $thredded-small-spacing;
}

hr {
  @extend %thredded--hr;
}

.thredded--email-post {
  &--author {
    margin-bottom: 1em;
  }

  .onebox-wrapper-table {
    width: 100%;
    td {
      border: $thredded-base-border;
      text-align: left;
      padding: $thredded-small-spacing;
      > aside.onebox {
        margin-bottom: 0;
        padding: 0;
        border: 0;
        box-shadow: none;
      }
    }
  }

  aside.onebox {
    margin-bottom: $thredded-small-spacing;
  }
}
```


Thredded initializer (`config/initializers/thredded.rb`):

```ruby
Rails.application.config.to_prepare do
  Thredded::BaseMailer.class_eval do
    include Roadie::Rails::Automatic
    layout 'mailer'
  end
end
```

Roadie initializer (`config/initializers/roadie.rb`):

```ruby
Rails.application.config.roadie.before_transformation = Thredded::EmailTransformer
```