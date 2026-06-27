## Comments

The Los Techies site is designed to work with Disqus.  To enable disqus for a given author, modify the ```_config.yml``` file in the root of the site to include a disqus section with variables for `active` and `short_name`.

The following example shows a disqus entry for the author "John Doe" where the [Disqus shortname](https://help.disqus.com/customer/portal/articles/466208-what-s-a-shortname-)  is "johndoe-lostechies" :

```yaml
  johndoe:
    active: true
    author: "John Doe"
    output: true
    permalink: /:collection/:year/:month/:day/:title/
    disqus:
      short_name: "johndoe-lostechies"
      active: true
```

The `active` variable is used to enable or disable the inclusion of Disqus comments for all posts for a specific author.

## Migration to Disqus
To facilitate inclusion of Disqus comments for posts migrated from Wordpress, the Disqus javascript looks for the following variables within the post front matter:
* wordpress_id
* wordpress_guid

These variables should already exist for migrated posts and are not required for new posts.

## Migrate off of Disqus
Follow these steps if you already have Disqus enabled for your Los Techies site and want to remove it.

1) Edit `_config.yml` - find your blog name in the collections section and set `active: false` under `disqus`. Example:
```
  joshuaflanagan:
    active: true
    author: "Joshua Flanagan"
    output: true
    permalink: /:collection/:year/:month/:day/:title/
    disqus:
      active: false
      short_name: "joshuaflanaganlt"
```
2) Log into disqus.com, go to Comments section in top nav for your site, and click Export on the side nav. They will email you a .gz XML file with all comments for your site. Uncompress the file (gunzip) to the root of your copy of the lostechies repo.
3) Run:

```
scripts/import_disqus_comments.rb yourblogname comments.xml
```

It will create a .yml file in `_data/comments` for your blog.

4) You can delete the xml export from Disqus - it does not need to be committed. Commit your changes to `_config.yml` and `_data/comments`.