# Use
### Open tab In App Purchase in Sunflower Control Panel
![iap](https://github.com/VirtueSky/sunflower/assets/56286032/fdda82e3-21a6-4417-a220-917bf3a3ea04)
- Add id iap into `Skus Data` and `Generate Product From SKusData` to generate `IapDataVariable`
- Create `Iap Purchase Product Event`
- Create `Iap is Purchase Product Event`
### Handle Purchase Success / Fail
- Create script PurchaseSuccess inherit from `IapPurchaseSuccess` and PurchaseFail inherit from `IapPurchaseFailed`
- Demo Script Purchase Success
```csharp

using UnityEngine;
using VirtueSky.Iap;

[CreateAssetMenu(menuName = "IapRemoveAdsSuccess", fileName = "iap_remove_ads_success")]
public class IapRemoveAdsSuccess : IapPurchaseSuccess
{
    public override void Raise()
    {
        //Handle Remove Ads
        Debug.Log("Remove Ads success");
    }
}

```
- Demo Script Purchase Fail
```csharp

using UnityEngine;
using VirtueSky.Iap;

[CreateAssetMenu(menuName = "IapRemoveAdsFail", fileName = "iap_remove_ads_fail")]
public class IapRemoveAdsFail : IapPurchaseFailed
{
    public override void Raise()
    {
        UnityEngine.Debug.Log("Iap Remove Ads Fail");
    }
}

```
- Create and attach scriptable `PurchaseSuccess`/`PurchaseFail` to `IapDataVariable`
![Screenshot 2024-02-16 173956](https://github.com/VirtueSky/sunflower/assets/56286032/28eda2c3-4406-4cf0-81ed-15b7f0d790e7)


### Attach IapManager to the object in the scene
![iapM](https://github.com/VirtueSky/sunflower/assets/56286032/5a2b3678-d8fa-4484-8428-96c8951cbf56)
### Handle Script to use
- Demo Script
```csharp

using UnityEngine;
using VirtueSky.Iap;

public class IapTest : MonoBehaviour
{
    public IapDataVariable removeAds;
    public EventIapProduct eventIapProduct;
    public EventIsPurchaseProduct eventIsPurchaseProduct;

    public void BuyRemoveAds()
    {
        removeAds.OnPurchaseCompleted(() => { Debug.Log("Remove Ads Completed"); }).Purchase(eventIapProduct);
    }

    public bool IsBuyRemoveAds()
    {
        return eventIsPurchaseProduct.Raise(removeAds);
    }
}

```
![Screenshot 2024-02-16 174939](https://github.com/VirtueSky/sunflower/assets/56286032/00f27c8a-e8b4-44dd-8d18-8c6580702634)

- Note: You should use `OnPurchaseCompleted()` callback for ui setup after successful purchase. This callback is only called once when you click to buy

### Restore Purchase
Restore purchase only applies to Non-Consumable items

Restore Purchase is a mandatory feature on iOS to be able to be released to the store.

On Android when you successfully purchased RemoveAds. Then you uninstall your game and reinstall it. If you click buy remove ads again, google play system will report that you already own this item and can't buy it again, now the user has removed ads but the game still displays ads (incorrect). We will need to handle restore purchase of the user's purchased items so that the user avoids this situation.

On Android restore purchase will be called automatically when you reinstall the game via method `ConfirmPendingPurchase` call in `OnInitialized`. On ios you will need to create a restore purchase button for the user to click

When the restore is successful, it will automatically call the successful purchase callback of each item for further processing for the user

