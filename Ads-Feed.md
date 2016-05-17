> ###**This style does not monetize advertisement by impression**

You can choose to fill an entire page with advertisements. For that, you just need to use the **ILMAdsTableViewManager**.

###ILMAdsTableViewManager Methods
 - **initWithAdType:< ILMAdType > andNumberOfAdsPerPage: < NSUIInteger >**
 - **fetchNextPage**
 - **count**
 - **loadContentForCell:< UITableViewCell *> atIndexPath:< NSIndexPath * >**

###Steps:

- Instantiate **ILMAdsTableViewManager** with a number of entries to be fetched after each request, and the type of advertisement you wish to use.
- Set the cell to contain an NativeAdView or DisplayAdView.
    > [![cell_example]][cell_example]

- Do not forget to set the cell size for the expected xib size.**
   > [![table_view_set_height]][table_view_set_height]
- Call the fetch method every time you wish to get a new page.

 > Do not forget to show some loading to notify your user.
- Set the table view number of rows to the manager method **count**.


###Example

```objective-c
#import <InLocoMediaAPI/InLocoMedia.h>

@interface ILMAdsFeedViewController () 
<
UITableViewDataSource, 
UIScrollViewDelegate, //Using to notify that it reached the end of the table to fetch more
ILMAdTableViewManagerDelegate //Listener to when a new page was fetched
>

@property (nonatomic, strong) ILMAdsTableViewManager *manager;
@property UIView *footerView;

@end

@implementation ILMAdsFeedViewController


- (void)viewDidLoad
{
    [super viewDidLoad];
    
    self.tableView.dataSource = self;
    
    _manager = [[ILMAdsTableViewManager alloc] initWithAdType:ILMAdTypeNativeAdCoupon andNumberOfAdsPerPage:10];
    _manager.delegate = self;
    
    //It's recommended to include some loading while the pages are fetching to notify your user.
    _footerView = [self createFooterView];
    
    [_manager fetchNextPage];
    
}

- (UIView *)createFooterView
{
    UIView *footerView = [[UIView alloc] initWithFrame:CGRectMake(0.0, 0.0, 320.0, 40.0)];
    UIActivityIndicatorView *loadingIndicator = [[UIActivityIndicatorView alloc] initWithActivityIndicatorStyle:UIActivityIndicatorViewStyleGray];
    
    loadingIndicator.tag = 10;
    loadingIndicator.frame = CGRectMake(150.0, 5.0, 20.0, 20.0);
    loadingIndicator.hidesWhenStopped = YES;
    
    [_footerView addSubview:loadingIndicator];
    
    return footerView;
}

- (NSInteger)tableView:(UITableView *)tableView numberOfRowsInSection:(NSInteger)section
{
    return _manager.count;
}

- (UITableViewCell *)tableView:(UITableView *)tableView cellForRowAtIndexPath:(NSIndexPath *)indexPath
{
    static NSString *AdCellIdentifier = @"Cell";

    UITableViewCell *cell = [tableView dequeueReusableCellWithIdentifier:AdCellIdentifier forIndexPath:indexPath];
    
    [_manager loadContentForCell:cell atIndexPath:indexPath];
    
    return cell;
}

- (void)scrollViewDidScroll:(UIScrollView *)scrollView
{
    if (scrollView.contentOffset.y == scrollView.contentSize.height - scrollView.bounds.size.height)
    {
        self.tableView.tableFooterView = _footerView;
        [(UIActivityIndicatorView *)[_footerView viewWithTag:10] startAnimating];
        [_manager fetchNextPage];
    }
}

- (void)tableView: (UITableView *)tableView didSelectRowAtIndexPath: (NSIndexPath *)indexPath
{
    [self.tableView deselectRowAtIndexPath:indexPath animated:YES];
}

#pragma mark AdManager delegate

- (void)ubeAdManager:(ILMAdsTableViewManager *)adManager didReceiveAds:(NSUInteger)ammountOfAdsReceived
{
    [(UIActivityIndicatorView *)[_footerView viewWithTag:10] stopAnimating];
    [self.tableView reloadData];
}

- (void)ubeAdManager:(ILMAdsTableViewManager *)adManager didFailToReceiveAdWithError:(ILMError *)error
{
    [(UIActivityIndicatorView *)[_footerView viewWithTag:10] stopAnimating];
    //No Advertisement Available
}

```
[table_view_set_height]: https://s3.amazonaws.com/mobile-api/IOS/1.1/Documentation/table_view_height_tutorial.png
[cell_example]: https://s3.amazonaws.com/mobile-api/IOS/1.1/Documentation/ad_feed_cell_example.png