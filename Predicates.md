Predicates are used within Ransack search queries to determine what information to
match. For instance, the `cont` predicate will check to see if an attribute contains a
value using a wildcard query:

    >> User.search(:first_name_cont => "Rya").result.to_sql
    => SELECT "users".* FROM "users"  WHERE ("users"."first_name" LIKE '%Rya%')

Below is a list of the built-in predicates of Ransack. If you want to add your own, please
see the [[Custom-Predicates|Custom Predicates]] page.
