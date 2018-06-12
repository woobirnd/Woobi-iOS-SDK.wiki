### Reporting
You are able to download all reports using the following call either by CSV file or XML\JSON feed.
All reports are UTC time zone.  

The feed is available at: https://api.rtb.woobi.com/report?_token={YOUR_API_TOKEN}  

**Please contact your account manager for your API Token.**  

To view stats for a specific period of time, use the following query string parameters:  
&where.date.start={YYYY-MM-DD}&where.date.end={YYYY-MM-DD}  

For example: https://api.rtb.woobi.com/report?_token={YOUR_API_TOKEN}&where.date.start=2017-01-01&where.date.end=2017-01-31  

For your convenience, you can add or remove various dimensions and counters according to your needs.  

**List of optional dimensions:**  
* Date
* Country
* Site_domain
* App_bundle  

To add your app name to the report, please add &lable=1   

Please note, you can choose only one dimension per report, except ‘date’ which has to be added to all reports.  
For example: https://api.rtb.woobi.com/report?_token={YOUR_API_TOKEN}&dimensions=date,country&lable=1  

**List of optional counters:**  
* ssp_requests - number of requests for video
* ssp_no_bids - number of non filled requests
* ssp_bids - number of times the request where filled
* vast_complete - number of completed video views  

#### For your convince, here are 2 most common use of the reports:**
1. Report with date, country and requests:
http://api.ssp.woobi.com/report?_token=PLACE_TOKEN_HERE&counters=ssp_requests&dimensions=country,date&where.date.start=2018-01-01&where.date.end=2018-01-01&export=csv
1. Report with date, requests, vast start, vast complete, vast impressions, cost:
http://api.ssp.woobi.com/report?_token=PLACE_TOKEN_HERE&counters=ssp_requests,ssp_amount,vast_start,vast_complete,vast_impressions&dimensions=date&where.date.start=2018-01-10&where.date.end=2018-01-10&export=csv  