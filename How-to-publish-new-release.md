1. **Check that in master branch in [Delivery client](https://github.com/Kentico/delivery-sdk-php/blob/master/src/KenticoCloud/Delivery/DeliveryClient.php) the private field called $sdkVersion match version you are going to release. If not edit this file to have the proper version set. This property is used for adding information to http request from what version of SDK are the requests send from.**
```
private $sdkVersion = '1.1.0';
```
2. Go to [SDK github page](https://github.com/Kentico/delivery-sdk-php)
3. Select Releases
4. Click draft a new release
5. Define a tag value to the one that is defined in $sdkVersion field in [Delivery client](https://github.com/Kentico/delivery-sdk-php/blob/master/src/KenticoCloud/Delivery/DeliveryClient.php).
6. Define release title
7. To the description summarize new feature and important changes since last release
8. (Optionaly) If the version is pre-release, check This is a pre-release version
9. Hit publish release
