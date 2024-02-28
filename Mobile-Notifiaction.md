# Use
### Create scriptable `Mobile Notification Chanel`
- Open tab `Notification Chanel` in `Sunflower Control Panel` > `Create Notification Chanel`

![Screenshot 2024-02-28 105037](https://github.com/VirtueSky/sunflower/assets/102142404/1ae415b6-92e1-48f3-8c4b-e1891d506c90)

- If you haven't installed mobile notification yet, you can click `Install Mobile Notification`
- If you haven't added define symbols yet, click `Add --> VIRTUESKY_NOTIFICATION`

### Notification Chanel Data

![Screenshot 2024-02-28 104933](https://github.com/VirtueSky/sunflower/assets/102142404/84588bc9-b3db-4ea1-a209-3037c1a8fe1c)

- `Identifier` : Id of chanel
- `Minute` : After time `Minute`, a notification will be sent
- `Repeat` : With `true`, notification sending will be repeated
- `Big Picture` : With `true`, notification use pig picture.

(note: File big picture must be place in folder `StreamingAsset`, Name Picture must contains file extension ex `.jpg`)

![mJSRu](https://github.com/VirtueSky/sunflower/assets/102142404/43466384-5675-4536-be65-5b89821011a0)

- `Name Picture` : Name of pig picture
- `Datas`: Is a list containing notification  `tiles` and notification `messages`

### Send notification

- If use pic picture, you need add component `Notification Prepare`

![Screenshot 2024-02-28 111535](https://github.com/VirtueSky/sunflower/assets/102142404/26de56e7-2ed5-4ad7-be61-a75da64d9cd8)

- Code demo send / schedule notification

   + Send(): Send notification immediately when calling the function
   + Schedule(): Schedule and will send notification after the time `Minute` set up in `Notification Chanel`

```csharp


    [SerializeField] private List<NotificationVariable> listNotificationVariable;

    void Start()
    {
        foreach (var notification in listNotificationVariable)
        {
            notification.Schedule();
        }
    }

    public void SendNotification()
    {
        foreach (var notification in listNotificationVariable)
        {
            notification.Send();
        }
    }

```

   