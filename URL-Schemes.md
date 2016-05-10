Ads can use different urls schemes to redirect the user other than web pages. For exemple a ad can redirect to a facebook page or to a call. Starting from iOS 9 the application must declare all url schemes on the Info.plist file.
In order to do that add the key LSApplicationQueriesSchemes as an array type and add itens with the different schemes you want to allow

We recommend add the following schemes to your .plist files: fb, tel, telprompt.

Adding this schemes to your application will help us to send you Ads that your app is able to open, in case that you do not add these schemes we will only send you the default scheme allowed by iOS (https), limiting the campaigns you can receive.


Your plist should look like:

![](https://s3.amazonaws.com/mobile-api/IOS/2.00/Documentation/add_allowed_url_schemes.png)