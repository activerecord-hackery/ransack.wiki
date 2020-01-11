see https://github.com/activerecord-hackery/ransack/issues/1014

## Searching within a specific JSONB key

If your table has a JSONB column (`json_data`), and we want to search for values within key `key`

```json
{"key": "my value", "another_key": "my other value"}
```

```ruby
# Table name: contacts
#
# id                      :integer          not null, primary key
# json_data               :jsonb
#
class Contact < ApplicationRecord
   ransacker :json_key do |parent|
    Arel::Nodes::InfixOperation.new('->>', parent.table[:json_data], Arel::Nodes.build_quoted("key"))
  end
end

Contact.all.ransack("json_key_cont" => "my")
```

Will generate

`SELECT "contacts".* FROM "contacts" WHERE ("contacts"."json_data"->>'json_key' ILIKE '%my%')`

## Searching anywhere inside the JSONB

If you want to search for anywhere within your JSONB, not within a specific key

```ruby
# Table name: contacts
#
# id                      :integer          not null, primary key
# json_data               :jsonb
#
class Contact < ApplicationRecord
  ransacker :within_json do |parent|
    Arel.sql("table.jsonb_data::text")
  end
end

Contact.all.ransack("within_json_cont" => "my")
```

Will generate

`SELECT "contacts".* FROM "contacts" WHERE contacts.json_data ILIKE '%my%'`

Note that this search treats the entire JSON as string, including parens, etc. i.e. you can search for e.g.: `Contact.all.ransack("within_json_cont" => '{"key": "value"}')`