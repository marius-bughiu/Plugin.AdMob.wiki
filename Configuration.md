Each individual ad view allows you to specify an `AdUnitId`. 
You can also define default ad unit IDs in case you want to use the same IDs all throughout the application. You can set them through `AdConfig.DefaultBannerAdUnitId` and `AdConfig.DefaultInterstitialAdUnitId`.

For testing purposes, you can set `AdConfig.UseTestAdUnitIds`. This will override any ad unit IDs you may have defined in your app, with AdMob test IDs which display test ads and are safe to interact with.