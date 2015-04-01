Since Disqus comments are not saved in your site's database it's hard to get an accurate count of the number of comments associated with a post. Thankfully Disqus created a [little script](https://help.disqus.com/customer/portal/articles/565624-adding-comment-count-links-to-your-home-page), which we added to Storytime, to help with that.

Include the following partial on wherever page you'd like to show a one or more post's comment count (i.e. the blogs/posts page):

```erb
<%= render "storytime/application/storytime/disqus_comment_counts" %>
```

For each post, be sure to include either a `data-disqus-identifier` or `data-disqus-url` on the `<span>` or `<div>` element that you'd like to add comment counts to.

```erb
<span class="disqus-comment-count" data-disqus-identifier="<%= blog_post.id %>"></span>
```