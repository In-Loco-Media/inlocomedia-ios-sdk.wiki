Configuring DFP to Fixed-Size Banner
===
Firstly access the [DFP interface web][dfp_site] and follow the steps to configure the DFP Mediation.

1. Configure Ad Unit
---
- Click on **Inventory** tab;
- Select or create an *ad unit* which you will extend with InLocoMedia.

> Make sure that the fixed size setted in Ad Unit is supported by the InLocoMedia.

2. Adding Order
---
If you have already registered an *InLocoMediaOrder*, open the Order details page and skip to next step.

Otherwise:
- Click on **Orders** tab;
- Click on **New order** button.
- Set the attributes of the *Order* and the *InLocoMedia Company*:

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
    * Inventory: ***Select the Ad Unit***.

![add_lineitem]

4. Add Creative
---
In the *Line Item* page:
- Click **Add creatives**.
- Click **SDK mediation**.
- Insert the follow attributes:
    * Name: *[Free to choose]*
    * Target ad unit size: *[Same size specified in the Ad Unit]*
    * Ad Network:   
        * Select network: **Custom Event** 
        * Label: **InLocoMedia**
        * Class name: **UBEGADBannerAdapter**
- Click **Save**.

![add_creative]

5. Conclusion
---
Now, wait a few minutes to request a new ad with the DFP SDK. 

The newly configured Ad Unit soon will be ready to mediate the InLocoMedia.

[dfp_site]: http://www.google.com/dfp
[add_order]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/dfp-add-order.png
[add_lineitem]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/dfp-add-lineitem.png
[add_creative]: https://s3.amazonaws.com/mobile-api/Android/v1.6/Documentation/dfp-add-creative.png