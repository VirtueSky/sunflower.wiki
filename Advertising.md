# Advertising for unity
(Tested with applovin > v5.11.3 and google admob > v8.5.2)


# Use
## Setting
### Open tab Advertising in Magic Panel

![Unity_r1v2Ygg9sY](https://github.com/user-attachments/assets/9f48e6c7-492e-4a5b-9809-84ebdbe214ce)



  - Create AdClient and AdVariable  
  - Choose AdNetwork Max or Admob 
  - You can click install sdk if your project doesn't have it yet.
  - Add Scripting Define Symbols to use

### Set id for AdUnitVariable

  ![AdVariable](https://github.com/wolf-package/advertising/assets/126542083/f351e91d-9542-424b-89ff-25f6afa7ccec)

  (For Admob, you can get the test Id by going to `Context Menu` and selecting `Get Id Test`)
  
  ![idtest](https://github.com/wolf-package/advertising/assets/126542083/7ec8241b-5449-478d-be61-40eb38e53334)

### Attach `Advertising` to the object in the scene to load the ads
  
  ![Adsvertising](https://github.com/wolf-package/advertising/assets/126542083/47b53d5a-a65f-41be-b2f9-8e06cd09cb77)


### Script show ads (demo)
  
```csharp
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using VirtueSky.Ads;

public class AdsManager : MonoBehaviour
{
    public TextMeshProUGUI textNoti;
    public AdUnitVariable banner;
    public AdUnitVariable inter;
    public AdUnitVariable reward;

    public void ShowBanner()
    {
        Debug.Log(banner.IsReady());
        banner.Show();
    }

    public void ShowInter()
    {
        if (inter.IsReady())
        {
            LogMessage("inter is ready");
            inter.Show().OnCompleted(() => { LogMessage("inter is completed"); });
        }
        else
        {
            LogMessage("Inter is not ready");
        }
    }

    public void ShowReward()
    {
        if (reward.IsReady())
        {
            LogMessage("reward is ready");
            reward.Show().OnCompleted(() => { LogMessage("Reward is completed"); }).OnSkipped(() => { LogMessage("reward is skipped"); });
        }
        else
        {
            LogMessage("reward is not ready");
        }
    }

    void LogMessage(string message)
    {
        textNoti.text = message;
        Debug.Log(message);
    }
}
```

### Note: If `Enable GDPR`

- Android: Advertising will only be initialized after user consent allows requesting ads.
- iOS: If ATT is authorized, GDPR compliance will be initialized, and advertising will only be initialized after user consent allows requesting ads.<br> If ATT is not authorized, GDPR compliance will not be initialized, and advertising will proceed without GDPR conditions.
- When using GDPR, make sure you have [created the GDPR message in Admob](https://support.google.com/admob/answer/10113207?hl=vi)
- Advertising is successfully initialized only when the Android logcat shows `currentAdClient: ...`
