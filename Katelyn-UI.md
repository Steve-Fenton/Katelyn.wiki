# Katelyn UI

![Katelyn UI](https://www.stevefenton.co.uk/wp-content/uploads/2017/10/katelyn-crawler.png)

The Katelyn UI gives you a simple way to run a crawl but entering a web address. The crawl results and timings are displayed in a sortable grid, and errors are collected for review in a separate tab.

## Settings

### Address

Either the root URI that you want to crawl, or the path to a text file with a list of domains.

Examples:

    https://www.example.com

    c:\path\domains.txt

The format of the domain file is one domain per line:

    https://www.example.com
    http://www.example-two.co.uk
    http://wiki.example.com/

### Depth

How far to crawl within the site. A depth of 1 will crawl the first page only. A depth of 2 will also crawl all internal links found on the first page. A depth of 3 will crawl the next set of links and so on... Katelyn is intelligent enough not to crawl the same page multiple times.

### Store

If you tick this box, the crawled pages will be stored on disk in a timestamped folder. You can then repeat the crawl at a later date, then drag the two folders into your favourite diff tool (i.e. WinMerge) to see changes between the two crawls.

### *New Feature* Search Exp

A regular expression to use when crawling to find instances of some text on the HTML pages. Matches are reported as errors with the location of the found text.

For example, to find all instances in attributes (links, images, scripts, etc) of ```www.example.com/any/path/here```:

    ```(www\.example\.com\/.*?)"```

This example matches up to a trailing quote, so a match in plain text wouldn't be found - but you could find those if you wanted to by adjusting the expression. The only limit is your ability to find or write a regular expression.

### Start

Starts the crawl process.

### Clear

Removes all information in the output and error tabs.

### Output

Shows success messages.

### Error

Shows any crawl errors.