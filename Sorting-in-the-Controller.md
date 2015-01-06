To specify a default sort field and order for searches in the controller,
you can do something like this:

```ruby
  @search = Post.ransack(params[:q])
  @search.sorts = 'name asc' if @search.sorts.empty?
  @posts = @search.result.paginate(page: params[:page], per_page: 20)
```

Multiple sorts can be set by:

```ruby
  @search = Post.ransack(params[:q])
  if @search.sorts.empty?
    @search.sorts = ['name asc', 'created_at desc']
  end
  @posts = @search.result.paginate(page: params[:page], per_page: 20)
```