# SEO : 404 Analysis scripts!
Here is a documentation for how to use the following tools to help you analyzing some of 404 links
## Components
* **ELB Crawler** : It's a nodeJS script which extracts 404 links from Amazon Elastic Load Balancer.
* **404.sh** : It's a BASH script which extracts actual 404 links from a bunch of links like GWT sample.
* **Shortcode (encoder/decoder)** : nodeJS scripts to convert restaurant shortcode to ID and vice versa.
* **Published in legacy DB and return 404** : nodeJS script to get restaurants that returns 404 from ELB or GWT sample and were published in `elmenus` DB.
* **Published in elmenus and unpublished in elmenus_ordering** : nodeJS script to get restaurants that were closed and published in `elmenus` DB and unpublished in `elmenus_ordering`.
* **Published In v4 but unpublished in v5** : nodeJS script to get restaurants that were published in `elmenus` DB and unpublished in `elmenus_ordering`.
* **Published in elmenus and unpublished in elmenus_ordering** : nodeJS script to get restaurants that were closed and published in `elmenus` DB and unpublished in `elmenus_ordering`.
* **Duplicated Restaurants** : nodeJS script to duplicated restaurants in `elmenus_ordering`.
* **Duplicated Branches** : nodeJS script to get duplicated branches in `elmenus_ordering`.
* **Arabic URLs without search results** : nodeJS script to get Arabic URL that might have encoding issues excluding Arabic search results from a group of URLs.
* **Single (Photo/Review)** : nodeJS script to get single photo/review URLs from a group of results.