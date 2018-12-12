**Is `quicklink` guaranteed to make your web pages load faster?**

`quicklink` attempts to use a heuristic (pages in the user's viewport) to decide what links to prefetch for an experience. These _may_ be pages your user is going to visit next, but there is no guarantee this is the case. With this in mind, we recommend measuring the impact `quicklink` can have on your experience. 

[WebPageTest](https://webpagetest.org) supports measuring page-load performance from one page to another (via it's support for [scripting](https://sites.google.com/a/webpagetest.org/docs/using-webpagetest/scripting) and this is the mechanism we use to determine if `quicklink` improved performance for an experience. 

**Does `quicklink` improve the first-load experience of web pages?**

`quicklink` is focused on attempting to improve the user-experience of subsequent navigations on a site. This means that it won't improve page load performance for the first page in a funnel loading it, but it should hopefully improve perceived latency of the next page (if it is a page that met the criteria for being prefetched). 