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
Now the ad manager will place ads in your table view according with the adUnit passed in the adRequest.
You can use your table view as you wish. 

**OBS:For correct usage do not set the tableView delegate or dataSource after the 'linkTableView:withDelegate:andDataSource:' call.**

The Native Ad List parameters can be set in Ad Unit page, in In Loco Media's dashboard. There, you can set the following parameters:
- Initial Ad Position: Position of the first Ad.
- Ad interval: Number of rows between ads. 
- Ads count limit: Maximum number of ads that can be loaded on the table.
- Exhibition type: Immediate (Ads will be displayed in their positions regardless of being visible or not) or After Scroll (only display ads after movements on the table view).

[native_ad_config_list]: https://s3.amazonaws.com/mobile-api/Android/2.00/Documentation/native_ad_unit_config_list.png

[new_ad_unit]: https://accounts.inlocomedia.com/publishers/applications/ad_units/new
[ad_unit]: https://github.com/In-Loco-Media/inlocomedia-android-sdk/wiki/AdUnit