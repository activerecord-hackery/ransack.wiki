To specify a default sort order in a controller do something like this:

    @search = Post.search(params[:q])
    @search.sorts = 'name asc' if @search.sorts.empty?
    @posts = @search.result.paginate(:page => params[:page], :per_page => 20)

Multiple sort can be done by:

    @search.sorts = ['name asc', 'created_at desc'] if @search.sorts.empty?

NOTE: The `asc` or `desc` must be in lower case `DESC` will NOT work! 