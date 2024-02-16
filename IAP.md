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
- Create and attach ``PurchaseSuccess`/`PurchaseFail` to `IapDataVariable`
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
