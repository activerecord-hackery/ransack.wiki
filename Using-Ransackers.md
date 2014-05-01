The entire premise behind Ransack is to provide access to Arel predicate methods.

**A ransacker can return any Arel node that allows the usual predicate methods**.

It's as easy as that. The difficulty some folks encounter is not from Ransack so much as not understanding Arel.

Ransackers are not a cure-all. A fair number of use cases could be better solved with dedicated, indexed, database search fields (searched on with standard Ransack predicates), because they are faster and scale better than live converting/ransacking of data. ;)

Some examples of using Ransackers follow.

Convert user query string to a date to find all records with a datetime field (here `created_at`) equal to that date :

model.rb
```
  ransacker :created_at do |parent|
    Arel.sql('date(created_at)')
  end
```

_view_partial.erb
```
<%= f.search_field :created_at_date_equals, placeholder: t(:date_format) %>
```

config/initializers/ransack.rb
```
Ransack.configure do |config|
  config.add_predicate 'date_equals',
    arel_predicate: 'eq',
    formatter: proc { |v| v.to_date },
    validator: proc { |v| v.present? },
    type: :string
end
```