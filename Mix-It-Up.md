## Basic Usage with Mix It Up
```
[altlab-postgrid category="blog, news, featured" mix_it_up="true", paging="false" posts_per_page="-1"]
```

Will show all posts in the categories "blog", "news", and "featured". With filters on top. 

Note: Paging has been set to false and posts_per_page has been set to -1(unlimited). While not required default paging will present undesired behavior in that Mix It Up will only filter posts on each individual page. Not the entire query results. 

## Mix It Up with Categories and Tags
```
[altlab-postgrid category="blog, news, featured" tag="red, blue, yellow" mix_it_up="true", paging="false" posts_per_page="-1"]
```

Will show all posts in the categories "blog", "news", and "featured" as well as all posts tagged with "red", "blue", and "yellow". With filters on top. 
