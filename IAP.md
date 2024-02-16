# Use
### Open tab In App Purchase in Sunflower Control Panel
![iap](https://github.com/VirtueSky/sunflower/assets/56286032/fdda82e3-21a6-4417-a220-917bf3a3ea04)
- Add id iap into `Skus Data` and `Generate Product From SKusData`
- Create `Iap Purchase Product Event`
- Create `Iap is Purchase Product Event`
### Handle Purchase Success / Fail
- Create script PurchaseSuccess inherit from `IapPurchaseSuccess` and PurchaseFail inherit from `IapPurchaseFailed`
### Attach IapManager to the object in the scene
![iapM](https://github.com/VirtueSky/sunflower/assets/56286032/5a2b3678-d8fa-4484-8428-96c8951cbf56)
