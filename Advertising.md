# Advertising for unity
(Tested with applovin >5.11.3 and google admob >8.5.2)


# Use
## Setting
### Open tab Advertising in Sunflower Control Panel
![Screenshot 2024-02-16 165955](https://github.com/VirtueSky/sunflower/assets/56286032/21d8eff0-adca-450b-b95d-01fd31c7492d)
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
