Configuring DFP to Fixed-Size Banner
===
Firstly access the <a href="http://www.google.com/dfp" target="_blank">DFP interface web</a> and follow the bellow steps to configure the DFP Mediation:

1. Configure Ad Unit
---
- Click on **Inventory** tab;
- Make sure the size specified in the *Ad Unit* is included on the [InLocoMedia Types](Display-Ads#types).

![dfp_adunit]

> If you don't have an Ad Unit, click on **New ad unit** to create it.

2. Configure Order
---
- Click on **Orders** tab;

If you have already registered an *InLocoMediaOrder*:
- Enter in the Order details page.
- Click **New line item**.
- Skip to next step.

Otherwise:
- Click on **New order** button.
- Insert the attributes:
    - Name: **InLocoMediaOrder**
    - Advertiser: *Ad a new company*
        - Type: **Ad network**
        - Name: **InLocoMedia**
    - Trafficker: *[Someone who responsible for tracking the performance of this order]*

    ![add_order]

3. Add Line Item
---
In the *New line item* page, insert the following attributes and *Save*:
- Name: **InLocoMedia-iOS-Banner**
- Size: *[Same size specified in the Ad Unit]*
- Settings:
    * Type: **Network**
    * Start time: **Immediately**
    * End time: **Unlimited**
    * Goal: **100**
    * Rate: *[Contact us to get the current eCPM]*
- Add targeting:
    * Inventory: **[*Include the Ad Units*]**.

![add_lineitem]

4. Add Creative
---
- Open **InLocoMediaOrder** > **InLocoMedia-iOS-Banner** (line item).
- Click **Add creatives**.

    ![add_creative1]

- In **Mobile App** tab, click **SDK mediation**.

    ![add_creative2]

- Insert the follow attributes:
    * Name: **InLocoMedia-iOS-Banner[size]**
    * Target ad unit size: *[Same size specified in the Ad Unit]*
    * Ad Network:   
        * Select network: **Custom Event** 
        * Label: **InLocoMedia**
        * Class name: **UBEGADBannerAdapter**

    ![add_creative3]

- Click **Save**.

5. Conclusion
---
Make sure the *Order* and *Line items* statuses are *Ready*.

![conclusion]

If all is ok, the *Ad Unit* will soon be enabled to mediate the InLocoMedia.

[dfp_adunit]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/dfp-adunit.png
[add_order]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/dfp-add-order.png
[add_lineitem]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/fixedsize/dfp-add-line.png
[add_creative1]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/dfp-add-creative1.png
[add_creative2]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/dfp-add-creative2.png
[add_creative3]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/fixedsize/dfp-add-creative3.png
[conclusion]: https://s3.amazonaws.com/mobile-api/IOS/1.4/Documentation/dfp/dfp-add-conclusion.png