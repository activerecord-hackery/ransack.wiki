Predicate labels in forms may be specified with I18n:

en.yml

```
ransack:
  asc: "ascending"
  desc: "descending"
  predicates:
    cont: "contains"
    not_cont: "not contains"
    start: "starts with"
    end: "ends with"
    gt: "greater than"
    lt: "less than"
    ...
```
The names of attribute fields can also be changed:

```
attributes:
  model_name:
    model_field1: "field name1"
    model_field2: "field name2"
    ...
```

To limit the predicates in the predicate_select form helper, pass an array of predicates to be used with the `only` option:

`<%= f.predicate_select only: [:cont, :not_cont, :eq, :not_eq, :blank, :null, :not_null] %>`

Compounds predicates (_any & _all) may be removed by passing the option `compounds: false`.

`<%= f.predicate_select compounds: false %>`

Searchable attributes versus non-searchable ones may be specified as follows:

```ruby
def self.ransackable_attributes(auth_object = nil)
    %w( searchable_attribute_goes_here another_one_goes_here ... ) + _ransackers.keys
end
```