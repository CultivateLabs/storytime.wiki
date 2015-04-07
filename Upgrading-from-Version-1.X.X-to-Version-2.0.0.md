# Upgrade process
At a high level, these are the steps to upgrade to version 2.0:

* Bump the Storytime version in your gemfile to 2.0 and run ```bundle install```
* Remove ```config.subscription_email_from``` and ```config.layout``` from your Storytime initializer (these moved to Site settings).
* If you have custom post types, make sure the superclass is either ```Storytime::BlogPost``` or ```Storytime::Page``` -- NOT ```Storytime::Post```
* Run `rake storytime:install:migrations`
* Run `rake db:migrate`
* Change any calls to ```Storytime.snippet``` to ```storytime_snippet```
* Change any usage of ```posts_path``` and ```posts_url``` to use a Storytime::Blog object (e.g. ```storytime.blog_path(Storytime::Blog.first)```). Details [here] (https://github.com/FlyoverWorks/storytime/wiki/Upgrading-from-Version-1.X.X-to-Version-2.0.0#blogs)
* Change any references to ```user.storytime_role``` to ```user.storytime_role_in_site(current_storytime_site)```
* Move custom view templates into a folder for your site. Details [here](https://github.com/FlyoverWorks/storytime/wiki/Upgrading-from-Version-1.X.X-to-Version-2.0.0#custom-view-templates).
* Go to your dashboard, click the settings gear -> Site Settings, and set:
  * The domain where your site lives (e.g. ```www.example.com```).
  * The email address to send post notifications from.
  * The layout for the site to use (likely "application").
* Go to your dashboard, click "Blog", click the settings gear in the **far right**, and click "Blog Settings". Make sure the slug is right for where you want your blog to live.
* (Optional) Include the storytime navigation partial in your app's layout. Details [here](https://github.com/FlyoverWorks/storytime/wiki/Upgrading-from-Version-1.X.X-to-Version-2.0.0#storytime-menu)


## Additional Details
The biggest change in version 2.0 (aside from the brand new interface) is that we now support multiple sites per Storytime installation. Because of this, there are a few gotchas to keep in mind when upgrading.

## Update site settings
First, if you plan to add multiple sites with different subdomains, you may want to update your session store and add `domain: :all` so that your users remain logged in across your sites.

We have also moved several settings that used to live in your config file onto the Site model. To edit/update these, go into your Storytime dashboard, click the settings icon, and select Site Settings. There you can specify:
* The domain where your site lives (e.g. ```www.example.com).
* The email address to send post notifications from.
* The layout for the site to use (likely "application").

If you have trouble accessing Storytime after upgrading, you may need to go into the console and manually add the host to your site.

## Blogs
In version 2, a site can have multiple blogs. To facilitate this, we added a ```Storytime::Blog``` model. Instead of marking post types as included in primary feed, you can now add any post type to any blog.

Due to this, there is no longer any overall ```post#index``` action and ```blog#show``` serves as the list page for any posts belonging to that blog. Therefore, ```posts_url``` will no longer work and you'll need to point links to a particular blog page (e.g. ```blog_url(Storytime::Blog.first)```).

## Custom View Templates
You can still override templates for pages and posts. However, you will need to place those templates in a folder corresponding to your site's parameterized title. For example, if your site's name is FlyoverWorks Home, you need to place views in your host app at ```app/views/storytime/flyoverworks-home/```.

If you overrode any templates in ```app/views/storytime/posts```, you will also need to update the path/names, due to the switch to allowing multiple blogs per site. If you overrode ```app/views/storytime/posts/index.html.erb```, it should now be ```app/views/storytime/blogs/blog-page-slug.html.erb```, where blog-page-slug is the slug setting for the blog you're overriding.

## Storytime Menu
Storytime now has a menu that you can add inside your host app layout to access the CMS from your site. It makes it easy to manage content in context. To add the menu, you need to include the storytime styles, javascripts, and navigation partial:

in application.css
```
@import 'storytime/application';
```

in application.js
```
//= require storytime/application
```

in your layout file
```
<%= render 'storytime/application/storytime/navigation', storytime_button_classes: "dark rounded" %>
```

You can leave out the dark and rounded classes if you want a white button or do not want rounded corners.