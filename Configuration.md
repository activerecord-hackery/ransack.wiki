Ransack can be easily configured. The best place to put configuration is in an initializer at `config/initializers/ransack.rb`, containing code such as:

```ruby
Ransack.configure do |config|
  config.search_key = :query                  # Changes default search parameter key name. Default is :q
  config.ignore_unknown_conditions = false    # Don't raise errors for unknown conditions. Default is true
end
```

## Custom search parameter key changing

Sometimes there are situations when the default search parameter name cannot be used, for instance
if there were two searches on one page. Another name can be set using the `search_key` option. It should
be set when creating a new search object.

```ruby
# in the controller:
@search = Log.search(params[:log_search], search_key: :log_search)
```
```erb
in the view:
<%= f.search_form_for @search, as: :log_search %>
<%= sort_link(@search) %> # this will read :search_key from @search object
```