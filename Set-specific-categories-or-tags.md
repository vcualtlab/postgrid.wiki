## Show posts in a single category
```
[altlab-postgrid category="blog"]
```
Will display all posts in the category "blog".


## Show posts in multiple categories
```
[altlab-postgrid category="blog, news, featured"]
```
Will display all posts in the categories "blog", "news", and "featured".


## Show only posts in a single tag
```
[altlab-postgrid tag="red" category=""]
```
Will display all posts with the tag "red". Note that category has been set to an empty string. Otherwise it will default to "uncategorized" and show all posts in both the uncategorized category and those with the tag "red"


## Show posts in multiple tags
```
[altlab-postgrid tag="red, blue, yellow" category=""]
```
Will display all posts in the tags "red", "blue", and "yellow". Note that category has been set to an empty string. Otherwise it will default to "uncategorized" and show all posts in the "uncategorized" category as well as those in the specified tags.


## Show posts in multiple categories and tags
```
[altlab-postgrid tag="red, blue, yellow" category="blog, news"]
```
Will display all posts in the tags "red", "blue", and "yellow" as well as all posts in the categories "blog" and "news".


