To specify a default sort order in a controller do something like this:

    @search = Post.search(params[:q])
    @search.sorts = 'name asc' if @search.sorts.empty?
    @posts = @search.result.paginate(:page => params[:page], :per_page => 20)
