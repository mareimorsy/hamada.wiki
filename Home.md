# SEO : 404 Analysis scripts!
Here is a documentation for how to use the following tools to help you analyzing some of 404 links
## Components
* **[ELB Crawler](#elb-crawler)** : It's a nodeJS script which extracts 404 links from Amazon Elastic Load Balancer.
* **[404.sh](#404sh)** : It's a BASH script which extracts actual 404 links from a bunch of links like GWT sample.
* **[Shortcode (encoder/decoder)](#shortcode-encoderdecoder)** : nodeJS scripts to convert restaurant shortcode to ID and vice versa.
* **[Published in legacy DB and return 404](#published-in-legacy-db-and-return-404)** : nodeJS script to get restaurants that returns 404 from ELB or GWT sample and were published in `elmenus` DB.
* **[Published in elmenus and unpublished in elmenus_ordering](#published-in-elmenus-and-unpublished-in-elmenus_ordering)** : nodeJS script to get restaurants that were closed and published in `elmenus` DB and unpublished in `elmenus_ordering`.
* **[Published In v4 but unpublished in v5](#published-in-v4-but-unpublished-in-v5)** : nodeJS script to get restaurants that were published in `elmenus` DB and unpublished in `elmenus_ordering`.
* **[Published in elmenus and unpublished in elmenus_ordering](#published-in-elmenus-and-unpublished-in-elmenus_ordering-1)** : nodeJS script to get restaurants that were closed and published in `elmenus` DB and unpublished in `elmenus_ordering`.
* **[Duplicated Restaurants](#duplicated-restaurants)** : nodeJS script to duplicated restaurants in `elmenus_ordering`.
* **[Duplicated Branches](#duplicated-branches)** : nodeJS script to get duplicated branches in `elmenus_ordering`.
* **[Arabic URLs without search results](#arabic-urls-without-search-results)** : nodeJS script to get Arabic URLs that might have encoding issues excluding Arabic search results from a group of URLs.
* **[Single (Photo/Review)](#single-photoreview)** : nodeJS script to get single photo/review URLs from a group of results.
# Ground Rules (بديهيات)
Here's some basic intuitive rules I'd like to indicate before we start
* BASH scripts has to be executable first before you run it `chmod +x <script_name>.sh`.
* for NodeJS scripts, you have to run `npm install` or `npm i` before you run it.
* for NodeJS scripts that connects to DB you have to modify mysql configurantions in `config.js` file with the current config before you run it.`
* There's only 3 ways AFAIK to connect to DB :
  * Download the whole DB and work offline! - not recommended for someone who is not intended to work at elmenus for over 6 months! (Just kidding) ... PS : Rawash might block your IP address during downloading process (I'm not kidding BTW) - 
  * Run the script inside a docker container which has nodejs and mysql-client installed, well good luck with that!
  * Port forwarding MySQL DB `kubectl port-forward mysql-slave-0 3306`
* AGAIN PLEASE DON'T FORGET to modify mysql configurantions in `config.js` file with the current config before you run it. Depending on which way you've chosen ... configuration will be different
## ELB Crawler
It's a nodeJS script which extracts 404 links from Amazon Elastic Load Balancer, excluding POST requests and API calls
### Usage
```
$ node elb_crawler.js [[year] [<month>] [<day>]]
```
### Examples
```
$ node elb_crawler.js 2018 12 02
$ node elb_crawler.js 2018 12
$ node elb_crawler.js 2018
$ node elb_crawler.js
$ ./elb_crawler.js
```
### Download ELB log files
```
$ YEAR=2018;MONTH=11;DAY=28
$ mkdir -p $YEAR/$MONTH/$DAY
$ cd $YEAR/$MONTH
$ aws s3 cp s3://route-stg-logs/elmenus/AWSLogs/733416403288/elasticloadbalancing/us-east-1/$YEAR/$MONTH/$DAY ./DAY --recursive
```
# 404.sh
It's a BASH script which extracts actual 404 links from a bunch of links such as Google Web Kit(GWT) sample, `elb_crawler.js` output or any text file which has a URL at each line. the links file must be called `links.txt` and it's gonna return a file called `404_links` as output 
### Example :
```
$ nohup ./404.sh &
$ tail -f nohup.out
$ tail -f 404_links
```
# Shortcode (encoder/decoder)
it's a nodeJS scripts to convert restaurant shortcode to ID and vice versa. use `encoder.js` to make short code out of ID and use `decoder.js` to convert a shortcode into an integer ID.
### Usage :
```
$ node encoder <restaurant_id> 
$ node decoder <short_code>
```
### Example :
```
$ node encoder 5
$ node decoder v4w5
$ ./encoder.js 5
$ ./decoder.js v4w5
```
# Published in legacy DB and return 404
it's a nodeJS script to get restaurants that returns 404 from ELB or GWT sample and were published in elmenus DB. If you're just wanna know the key difference between this script and the other ones. This script gets only actual 404 results, not just getting whatever it finds in DB. PS : you have to provide a 404 links file called `404_links` in order to start using the script.
### Example :
```
$ node script_404.js > 404_report.csv
```
# Published in elmenus and unpublished in elmenus_ordering
It's a nodeJS script to get restaurants that were **closed** and **published** in elmenus DB and unpublished in elmenus_ordering.
### Example :
```
node published_in_elmenus_unpublished_in_elmenus_ordering > report.csv
````
# Published In v4 but unpublished in v5
it's a nodeJS script to get restaurants that were published in `elmenus` DB and unpublished in `elmenus_ordering`.
### Query :
```sql
SELECT elmenus.restaurants.id v4_id, elmenus_ordering.restaurant.id AS v5_id, elmenus.restaurants.name_en AS v4_name , elmenus_ordering.restaurant.name_en AS v5_name, elmenus.restaurants.flag AS v4_state, elmenus_ordering.restaurant.state AS v5_state
FROM elmenus.restaurants
JOIN elmenus_ordering.restaurant
ON elmenus.restaurants.id = elmenus_ordering.restaurant.id
WHERE elmenus.restaurants.flag <> 0 AND elmenus_ordering.restaurant.state = 'UNPUBLISHED'
ORDER BY v4_state ASC
```
### Example :
```
$ node published_in_v4_but_unpublished_in_v5.js > report.csv
```
# Published in elmenus and unpublished in elmenus_ordering
It's nodeJS script to get restaurants that were **closed** and published in `elmenus` DB and unpublished in `elmenus_ordering`.
### Example :
```
$ node published_in_elmenus_unpublished_in_elmenus_ordering.js > report.csv
```
# Duplicated Restaurants
It's a nodeJS script to duplicated restaurants in elmenus_ordering
### Example :
```
$ node script_404.js > report.csv
```
### Query :
```SQL
SELECT restaurant.id as restaurant_id, restaurant.uuid as res_uuid, restaurant.name_en as res_name_en, restaurant.city_uuid as city_uuid, city.name_en as city_name_en, report.replicas
FROM (
	SELECT name_en, city_uuid, count(*) AS replicas
	FROM elmenus_ordering.restaurant
	GROUP BY name_en, city_uuid
	HAVING replicas > 1) AS report , elmenus_ordering.restaurant, elmenus_ordering.city
WHERE  restaurant.name_en = report.name_en
AND restaurant.city_uuid = report.city_uuid
AND restaurant.city_uuid = city.uuid
ORDER BY replicas DESC, report.name_en ASC
```
# Duplicated Branches
It's a nodeJS script to get duplicated branches in `elmenus_ordering`.
### Example :
```
$ node script_404.js > report.csv
```
### Query :
```SQL
SELECT branch.id AS branch_id, report.restaurant_uuid, report.name_en AS restaurant_name, branch.address_en, branch.area_uuid, area.name_en AS area_name, branch.state, report.replicas
FROM branch, area, (
	SELECT branch.uuid as branch_uuid, branch.restaurant_uuid, restaurant.name_en, branch.address_en, branch.area_uuid, branch.zone_uuid, count(*) as replicas
	FROM elmenus_ordering.restaurant, elmenus_ordering.branch
	WHERE restaurant.uuid = branch.restaurant_uuid
	GROUP BY restaurant.id, branch.address_en, branch.area_uuid
	HAVING replicas > 1) as report
WHERE branch.address_en = report.address_en
AND branch.area_uuid = report.area_uuid
AND report.zone_uuid = branch.zone_uuid
AND branch.restaurant_uuid = report.restaurant_uuid
AND branch.area_uuid = area.uuid
ORDER BY replicas desc, report.name_en, report.address_en
```
# Arabic URLs without search results
It's a nodeJS script to get Arabic URLs that might have encoding issues excluding Arabic search results from a group of URLs.
### Example :
```
$ node arabic_urls_without_search_results.js > report.csv
```
# Single (Photo/Review)
It's a nodeJS script to get single photo/review URLs from a group of results. PS: It requires a file that contains URL called `sorted_urls.txt`
### Example
```
$ node single-photo.js > report.csv
$ node single-review.js > report.csv
```
