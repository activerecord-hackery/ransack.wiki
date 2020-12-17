Ransack is a rewrite of [MetaSearch](https://github.com/activerecord-hackery/meta_search). While it supports many of the same features as MetaSearch, its underlying implementation differs greatly from MetaSearch and _backwards compatibility is not a design goal._

* [[Configuration]] - How to configure ransack   
* [[Custom Predicates]]
* [[Form Customization]] - How to configure forms    
* [Saving Queries](https://techbrownbags.wordpress.com/2015/02/18/rails-save-ransack-search-queries/)

### Searching
* [[Basic Searching]] - Detailed information about Ransack's main search methods   
* [[Sorting in the Controller]] - Specify a default sort order    
* [[Using Ransackers]] - Adding custom search functionality via access to ARel predicates    
* [[Merging Searches]] - Filtering across multiple searches in a single query    
* [[Polymorphic Searches]] - Correctly specifying search keys with polymorphic searches   
* [Searching and Sorting on Rails with Ransack](https://medium.com/@jaspercurry/searching-and-sorting-on-rails-with-ransack-560e862e650a) 


## How Tos
* [[PostgreSQL Array searches]] - search within PostgreSQL arrays   
* [[PostgreSQL JSONB searches]] - search within PostgreSQL JSON/B   
* [Avoid N+1](https://dev.to/husteadrobert/avoid-ransacks-n1-pitfall-33of)   
* [Filter and paging with Kaminari](https://gist.github.com/MyklClason/e4dc96fd0e009b7b3a9c84ddbb1e11d2)   
* [Filter and paging with Will Paginate](https://nicholaide.github.io/ransack/2016/11/26/ransack-pagination.html)   [Filter and paging with Kaminari](https://techbrownbags.wordpress.com/2014/01/17/rails-ajax-search-sort-paginate-with-ransack-kaminari/)   
* [Build your own ActiveAdmin filters with Ransack](https://www.viget.com/articles/how-to-build-your-own-filters-with-ransack/)   

## Related gems
* [Ransack Memory](https://github.com/richardrails/ransack_memory) Save and autoloading search params into session
* [Mobility Ransack](https://github.com/shioyama/mobility-ransack) Search on translated attributes with [Mobility](https://github.com/shioyama/mobility)
* [Ransack UI](https://github.com/ndbroadbent/ransack_ui) Framework for building a search UI with Ransack - **Seems Abandoned**