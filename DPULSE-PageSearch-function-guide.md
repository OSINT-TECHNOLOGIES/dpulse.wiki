# What is PageSearch?

_**PageSearch**_ is a feature that allows you to inspect subdomains (which DPULSE found during a basic scan) more deeply. Basically this function gets a list of subdomains and deep dives into it, crawling into every subdomain and gathering fixed set of data. Unlike DPULSE basic scan, PageSearch will help to get more detailed understanding of the target through its subdomains

# What you can gather using PageSearch

Using both PageSearch and PageSearch Sitemap Inspection you can find much more data than with basic scan. In general, PageSearch inspect all found subdomains to find following info:
 - more e-mail addresses
 - API keys
 - exposed passwords
 - cookies
 - hidden forms of data and other web page elements
 - documents, config files, databases files (PageSearch downloads all found files)
 - specified words by user in PDF files

PageSearch Sitemap inspection scan is not so complex and deep as general PageSearch: it is sitemap links crawler which starts in addition to basic scan and which can find even more e-mails that PageSearch + Basic scan

# Examples

This part will be posted when DPULSE PageSearch full release will be published