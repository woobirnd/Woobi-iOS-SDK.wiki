## Creating your application

Your application can be setup and approved by your dedicated account manager.  

In order to setup the application and receive your app ID, you must provide the following information to your account manager: App name - The app name as shown in the Appstore. Min CPM - this will be the floor pricing you are willing to start receiving video. This can be adjusted at any time. If you do not wish to setup a min CPM, an automatic min price of $0.01 will be setup.  

### Setting up a Postback URL

Postback is relevant for Video Ad formants: Vidget  

The postback is a server-side HTTP GET notification notifying your server that a user has completed watching the video and should be rewarded. Woobi expects a success message response (200 OK).  

The postback URL contains a base URL and "placeholders" that are replaced in real-time with the actual values.

Base URL -  must be provided in order for your account manager to setup in advanced.  

#### Mandatory Place holder:
User Id - user_id

#### Optional Place holders:
* Device IP - device_ip
* Device IDFA - device_ifa
* APP Bundle - app_bundle
* App Name - app_name
* IP - IP  

**Here is an example of postback URL:**  
`http://YourServer.com/Woobi/callback_for_Woobi.php?user_id=${USER_ID}device_ip=${DEVICE_IP}&device_ifa=${DEVICE_IDFA}`
`&app_bundle=${APP_BUNDLE}&app_name=${APP_NAME}&ip=${IP}`  

**Note:**  
You must setup in advanced how many credits\items you would like to reward the users for watching the videos. This must be setup on your side.  
Video length is setup at 90 seconds automatically unless requested differently.