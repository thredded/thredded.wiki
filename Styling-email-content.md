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
require_dependency 'roadie_transforms'
Rails.application.config.roadie.before_transformation = RoadieTransforms
```

Roadie transforms (`lib/roadie_transforms.rb`):

```ruby
# frozen_string_literal: true

module RoadieTransforms
  def self.call(dom, *)
    [
        RoadieTransforms::Katex,
        RoadieTransforms::MapsOnebox,
        RoadieTransforms::YoutubeOnebox,
        RoadieTransforms::Onebox
    ].each { |t| t.(dom) }
  end

  module Base
    def paragraph(doc, child)
      Nokogiri::XML::Node.new('p', doc).tap do |p|
        p.add_child child
      end
    end

    def anchor(doc, href, target: '_blank', content: href)
      Nokogiri::XML::Node.new('a', doc).tap do |a|
        a['href'] = href
        a['target'] = target
        a.content = content
      end
    end
  end

  module Katex
    extend Base

    def self.call(doc)
      doc.css('.katex').each do |katex|
        math = katex.at('math')
        math['class'] = nil
        katex.swap math
      end
    end
  end

  module MapsOnebox
    extend Base

    def self.call(doc)
      doc.css('.maps-onebox').each do |maps_onebox|
        url = maps_onebox.at('iframe')['src'].to_s
        maps_onebox.swap(
            paragraph(doc, anchor(doc, url.sub('&output=embed', '')))
        )
      end
    end
  end

  module YoutubeOnebox
    extend Base

    def self.call(doc)
      doc.css('.thredded--embed-16-by-9').each do |embed|
        url = embed.at('iframe')['src'].to_s
        next unless url.start_with?('https://www.youtube.com')
        video_id = %r{/embed/(.+?)(\?|$)}.match(url)[1]
        embed.swap(
            paragraph(doc, anchor(doc, "https://youtu.be/#{video_id}"))
        )
      end
    end
  end

  module Onebox
    def self.call(doc)
      doc.css('aside.onebox').each do |onebox|
        table = Nokogiri::XML::Node.new('table', doc)
        table['class'] = 'onebox-wrapper-table'
        onebox.swap table
        table
            .add_child(Nokogiri::XML::Node.new('tr', doc))
            .add_child(Nokogiri::XML::Node.new('td', doc))
            .add_child(onebox)
      end
    end
  end
end
```