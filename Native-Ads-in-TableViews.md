To use Native ads with in your lists you can  create a **ILMNativeAdTableViewManager** and link with your UITableView object, and will will deal with all ad placement, and management.
You can implement your UITableView delegates as usual and link it with our tableViewManager.

```objective-c
@interface ILMNativeAdTableView () <UITableViewDelegate, UITableViewDataSource>

@property (weak, nonatomic) IBOutlet UITableView *tableView;
@property ILMNativeAdTableViewManager *adPlacer; //Our Native ad placer on tableViews
@property NSInteger height; //height for native ad rows on the tableView 
@property NSString *nativeNib; // name of the nib with the ILMNativeAdView layout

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

**OBS:For correct usage do not set the tableView delegate or dataSource after the 'linkTableView:withDelegate:andDataSource:' call.**

The Native Ad List parameters can be set in Ad Unit page, in In Loco Media's dashboard. There, you can set the following parameters:
- Initial Ad Position: Position of the first Ad.
- Ad interval: Number of rows between ads. 
- Ads count limit: Maximum number of ads that can be loaded on the table.
- Exhibition type: Immediate (Ads will be displayed in their positions regardless of being visible or not) or After Scroll (only display ads after movements on the table view).

Additional Configuration Parameters
---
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

[native_ad_config_list]: https://s3.amazonaws.com/mobile-api/Android/v2/Documentation/native_ad_unit_config_list.png

[new_ad_unit]: https://accounts.inlocomedia.com/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit