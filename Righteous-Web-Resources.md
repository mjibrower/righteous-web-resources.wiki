This is a list of resources for my discussion of HTML and CSS for the Women Who Code Tulsa meeting on June 24th. It's intended to be a living document, with contributions from other WWC-Tulsa members.

# General

## Articles
* [You Might Not Need a CSS Framework](https://hacks.mozilla.org/2016/04/you-might-not-need-a-css-framework/)
* [The Cult of the Complex (Jeffrey Zeldman)](http://alistapart.com/article/cult-of-the-complex)
* [Tips for Debugging HTML and CSS](http://blog.teamtreehouse.com/tips-debugging-html-css) Excellent tips and tools from Treehouse.

# HTML (general)
* [HTML at MDN (Mozilla Developer Network)](https://developer.mozilla.org/en-US/docs/Web/HTML)
* [WTF, HTML and CSS?](http://wtfhtmlcss.com/) Many of the problems you commonly find when troubleshooting HTML and CSS are right here. :-) (Not necessarily up-to-date for current browsers, though)

# Semantic HTML

## What and Why
In HTML, every tag means something. `<h1>` doesn't just mean "use the largest possible text and make it bold"; it means "This is a top-level heading." We can use CSS to make any element look any way: `<h1>` can be tiny and light, if we want. But screen readers and search engines (or web crawlers) don't care if it's big and bold or nearly unreadable by humans; they look for the HTML tags they've been told to look for. A great example of this is [`display: none` vs. `visibility: hidden`](https://www.lifewire.com/display-none-vs-visibility-hidden-3466884). 
* [HTML Rocks talks about semantics](https://www.html5rocks.com/en/features/semantics) 
If you read only one of the resources I've linked to here, read this one.
* [What is Semantic HTML?](http://www.springboardseo.com/resources/what-is/semantic-html.html)...or this one.
* [Why Use Semantic HTML?](https://www.lifewire.com/why-use-semantic-html-3468271) Gives a good overview and a list of tags. 
## SEO
SEO is a moving target, but you ~~can~~ might be able to improve your SEO by optimizing your HTML. 
* [The Ultimate Semantic SEO Guide: How To Do SEO Like An Expert](https://seopressor.com/blog/semantic-seo-guide-how-to-do-seo/) Try not to read this group's name as "SE OPPRESSOR!" But otherwise, a nice overview.
* [How Important Are Tags for SEO?](https://www.searchenginejournal.com/important-tags-seo/156440/) Still pretty important... but maybe the emphasis is shifting. (See: [schema.org](www.schema.org))


# CSS
## Basic
* [CSS at MDN](https://developer.mozilla.org/en-US/docs/Web/CSS)
* [Mastering the Cascade (Amber Weinberg)](http://www.amberweinberg.com/mastering-the-cascade/)
One of my biggest frustrations when working with CSS is the Style That Will Not Change. About 95% of the time, this is caused by my overlooking something higher up in the cascade. In this blog post, Amber explains how the cascade works.
* [Getting Started with CSS Layout (Rachel Andrew)](https://www.smashingmagazine.com/2018/05/guide-css-layout/)

## CSS Preprocessors and other interesting things
* SASS, LESS, etc. 
* [CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_variables) (or... you might not need a preprocessor!)


## Grid
* [Layout Land (Jen Simmons)](https://www.youtube.com/channel/UC7TizprGknbDalbHplROtag)
A series of short tutorials for some neat effects with Grid. Very inspirational (and I love Jen's extremely chill delivery). 
* [Grid by Example (Rachel Andrew)](https://gridbyexample.com/)
A comprehensive explanation of Grid, with a HUGE collection of sample layouts to take a look at.
* [Build a Responsive Grid CSS Website Layout From Scratch (Brad Traversy)](https://www.youtube.com/watch?v=moBhzSC455o)
In less than an hour, you can build a really nice basic Grid-based site with this tutorial. 
## In a CMS
* [Why Your Custom CSS Doesn't Work in WordPress and How to Fix It](http://mediatemple.net/blog/tips/why-your-custom-css-doesnt-work-in-wordpress-and-how-to-fix-it/) Excellent overview of how the cascade can trip you up, specific to WordPress. Includes links to some debugging plugins. 

# Accessibility
* [An exhaustive list of accessibility resources from A11y](https://a11yproject.com/resources) A huge list of accessibility resources, updated frequently
* [Resources from the Paciello Group](https://developer.paciellogroup.com/resources/) Testing tools and some documents you can contribute to. 
* [Writing HTML with Accessibility in Mind](https://medium.com/alistapart/writing-html-with-accessibility-in-mind-a62026493412) 
From A List Apart.
* [Working With Frameworks (Stanford)](https://soap.stanford.edu/tips-and-tools/tips/wai-aria/working-frameworks) Links to useful information about making frameworks produce accessible code. _Note: This is a few years old, and some frameworks have improved their accessibility since it was published._
* [Accessibility and JavaScript (Yoast)](https://yoast.com/dev-blog/accessibility-javascript/) Some excellent things to consider about using HTML in JavaScript frameworks (or other frameworks, for that matter). Some quotes:
> Whether the markup gets output by JavaScript or a different technology doesn’t matter. Even when using JavaScript to produce and output HTML views, all the basic accessibility principles still apply. 

> Developers can produce poorly structured and non-semantic HTML using any language. Again, developers must structure their application’s markup using semantic elements. Also, they must avoid introducing accessibility barriers.


# Frameworks and CMSes
## WordPress
* [HTML and CSS Basics for WordPress (Chuck Grimmett)](http://www.cagrimmett.com/development/2017/04/24/tools-for-learning-css.html)
* [The WordPress template hierarchy](https://developer.wordpress.org/themes/basics/template-hierarchy/) The WordPress template hierarchy: this is where you can find out what template governs what page. VERY HELPFUL.

## Bootstrap
* [The thing that drives me up the wall about Bootstrap](https://getbootstrap.com/docs/3.3/css/#grid-example-basic)
The class names. I hate it when classes are named after their location in the design rather than their function. But maybe that's just me.
* ...but at least they tell you what you might need to change to make Bootstrap projects accessible: [Accessibility](https://getbootstrap.com/docs/4.0/getting-started/accessibility/)

## Ruby on Rails
* [Layouts and Rendering](http://guides.rubyonrails.org/v2.3/layouts_and_rendering.html) Just what it sounds like. 

## Drupal


## A few frameworks
* [Zurb Foundation](https://foundation.zurb.com) Foundation is very invested in accessibility. 
* [Skeleton](http://getskeleton.com) Skeleton is a really, really basic HTML/CSS boilerplate. No classes with names like "right-middle-col12" here. 

## Tools
* [Caniuse](https://caniuse.com/) A useful resource for finding out which browsers support specific features. 
* [Accessibility Testing Tools](https://css-tricks.com/accessibility-testing-tools/) A recent (Dec. 2017) list of accessibility testing tools from CSS Tricks.
* [Fontawesome](https://fontawesome.com/) Vector icons and neat things to use. 
* [Pexels](https://www.pexels.com/) Free stock photos for your websites.
* [Unsplash](https://unsplash.com/) Free photos from contributors.
* [Bootsnipp](https://bootsnipp.com/) Forms and other assets and snippets to use in Bootstrap.

## Twitter feeds

* [Amber Weinberg](https://twitter.com/amberweinberg) Amber is a web developer and standards advocate. She maintains an excellent blog and has no time for jerks. 
* [Jen Simmons](https://twitter.com/jensimmons) Jen is a developer advocate at Mozilla and one of the founding mothers of CSS. She is also responsible for the excellent YouTube series Layout Land.

## Blogs
