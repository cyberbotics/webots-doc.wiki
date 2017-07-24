## Procedure for Writing a New Blog Post

1. add the file to the `blog` directory
2. add the filename as an entry in `blog/menu.md`

A blog post is written in standard Markdown with the figure extensions, like normal documentation pages.

There is one small caveat:

In order for the author to correctly display, a small amount of inline HTML needs adding under the primary title. Here is an example from the first page:

```
# Version 8.6.0 Released

<p id="publish-data">By Tom Norton - 14th July 2017</p>

---

Today we're happy to announce the release of Webots 8.6.0. This new release brings a ton of new features and improvements, coupled with the same dedicated patches addressing bugs and regressions. Listed below are some of the key features of this release (for a full list of changes please refer to the ChangeLog, found [here](https://www.cyberbotics.com/dvd/common/doc/webots/ChangeLog.html)).

```

This guarantees that the Blog CSS can position the element correctly on the blog post.

As the blog feature set is extended, this Wiki page will be updated.
