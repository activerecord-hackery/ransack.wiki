Ransack can be easily configured. The best place to put configuration is in an initializer at `config/initializers/ransack.rb`, containing code such as:

```ruby
  Ransack.configure do |config|
    config.search_key = :query
    # Changes default search parameter key name
    # default is :q, this can be however overridden on
    # ransack search creation.
  end
```

## Custom search parameter key changing

Sometimes there are situations when you cannot use the default search parameter name, for instance
if there are two searches on one page. You can force another name using `:search_key` options. It should
be set when creating a new search object.

```ruby
    # in the controller:
    @search = Log.search(params[:log_search], search_key: :log_search)

    # in the view:
    search_form_for @search, as: :log_search
    sort_link(@search) # this will read :search_key from @search object
```