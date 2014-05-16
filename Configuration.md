Ransack can be easily configured. The best place to put configuration is in an initializer at `config/initializers/ransack.rb`, containing code such as:

```ruby
Ransack.configure do |config|

  # Change default search parameter key name.
  # Default key name is :q
  config.search_key = :query

  # Raise errors if a query contains an unknown predicate or attribute.
  # Default is true (do not raise error on unknown conditions).
  config.ignore_unknown_conditions = false

end
```

## Custom search parameter key name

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