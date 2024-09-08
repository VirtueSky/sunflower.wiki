# What
- Rate and review in the app without you having to go to the store

![iar-flow](https://github.com/VirtueSky/sunflower/assets/102142404/a897e91c-1d10-4830-9131-00eb6a276bbd)


# Use
### Create scriptable In App Review
- Open tab `In App Review` in `Magic Panel` > `Create Scriptable In App Review`

<img width="915" alt="Screenshot 2024-09-08 at 21 00 33" src="https://github.com/user-attachments/assets/d9698530-0211-4bd7-9971-f669445b9147">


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