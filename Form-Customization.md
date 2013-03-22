To change predicate labels I used i18n.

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
There is also a possibility to change the names of attribute fields

```
attributes:
  model_name:
    model_field1: "field name1"
    model_field2: "field name2"
    ...
```

To limit the predicates in the predicate_select form helper you can pass an array as :only-option:

`<%= f.predicate_select only: [:cont, :not_cont, :eq, :not_eq, :blank, :null, :not_null] %>`

If you don't like the compounds (_any & _all) or don't even know what they are good for (as I) you can also pass the :compounds-option:

`<%= f.predicate_select compounds: false %>`

You can also define the searchable attributes versus specifying the non-searchable ones like so:

```ruby
def self.ransackable_attributes(auth_object = nil)
    %w( searchable_attribute_goes_here another_one_goes_here ... ) + _ransackers.keys
end
```