# Not available in production yet!

Whenever an advertisement is clicked, it will throw an url that was set in the advertisement url parameter at the campaign creation (as shown on the image below). If you wish to open anything in your own app, you should execute the following steps.

![ads_create_ad_url]

First, at the moment of advertising, you must set an url with the parameters you wish to receive in your app.
```
<url_scheme>://<first_param_key>=<first_param_value>&<second_param_key>=<second_param_value>
```
Example:
```
ubee://?id=product_id&name=product_name
```
> Tip: You can use the whole [URI Scheme](http://en.wikipedia.org/wiki/URI_scheme) if you wish for differents activities to be opened

###Usage

Create a new url scheme in your info.plist file
![add_url_scheme_ios]

And add the url receive method on your AppDelegate file. 

```objective-c
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url sourceApplication:(NSString *)sourceApplication annotation:(id)annotation
{
    UBEURLParser *parser = [[UBEURLParser alloc] initWithURL:url];
    
    if ([url.scheme isEqualToString:@"<your_scheme>"]) {
        NSString *identifier = [parser valueForQueryParameter:@"<your_key>"];
    }

    return YES;
}
```
> Tip: You can use our URL Parser for retrieving the parameters or use your own.

[add_url_scheme_ios]: https://s3.amazonaws.com/mobile-api/IOS/1.1/Documentation/add_url_scheme.png
[ads_create_ad_url]: https://s3.amazonaws.com/mobile-api/IOS/1.1/Documentation/ads_create_advertisement_url.png
