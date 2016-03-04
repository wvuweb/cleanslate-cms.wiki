# What are XSL and XSLT?
XSL stands for EXtensible Stylesheet Language, and is a style sheet language for XML documents.

XSLT stands for XSL Transformations. In this tutorial you will learn how to use XSLT to transform XML documents into other formats, like XHTML.

[Source](http://www.w3schools.com/xsl/)

# Intro

By default, CleanSlate does not natively allow for cross platform blogging. Fortunately, we do have a base RSS template, and by using XSLT, we can create an output that will integrate with the themes SCSS and allow for a fluid cross-site blog experience as needed. This technique is advance, and it may cause some confusion at first, but you can always hit me up at [jason.markle@mail.wvu.edu](mailto:jason.markle@mail.wvu.edu) if you have specific questions.

This process will require your primary blog theme repository, and the second theme repository that you plan to be pulling the information to.

All of the files here can be found in the [Engineering Repo](https://stash.development.wvu.edu/projects/CST/repos/engineering/browse) or the [Engineering Departments Repo](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse)

# Files
## Primary Blog
+ `blog_article.html` (or whatever you call your article template) [Example](https://stash.development.wvu.edu/projects/CST/repos/engineering/browse/views/news-article.html)
+ `blog_index.rss` (or whatever you call your blog index rss feed) [Example](https://stash.development.wvu.edu/projects/CST/repos/engineering/browse/views/blog_index.rss)
+ A good system of labels to help categorize posts

## Second Theme Repository
1. Create a folder at the root called 'util'
2. Create a file in the newly created 'util' folder and name it `rss_1.xslt` [Examples](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util)
3. Repeat 2 if you have more than one area to pull information to, and that (or those) areas are visually different
4. Create your variables for URLs in the theme's `config.yml` file
5. A template to pull it all in to and output the content.

# Getting Started
## The Primary Blog Theme
_If you have a blog, this entry assumes you already have blog articles as well._

On most modern websites, you will see a few common elements that almost always get pulled to a blog roll or news feed.
* The thumbnail to entice your readers,
* The Article's title,
* Maybe a small lede or blurb about the article's content,
* An additional button with some call-to-action text since buttons typically will get more click throughs than title text.

In addition to that, we also need a good system of labels to help distinguish the articles. For Engineering, each Department has a primary news feed relating to them and things happening within their department. For this, we add a label with the acronym to the new article, such as CHE for Chemical Engineering, or PNGE for Petroleum and Natural Gas Engineering.

## Determining what to pull
For simplicity, I'll assume you are using the code in the engineering repo. If not, then make sure to double check nomenclature so you don't run into naming errors with whatever areas you are pulling.

For this example, and due to the extra complexity of pulling images, we'll focus on just the core information of the article first.

This is what are main area for the article template looks like in our file called 'news_article.html' which is what get's pulled to our 'blog_index.html' and 'blog_index.rss' files
```
  <main class="main-back" role="main">
    <a name="maincontent" tabindex="-1"></a>

  <h1><r:article:name /></h1>
      <div class="statler-article__featured-media">

        <r:editable_region name="article-media__first" >
          <img src="http://statler.sandbox.wvu.edu/files/2ce04ceb-78eb-469e-9b3c-2874a24b63a6/876x493?cb=1449698045" alt="This is an image of the flying WV logo used when a media article has no media accompanying it.">
        </r:editable_region>

<r:page:if_has_content_for region="article-media__caption" always_show_in_edit_mode="true">
        <p class="statler-article__featured-media-caption">
          <r:edit_mode_only>Enter the featured image caption</r:edit_mode_only>
          <r:editable_region name="article-media__caption" />
        </p>
</r:page:if_has_content_for>
        </div>
        
<r:page:if_has_content_for region="article-media__location" always_show_in_edit_mode="true">
        <div class="statler-article__location">
          <r:edit_mode_only>Enter the location of your article, use the character modal in the menu to add an em dash<br></r:edit_mode_only>
          <r:editable_region name="article-media__location" />
        </div>
</r:page:if_has_content_for>

        <p class="statler-article__lede">
          <r:edit_mode_only><br>Enter the story lede</r:edit_mode_only>
          <r:editable_region name="article-lede" />
        </p>

        <div class="statler-article__copy">
          <p>
            <r:edit_mode_only>Enter the rest of the story copy</r:edit_mode_only>
            <r:editable_region name="article-copy" />
          </p>
        </div>

  <r:partial name="custom-patterns/share-tool" />

  <div class="article-credits">
    <p><strong>-WVU-</strong></p>

    <p>
    <r:edit_mode_only>Enter the Author's initials below in the format of initials/mm/dd/yy (ex. mcd/01/01/16)</r:edit_mode_only>
      <r:editable_region name="author-initials" class="statler-author-initials"/>  
    </p>
    
    <p>For more information on news and events in the West&nbsp;Virginia&nbsp;University Benjamin&nbsp;M.&nbsp;Statler&nbsp;College of Engineering&nbsp;and&nbsp;Mineral&nbsp;Resources:</p>

    <p><strong>Email</strong>: <a href="mailto:engineeringwv@mail.wvu.edu">EngineeringWV@mail.wvu.edu</a></p>

    <p><strong>Phone contacts</strong>:<br> 
    College Relations office: 304-293-4086<br>
    Office of the Dean: 304-293-4157<br>
    Other College administrative and department offices: <a href="http://www.statler.wvu.edu/about/administration">Administration</a></p>
     
    <p><a href="http://www.statler.wvu.edu">HOME</a></p> 

  </div>

  </main>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering/browse/views/news-article.html#18,21-23,42)

Out of ALL of that, only some of this information is relevant for pulling to another site, in order to get the read to this more specific content. As mentioned above, we have:

* The Title `<r:article:name />`
* The Lede text `<r:editable_region name="article-lede" />`

[View lines in Stash](https://stash.development.wvu.edu/projects/CST/repos/engineering/browse/views/news-article.html#18,41)

We'll create the button to link the article separately in the XSLT file.

## Creating the RSS Feed

CleanSlate has an out of the box RSS Feed that you should get familiar with as well, and the Engineering theme's RSS it modified from that out-of-the-box file, with only some slight modifications.

Our RSS feed looks a little something like this:

```
<?xml version="1.0" encoding="UTF-8"?>
<rss version="2.0" xmlns:atom="http://www.w3.org/2005/Atom">
  <channel>
    <title><r:page:name /> | <r:site:name /> | West Virginia University</title>
    <atom:link href="<r:page:url format="rss" />" rel="self" type="application/rss+xml" />
    <link><r:page:url/></link>
    <description>RSS feed for the <r:site:name /> blog.</description>
    <language>en-us</language>
    <pubDate><r:date_format format="httpdate" value="now" /></pubDate>
    <lastBuildDate><r:date_format format="httpdate" value="now" /></lastBuildDate>

    <r:blog:articles:each limit="50" tags="{$tags}" year="{$year}" month="{$month}" day="{$day}">

      <item>
        <link><r:article:path /></link>
        <title><![CDATA[<r:page:name />]]></title>
        <description><![CDATA[<r:article:content name="article-lede" />]]></description>
        <pubDate><r:date_format format="httpdate" value="{article:published_at}" /></pubDate>
        <guid><r:article:path /></guid>
      </item>

    </r:blog:articles:each>
  </channel>
</rss>
```


Note the difference in the XML. However, also note that we're still able to use Radius tags and the only thing you'll really need to play with, is the `<item>` and what content is in it.

Once this is on your site, it will grab the `<r:article:path />` and link it with the `<r:page:name />` in this case. The `<description>` is actually grabbing the first paragraph of the article and any html in that editable region, which is why we need the `<![CDATA[]]>` tag, otherwise our links to other content will break. If you don't use hyperlinks to other references in your article, you may be able to skip the `<![CDATA[]]>` tag. Keeping it wouldn't hurt though, as it does make the pull more versatile to expanded functionality later.

This item gets looped however many times you tell it to in `<r:blog:articles:each limit="50" tags="{$tags}" year="{$year}" month="{$month}" day="{$day}">`

# Setting up XLST

XSLT is a pretty simple process. Especially in comparison to adding images to RSS.

```
<?xml version="1.0" encoding="UTF-8"?>
<xsl:stylesheet version="1.0" xmlns:xsl="http://www.w3.org/1999/XSL/Transform">
<xsl:output method="html"/>
  <xsl:template match="/">
    <ul class="statler-dept-article">
      <xsl:apply-templates select="//item[position() &lt; 5]"/>
    </ul>
  </xsl:template>

  <xsl:template match="item">
    <li>
      <h2>
      <a class="item-title">
        <xsl:attribute name="href">
          <xsl:value-of select="link"/>
        </xsl:attribute>
        <xsl:value-of select="title"/>
      </a>
      </h2>
      <div class="item-description">
        <xsl:value-of disable-output-escaping="yes" select="description"/>
      </div>
      <a class="button button--blue">
        <xsl:attribute name="href">
          <xsl:value-of select="link"/>
        </xsl:attribute>
          Read Full Article
      </a>
    </li>
  </xsl:template>
</xsl:stylesheet>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util/rss_1.xslt)  
  
  
  

The first important chunk of this will be
```
  <xsl:template match="/">
    <ul class="statler-dept-article">
      <xsl:apply-templates select="//item[position() &lt; 5]"/>
    </ul>
  </xsl:template>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util/rss_1.xslt#6)
The middle line tells the template to be applied, and outputs the number of articles specified **-1** because it accounts for 0. It then is wrapped in a `<ul>` with `class="statler-dept-articles"`. This class will get pulled from the **second** theme's CSS file.
  
  
  
  

Next, we start to actually write out the content for the template itself
```
  <xsl:template match="item">
    <li>
      <h2>
      <a class="item-title">
        <xsl:attribute name="href">
          <xsl:value-of select="link"/>
        </xsl:attribute>
        <xsl:value-of select="title"/>
      </a>
      </h2>
      <div class="item-description">
        <xsl:value-of disable-output-escaping="yes" select="description"/>
      </div>
      <a class="button button--blue">
        <xsl:attribute name="href">
          <xsl:value-of select="link"/>
        </xsl:attribute>
          Read Full Article
      </a>
    </li>
  </xsl:template>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util/rss_1.xslt#10-30)
We're selecting the `<item>` from the designated RSS theme, and then, placing it's content in an `<li>`, which makes sense since it's all going to be placed in to that `<ul>` we defined above.
  
  
  
  
```
    <h2>
      <a class="item-title">
        <xsl:attribute name="href">
          <xsl:value-of select="link"/>
        </xsl:attribute>
        <xsl:value-of select="title"/>
      </a>
     </h2>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util/rss_1.xslt#12-19)
We then define to the template that the value of `<link>` and `<title>` are sort of one in the same, and wrap them together in a link class so that the title will read out the article's name, but also link it directly back to the article on the site we're pulling the information from.





```
      <div class="item-description">
        <xsl:value-of disable-output-escaping="yes" select="description"/>
      </div>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util/rss_1.xslt#20-22)
These lines will pull the `<description>` tag, and style it with the appropriate class. This way we also keep consistent across the department sites, as well as the main site. It's essentially a way of enforcing the UX for people who like to jump right to a department, rather than navigating to them from the primary college site, which is pretty typical.





```
      <a class="button button--blue">
        <xsl:attribute name="href">
          <xsl:value-of select="link"/>
        </xsl:attribute>
          Read Full Article
      </a>
    </li>
  </xsl:template>
</xsl:stylesheet>
```
[Source](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/util/rss_1.xslt#23-31)
Finally, we insert that button, which is really a modification of the same code we used for inserting the title, except instead of pulling the `<xsl:value-of select="title"/>` we hard type the text we want. Then we just close the template, and the stylesheet.

# Wrapping it up and bringing it together

## Creating Global Variables
In your second theme that we're pulling the blog articles to, open the `config.yml` file and create some global custom data fields. If you're not sure how to do that, check out [this article in the CleanSlate CMS site](http://cleanslatecms.wvu.edu/how-to/theme-development/custom-data). [Example](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/config.yml)

They can be anything you want, but should still be fairly simple to remember. We'll call it `department_news_rss_url`

## Calling the variable

Now, in whatever file you're pulling the content to, you can use the `<r:xslt_transform>` tag to combine the url (which will be your variable) and the XSLT template in the util folder.

`<r:xslt_transform url="{$department_news_rss_url}" xslt_file="/util/rss_1.xslt" />`
[Example](https://stash.development.wvu.edu/projects/CST/repos/engineering-departments/browse/views/frontpage.html#29)

This will then give you the output for the news articles, which can be divided up by adding url query strings to the end the URL you placed in the variable.

For Engineering, an example of this would be `http://statler.wvu.edu/news.rss?tags=che` which you can enter into the custom data block in the settings of your site. Since its global, but site specific, the tag can vary between sites to pull different articles based on the needs of said site.

# Conclusion
If you followed this guide to the end, congratulations! You should have a working cross site blog. Once I've integrated the images stuff which is pretty much ready to go an just needs a test/push, I'll be updating this to include how to integrate them.

This is a fairly long and tedious process the first time through, but like with all code it usually get's simpler with repetition.