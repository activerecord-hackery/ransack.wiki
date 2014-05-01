The entire premise behind Ransack is to provide access to Arel predicate methods.

What is a `ransacker` method? **A `ransacker` can return any Arel node that allows the usual predicate methods**. It's as easy as that. The difficulty some people encounter with using ransackers stems from not from Ransack, but from not understanding Arel.

Ransackers are not a cure-all. A fair number of use cases could be better solved with a standard Ransack search on a dedicated, indexed, database search field, because it is faster and scales better than live converting/ransacking of data.

## Some examples of using Ransackers follow.

### _1. Convert user query string to a date to find all records with a datetime field (`created_at` in this example) equal to that date :_

In your model:
```
  ransacker :created_at do |parent|
    Arel.sql('date(created_at)')
  end
```

In your view partial:
```
<%= f.search_field :created_at_date_equals, placeholder: t(:date_format) %>
...
<%= sort_link(@search, :created_at, default_order: :desc) %>
```

In `config/initializers/ransack.rb`:
```
Ransack.configure do |config|
  config.add_predicate 'date_equals',
    arel_predicate: 'eq',
    formatter: proc { |v| v.to_date },
    validator: proc { |v| v.present? },
    type: :string
end
```

### _2. Convert an integer field to a string, in order to be able to use a `cont` predicate (instead of the usual `eq` which works with integers) to find all records where an integer field (a PostgreSQL `id` field in this example) **contains** an input string:_

In your model:
```
  ransacker :id do
    Arel.sql(
      "regexp_replace(to_char(\"#{table_name}\".\"id\", '99999'), ' ', '', 'g')"
      )
  end
```

In your view:
```
<%= f.search_field :id_cont, placeholder: 'Id' %>
...
<%= sort_link(@search, :id) %>
```
