# Debugging pywb

[pywb](https://pywb.readthedocs.io/en/latest/) is a state of the art recording and replay tool for web archives that are stored as WARC data. SUL have acquired WARC data from multiple sources such as the California Digital Library and [Archive-It] and also by using "crawling" tools such as [httrack], [wget], [Heretrix], [Webrecorder] and [ArchiveWeb.page]. Given that these services and tools can perform collection in slightly different ways it is not uncommon to encounter inconsistencies in replay. The source of these problems can often be difficult to diagnose. This document provides a guide to what causes some of these errors, and also provides some tips on how to debug them.

## Types of Problems

A replay problem for a page in pywb usually stems from two possible causes:

1. Problems with the crawled data (WARC).
2. Problems in pywb's replay mechanism. 

Ordinarily the source of a replay problem is *1*. The crawling mechanism that was used to create the WARC data can sometimes fail to collect resources that are needed for rendering the page. This could be missing CSS, image or JavaScript files that were blocked by a `robots.txt` file. It's also possible that certain resources were not archived because of the scoping rules used during crawling.

In addition, some crawling tools like Archive-It's [Brozzler](https://support.archive-it.org/hc/en-us/articles/360000351986), ArchiveWeb.page or browsertrix-cloud use *browser based* archiving which executes JavaScript, which in turn can fetch additional resources. Other tools may not execute JavaScript, which can lead to partially captured pages, especially for sites that are more like *web applications*, such as social media platforms, Google Docs, etc.

Once you have determined that resources are missing from the archive you can us Archive-It to [patch](https://support.archive-it.org/hc/en-us/articles/115004144786-How-to-use-the-Wayback-QA-tool#Run) the crawl, or you can perform a new crawl using an updated crawl configuration in order to get a more complete snapshot of the resources needed to render the page. You will need to add that crawl SWAP.

While it is less common, pywb can also sometimes fail to find the correct resource when looking up a URL. This can happen for a variety of reasons, such as revisit records and redirects not working properly, or fuzzy matching rules not picking up the correct WARC records. These problems are much trickier to track down and correct, and are discussed below. 

## Archive-It QA

This guide is not meant to replace existing documentation from [Archive-It] on how to debug and patch fault crawls that are created with Archive-It. If you know which collection and crawl that the faulty page render is from, and it originated with Archive-It, it is a good idea to try to use Archive-It's [QA Tool](https://support.archive-it.org/hc/en-us/articles/115004144786-How-to-use-the-Wayback-QA-Tool) to see if the source of the problem can be identified and remediated.

## Local pywb 

While you can debug content in [swap.stanford.edu](https://swap.stanford.edu) directly, sometimes it is helpful to load the WARC data into a dev instance of pywb to see if the cause of problems can be determined in isolation. You can do this by following the instructions in the [was-pywb](https://github.com/sul-dlss/was-pywb) repository to bring up pywb in a local Docker environment.

When trying to determine a problem with playback, especially when the WARC data came from Archive-It or another source, it can be helfpul to archive the page with [express.archiveweb.page](https://express.archiveweb.page) or the [ArchiveWeb.page](https://archiveweb.page) Chrome extension. Once you have created the archive you can download the WACZ file, which is a ZIP file that you can unzip, and extract the WARC data from the `archives` subdirectory. Adding these files to your local pywb can let you see if a browser based crawl helps capture resources that are missing from the other crawl.

## DevTools

Both Chrome and Firefox have Developer Tools console, which allow you to view diagnostic information about what is happening to render the page. When viewing the faulty page in [swap.stanford.edu](https://swap.stanford.edu), you can open DeveloperTools, and look at the *Network* tab to see if there are any *404 Not Found* errors. These missing resources can provide evidence of why the page is not rendering correctly, and can provide information about how to adjust the crawl's configuration, or select a new tool.

In this example it's clear that some images were not captured as part of the crawl:

![DevTools to observe 404 errors](images/devtools-404.gif)

In this case the URL `https://swap.stanford.edu/was/20220101175858mp_/https://www-media.stanford.edu/wp-content/uploads/2017/03/02113212/campus-life-2.jpg` was not being loaded from pywb. Notice how the original URL is embedded in the pywb URL? `https://www-media.stanford.edu/wp-content/uploads/2017/03/02113212/campus-life-2.jpg`. This can provide a clue as to how the crawl could be improved to collect the missing resource, and in some cases (see the CDX section below) it can be used to look to see if the resource is available in the archive. In this case the scoping rules that were used for the crawl were not allowing resources from www-media.stanford.edu to be collected.

In addition to using the *Network* view, it can also be useful to look at the *Console* view, since it will print errors that are encountered, especially ones related to JavaScript execution. If JavaScript execution results in failures to load resources, the program can terminate with an error, which can prevent other parts of the page from loading.

In this example the page menus were not working properly (they couldn't be selected) because the JavaScript was attempting to use resources that were not available in the web archive.

![JavaScript errors](images/devtools-console.gif)

## HAR

If there are many resources on a given page, and it is proving difficult to analyze them visually in DevTools it may be helpful to download the activity as a [HAR](https://en.wikipedia.org/wiki/HAR_(file_format))
file, and programatically inspect the activity. This can be especially useful in situations where you would like to compare the success and failure of resources fetched in pywb with the live site, or in another replay tool like [ReplayWeb.page](https://ReplayWeb.page).

A HAR file, or *HTTP Archive* can be created [in Chrome](https://developer.chrome.com/docs/devtools/network/reference/#export) for a given page by right clicking on the table of network traffic and selecting *Save as HAR with Content*. The HAR file is a JSON object that contains a list of *entries* each of which includes the HTTP request and response information. For example here is the entry for fetching a page from Instagram:

```json
{
  "_initiator": {
    "type": "other"
  },
  "_priority": "VeryHigh",
  "_resourceType": "document",
  "cache": {},
  "connection": "370",
  "pageref": "page_1",
  "request": {
    "method": "GET",
    "url": "http://localhost:8080/test/20210909173940626/https://www.instagram.com/clubcardinal/",
    "httpVersion": "HTTP/1.1",
    "headers": [
      {
        "name": "Accept",
        "value": "text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.9"
      },
      {
        "name": "Accept-Encoding",
        "value": "gzip, deflate, br"
      },
      {
        "name": "Accept-Language",
        "value": "en-US,en;q=0.9"
      },
      {
        "name": "Cache-Control",
        "value": "max-age=0"
      },
      {
        "name": "Connection",
        "value": "keep-alive"
      },
      {
        "name": "Host",
        "value": "localhost:8080"
      },
      {
        "name": "Sec-Fetch-Dest",
        "value": "document"
      },
      {
        "name": "Sec-Fetch-Mode",
        "value": "navigate"
      },
      {
        "name": "Sec-Fetch-Site",
        "value": "none"
      },
      {
        "name": "Sec-Fetch-User",
        "value": "?1"
      },
      {
        "name": "Upgrade-Insecure-Requests",
        "value": "1"
      },
      {
        "name": "User-Agent",
        "value": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/103.0.0.0 Safari/537.36"
      },
      {
        "name": "sec-ch-ua",
        "value": "\".Not/A)Brand\";v=\"99\", \"Google Chrome\";v=\"103\", \"Chromium\";v=\"103\""
      },
      {
        "name": "sec-ch-ua-mobile",
        "value": "?0"
      },
      {
        "name": "sec-ch-ua-platform",
        "value": "\"macOS\""
      }
    ],
    "queryString": [],
    "cookies": [],
    "headersSize": 749,
    "bodySize": 0
  },
  "response": {
    "status": 200,
    "statusText": "OK",
    "httpVersion": "HTTP/1.1",
    "headers": [
      {
        "name": "Content-Length",
        "value": "1518"
      },
      {
        "name": "Content-Type",
        "value": "text/html"
      },
      {
        "name": "Date",
        "value": "Fri, 15 Jul 2022 01:06:40 GMT"
      },
      {
        "name": "Link",
        "value": "<https://www.instagram.com/clubcardinal/>; rel=\"original\", <http://localhost:8080/test/https://www.instagram.com/clubcardinal/>; rel=\"timegate\", <http://localhost:8080/test/timemap/link/https://www.instagram.com/clubcardinal/>; rel=\"timemap\"; type=\"application/link-format\", <http://localhost:8080/test/20210909173940626mp_/https://www.instagram.com/clubcardinal/>; rel=\"memento\"; datetime=\"Thu, 09 Sep 2021 17:39:40 GMT\""
      },
      {
        "name": "Memento-Datetime",
        "value": "Thu, 09 Sep 2021 17:39:40 GMT"
      }
    ],
    "cookies": [],
    "content": {
      "size": 1518,
      "mimeType": "text/html",
      "compression": 0,
      "text": "<!DOCTYPE html>\n<html>\n<head>\n<style>\nhtml, body\n{\n  height: 100%;\n  margin: 0px;\n  padding: 0px;\n  border: 0px;\n  overflow: hidden;\n}\n\n</style>\n<script src='http://localhost:8080/static/wb_frame.js'> </script>\n\n\n<script>\nwindow.banner_info = {\n    is_gmt: true,\n\n    liveMsg: decodeURIComponent(\"Live on\"),\n\n    calendarAlt: decodeURIComponent(\"Calendar icon\"),\n    calendarLabel: decodeURIComponent(\"View All Captures\"),\n    choiceLabel: decodeURIComponent(\"Language:\"),\n    loadingLabel: decodeURIComponent(\"Loading...\"),\n    logoAlt: decodeURIComponent(\"Logo\"),\n\n    locale: \"en\",\n    curr_locale: \"\",\n    locales: [],\n    locale_prefixes: {},\n    prefix: \"http://localhost:8080/test/\",\n    staticPrefix: \"http://localhost:8080/static\"\n};\n</script>\n\n<!-- default banner, create through js -->\n<script src='http://localhost:8080/static/default_banner.js'> </script>\n<link rel='stylesheet' href='http://localhost:8080/static/default_banner.css'/>\n\n\n\n</head>\n<body style=\"margin: 0px; padding: 0px;\">\n\n<div id=\"wb_iframe_div\">\n<iframe id=\"replay_iframe\" frameborder=\"0\" seamless=\"seamless\" scrolling=\"yes\" class=\"wb_iframe\" allow=\"autoplay; fullscreen\"></iframe>\n</div>\n<script>\n  var cframe = new ContentFrame({\"url\": \"https://www.instagram.com/clubcardinal/\" + window.location.hash,\n                                 \"prefix\": \"http://localhost:8080/test/\",\n                                 \"request_ts\": \"20210909173940626\",\n                                 \"iframe\": \"#replay_iframe\"});\n\n</script>\n</body>\n</html>\n"
    },
    "redirectURL": "",
    "headersSize": 581,
    "bodySize": 1518,
    "_transferSize": 2099,
    "_error": null
  },
}
```

Being able to look through the entries for HTTP errors, and also compare the requested URLs and their responses to a HAR file created from the live site can help in noticing potential problems during replay.

## CDX API

Sometimes its necessary to 

## warcio

## --debug

## CDX tracing

## Fuzzy Matching
