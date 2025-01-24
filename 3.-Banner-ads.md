## Displaying a banner ad

Add the controls namespace at the top of your page:

```
xmlns:admob="clr-namespace:Plugin.AdMob;assembly=Plugin.AdMob"
```

and then place the banner in your page.

```
<admob:BannerAd AdUnitId="ca-app-pub-xxxxxxxxxxxxxxxx/xxxxxxxxxx" />
```

*Note: the `AdUnitId` is optional when using test ads - `AdConfig.UseTestAdUnitIds = true`.*

### Supported sizes

TODO

### Custom size ad

You can also create banners with custom sized by specyfing `AdSize="Custom"` in combination with `CustomAdWidth` and `CustomAdHeight`. For example:

```
<admob:BannerAd AdSize="Custom" CustomAdWidth="200" CustomAdHeight="200" /> 
```