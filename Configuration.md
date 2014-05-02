You can configure ransack. The best place to put configuration is in an initializer, called `config/initializers/ransack.rb`, containing code such as this:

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
    # in controller:
    @search = Log.search(params[:log_search], search_key: :log_search)

    # in view:
    search_form_for @search, as: :log_search
    sort_link(@search) # this will read :search_key from @search object
```