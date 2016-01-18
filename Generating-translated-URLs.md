If you would like to generate localized URLs in all available locales to link alternative versions of current page, you can use the following syntax:

```ruby
<% I18n.available_locales.each do |locale| %>
  <%= link_to locale, url_for(locale: locale.to_s, only_path: true) %>
<% end %>
```

Bear in mind mandatory conversion of `I18n.available_locales` symbols to string (`locale.to_s`) in the example above. Adding `only_path` will generate relative URLs instead of absolute ones.

To generate URL for a different page you can specify controller's action in the `url_for` call:

```ruby
url_for(controller: '...', action: '...', locale: '...', only_path: true)
```

## FriendlyId / Globalize
Please keep in mind that this approach will not work with localized slugs. You will need a custom implementation to deal with this case.

More info here: [`107#issuecomment-127024062`](https://github.com/enriclluelles/route_translator/pull/107#issuecomment-127024062)