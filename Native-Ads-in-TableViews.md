## Native Ads
Native ads are advertisements that allow you to customize them according to the look and feel of your application.

> After the advertisement is clicked, an url will be opened. For more info about it, read the [Deeplink](Deeplink) page

In general, native ads have a combination of the following elements:

* **Title** (UILabel class)
* **Description** (UILabel class)
* **Highlight text** (UILabel class)
* **Icon** (ILMWebImageView class)
* **Content image** (ILMWebImageView class)
* **Button** (UIButton class)

There are 2 predefined types of Native Ad: Small, Large.

  * **ILMAdTypeNativeAdSmall**
  * **ILMAdTypeNativeAdLarge**
    
Each type disposes the elements in a different way.
The default xib (the one used on AdSamples) file contains the necessary data for the view to be shown. You are free to rearrange the elements position, change color, text, or any visual attribute that you like. A valid xib will have at least the **Title** and one of the **Images** (Content or Icon).

> **You should not change any element view class.**

##Usage on Lists

To use Native ads with in your lists you need first to create the layout of the native cell to want to exhibit.In order to do this, create a xib and add a UITableViewCell:

![createXib]

Then, you must change the custom class to ILMNativeAdCell:

![customCell]

After that, you should add an UIView inside and change its custom class to ILMNativeAdView as described at our [Native Ad Documentation][native_ads_doc]:

![nativeViewInsideCell]

Now you need to link the Native view with the Native Cell outlet:

![linkTheOutlet]

You can now finish your custom layout for your native ad and progress to your code. In your ViewController you 
should instantiate a **ILMNativeAdTableViewManager** and link with your UITableView object, and we will deal with all ad placement, and management.
You can implement your UITableView delegates as usual and link it with our tableViewManager.

```objective-c
@interface ILMNativeAdTableView () <UITableViewDelegate, UITableViewDataSource>

@property (weak, nonatomic) IBOutlet UITableView *tableView;
@property ILMNativeAdTableViewManager *adPlacer; //Our Native ad placer on tableViews
@property NSInteger height; //height for native ad rows on the tableView 
@property NSString *nativeNib; // name of the nib with the ILMNativeAdCell layout

@end

@implementation ILMNativeAdTableView

- (void)viewDidLoad
{
    [super viewDidLoad];
    
    ...
    
    ILMAdRequest *adRequest = [[ILMAdRequest alloc] init];
    adRequest.adUnitId = <your-ad-unit>;
    //create an ad manager for your tableview
    self.adPlacer = [[ILMNativeAdTableViewManager alloc] initWithNibName:self.nativeNib andAdCellHeight:self.height];
    self.tableView.rowHeight = self.height;
    // link it with your tableView
    [self.adPlacer linkTableView:self.tableView withDelegate:self andDataSource:self];
    //start loading ads
    [self.adPlacer loadAds:adRequest];
    
    ...
}

//UITableViewDelegate and UITableViewDataSource implementation

...

```
Now the ad manager will place ads in your table view according with the adUnit used in the adRequest.
You can use your table view as you wish. 

>In case you want consult values in the tableView be aware that our ads are placed inside the table view. To correctly recover the indexPath related to your data you can use two methods of the ILMNativeAdTableViewManager:
```objective-c
(BOOL)isAdPosition:(NSInteger)position;
(NSIndexPath *)adjustedPosition:(NSIndexPath *)index;
``` 
The two methods above should only be used if you are accessing the tableView positions through the tableView object, all delegates calls have the values already adjusted to make the integration easier.
Use isAdPosition to check if a row for given an indexPath is an ad position. Given an indexPath of the tableView the method adjustedPosition: returns the indexPath related to your data as if there were no ads in the table.

**OBS:For correct usage do not set the tableView delegate or dataSource after the 'linkTableView:withDelegate:andDataSource:' call.**

Additional Configuration Parameters
---

The Native Ad List parameters can be set in Ad Unit page, in In Loco Media's dashboard. There, you can set the following parameters:

- **Display mode**: Set the display mode of a NativeAdAdapter. The possible values are *IMMEDIATELY* and *AFTER_SCROLLING*.
    - *IMMEDIATELY*: When an ad is loaded, it is put in a current visible position of the list.
    - *AFTER_SCROLLING*: When the ad is loaded, it is put out of the current portion visible of the list, so the ad will appear only after the user scrolling. 
        
        > The mode *AFTER_SCROLLING* don't cause that unpleasant abrupt changes in the list when the ads are loaded. 
 
    > Default Value: IMMEDIATELY

- **Interval between ads**: Set the amount of original items that will be showed between each native ad.

    > Default Value: 5

- **Ad initial position**: Set the position of the first native ad.

    > Default Value: 'The same value as the interval between items'

- **Ad limits**: Set the limit of native ads loaded in that adapter.

    > Default Value: 'No Limit'

<br>
The Native Ad List parameters can be set in Ad Unit page, in In Loco Media dashboard.
![native_ad_config_list]

## Complete Ads Bundle
####[Download here] [complete_bundle]
You need to download the bundle to get the images and xib if you want to use our samples native ads. You can **[download][complete_bundle]** the complete bundle for all native ad types, or each of them individually (in the links below). The bundle contains the xib file for each ad style and some images as the default styles.

## Native Small Bundle
####[Download here] [native_small_bundle]
![native_small_guideline]

## Native Large Bundle
####[Download here] [native_large_bundle]
![native_large_guideline]

[native_ad_config_list]: https://s3.amazonaws.com/mobile-api/Android/v2/Documentation/native_ad_unit_config_list.png

[createXib]:https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/CreateEmptyXib.png
[linkTheOutlet]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/LinkTheOutlet.png
[nativeViewInsideCell]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/NativeViewInsideIt.png
[customCell]:https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/CustomTableViewCell.png

[native_ads_doc]: https://github.com/In-Loco-Media/inlocomedia-ios-sdk/wiki/Native-Ads
[new_ad_unit]: https://accounts.inlocomedia.com/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit

[complete_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Resources/InLocoMediaAdsCompleteBundle.zip
[native_small_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Resources/InLocoMediaNativeAdLageBundle.zip
[native_large_bundle]: https://s3.amazonaws.com/mobile-api/IOS/v2/Resources/InLocoMediaNativeAdSmallBundle.zip

[native_small_guideline]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_small_guideline.png
[native_large_guideline]: https://s3.amazonaws.com/mobile-api/IOS/v2/Documentation/native_ad_large_guideline.jpeg