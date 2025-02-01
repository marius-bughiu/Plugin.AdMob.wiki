The plugin allows you to explicitly specify an `AdUnitId` for each individual view or API.

For example, for a banner ad, you can specify the `AdUnitId` directly on the view:

```
<admob:BannerAd AdUnitId="ca-app-pub-xxxxxxxxxxxxxxxx/xxxxxxxxxx" />
```

While for an intersticial ad you can specify it when creating or preparing an ad.

```
IInterstitialAd CreateAd(string adUnitId = null);
void PrepareAd(string adUnitId = null);
```

## Default ad unit IDs

You can also define default ad unit IDs in case you want to use the same IDs all throughout the application. You can set them through `AdConfig.DefaultBannerAdUnitId` and `AdConfig.DefaultInterstitialAdUnitId`.

## Test ad units

For testing purposes, you can set `AdConfig.UseTestAdUnitIds`. This will override any ad unit IDs you may have defined in your app, with AdMob test IDs which display test ads and are safe to interact with.