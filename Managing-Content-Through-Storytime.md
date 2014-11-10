## Storytime Dashboard
[Storytime](http://www.github.com/FlyoverWorks/storytime) is a content management system (CMS) responsible for publishing, editing, and modifying content ([Blog Posts](#blog-posts), [Pages](#pages), and [Text Snippets](#text-snippets)) on the Early Project Warning site.

To access the Storytime Dashboard you must first be logged in. After logging in, the dashboard can be accessed by clicking on the **Dashboard** link in the **More** dropdown of the site's navigation.

![](https://images-earlywarningproject-com.s3.amazonaws.com/uploads/storytime/media/file/15/Dashboard_Link.png)

### Blog Posts
To create a new blog post select the `+` button and select a blog post type to create, or click the `Create One` button. 

To edit an existing blog post select a blog post from the sidebar.

To delete a blog post click the trash can image next to the blog post's title in the sidebar.

![](https://images-earlywarningproject-com.s3.amazonaws.com/uploads/storytime/media/file/14/New_Blog_Post.png)

When creating/editing a blog post the following form fields are present: [`Title`](#title), [`Excerpt`](#excerpt), [`Content`](#content), [`Tags`](#tags), [`Featured Image`](#featured-image), [`Featured media caption`](#featured-media-caption), [`Countries`](#countries), [`Slug`](#slug), and [`Published At`](#published-at).

After filling out the necessary blog post fields posts the following actions are available: `Delete` (only available if the post was previously saved), `Preview`, `Save Draft` (only available if the post has not been published), `Publish` (only available if the the post has not been published), or `Update` (only available if the already published).

Until a post is published it is considered a draft and is not visible in the list of blog post and not accessible to non-Storytime editors/admins.

Once a post is published it cannot be unpublished.

#### Title
`Required Field`. The title of the blog posts, limited to 255 characters.

The blog post title is displayed within a blog post tile and in a blog post entry.

#### Excerpt
Summary or excerpt of the blog post, limited to 255 characters.

The excerpt for a blog post is only shown in the blog post tile.

#### Content
Content of the blog post.

The content of the blog post is only shown in the blog post entry's page and not within the blog post tile.

#### Tags
One or more keywords or terms that can describe the blog post and allows for filtering on.

#### Featured Images
##### Featured Image
A featured image to display in the top right of a blog post entry.

A new featured image can be uploaded to the server or selected from an already uploaded image in the Media gallery.

##### Secondary Image
`Not in use`.


#### Additional Fields
##### Featured media caption
The caption that appears below a featured media image in the blog post.

##### Countries
One or more countries associated with the blog post.

The *Countries* field will only appear for the **Country Blog Post** type.


#### Advanced Settings
##### Slug
The slug is a user- and SEO-friendly short text used in a URL to identify and describe a blog post.

The slug will automatically be generated from the blog post title once the blog post is published, but it can also be set manually before or after publishing the blog post.

##### Published At
Day and time at which a blog post was published. The **Published At** fields are only visible after a blog post has been published.

Once a blog post has been published it's **Published At** date and time can be set to any date in the past.


### Pages
The Pages section is set up exactly like blog posts and is intended to manage static sections of the Early Warning Project site (i.e. the About page).

While the Pages interface is identical to that of the Blog Post, the following fields are not used on the resulting page: `Excerpt`, `Tags`, `Featured Image`, `Featured Media Caption`, `Countries`, or `Published At`. 


### Text Snippets
Text snippets are small chunks of user-editable content; throughout the Early Warning Project site there are blocks of text that can be edited here. Changing and updating a text snippet will result in an immediate change of that snippet on the site.

**Do not change the title of a text snippet**. *Changing the title will result in the disppearance of that snippet from the website*.


### Media
The Media gallery displays all of the images that have been uploaded to the site through Storytime.

New images can be uploaded by clicking the `Choose File` button and selecting an image file to upload.

Images can be deleted by clicking on the trash can icon under the image that you want to delete. 

**__Note:__ If a deleted image was displayed in a blog post or page and not removed it will no longer show that image in the blog post or page.**


### Users
*Settings* are only accessible to the users with the `Admin` Storytime role.

In the *Users* section you can view all users that have signed up to the site and manage each user's Storytime role. 

A user can be assigned one of the following roles, `(Blank/No role)`, `Writer`, `Editor`, `Admin`. The abilities of each of the roles are dictated by the Permissions assigned to them in the [Site Settings](#settings) section of Storytime. Users with no role will not be able to access the Storytime dashboard.


### Settings
*Settings* are only accessible to the users with the `Admin` Storytime role.


#### Basic Info
**It's best not to change any of the settings under Basic Info**.


#### Permissions
Permissions can be set on a per role basis. Below are the permissions available within the Settings along with their default setting.

##### Manage Other People's Posts/Pages
If enabled, allows users to view and edit posts created by other users.

By default, this action is enabled only on the `Editor` and `Admin` roles.

##### Publish Own Posts/Pages
If enabled, allows users to publish blog posts or pages that they created.

By default, this action is enabled on the `Writer`, `Editor`, and `Admin` roles.

##### Manage Site Settings
If enabled, allows users to view and update the Storytime [Site Settings](#settings).

By default, this action is enabled only on for the `Admin` role.

##### Manage Users
If enabled, allows users to view and update the email, username, and Storytime role of all users that are registered on the site.

By default, this action is enabled on the `Admin` role.

##### Manage Text Snippets
If enabled, allows users to update text snippets in the [Text Snippets](#text-snippets) section of Storytime.

By default, this action is enabled on the `Editor` and `Admin` roles.