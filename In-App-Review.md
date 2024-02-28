# What
- Rate and review in the app without you having to go to the store

![iar-flow](https://github.com/VirtueSky/sunflower/assets/102142404/a897e91c-1d10-4830-9131-00eb6a276bbd)


# Use
### Create scriptable In App Review
- Open tab `In App Review` in `Sunflower Control Panel` > `Create Scriptable In App Review`

![Screenshot 2024-02-28 112655](https://github.com/VirtueSky/sunflower/assets/102142404/355e4071-c450-4923-8b9c-5c2afdfa8b8b)

- Here, if you do not have the support libraries for `In App Review`, you can install.
- You must add define symbols `VIRTUESKY_RATING` to use it.

![Screenshot 2024-02-28 112838](https://github.com/VirtueSky/sunflower/assets/102142404/abb4af88-eb28-4219-b3e2-cd8c330acc7a)

### Rate and review

```csharp

public InAppReview inAppReview;

    private void Start()
    {
        inAppReview.InitInAppReview();
    }

    public void RateAndReview()
    {
        inAppReview.RateAndReview();
    }

```