## Motion Detection

Create **virtual buttons** by detecting motion within regions of interest that you define.

### Init a motion detection instance

Import the VSMotion header:

```objective-c
#import <VS/VSMotion.h>
```

Init the library setting your **API Key** and the **DEBUG** flag. If that FLAG is set to **YES**, you will get on the console some useful debug messages.

```objective-c
VSMotion *aumMotion = [[VSMotion alloc] initWithKey:@"749c6205e9c035d3850b509aa94d1bb5d8d89b4a" setDebug:YES];
```

### Configure the VSMotion

Enable the **motion detection filter**: the engine will not search if the device is moving. This option makes it more difficult to get false positives. The threshold goes from 0 to 10 being 0 very sensitive and 10 less sensitive.

```objective-c
[aumMotion initMotionDetectionWithThreshold:3 enableDebugLog:NO];
```

Set the number of frames the virtual buttons will remain inactive after one is triggered.

```objective-c
[aumMotion setInactivePeriod:[NSNumber numberWithInt:LOWDELAY]];
```

### Add and Remove ROIs ( regions of interest ) or virtual buttons

To add a ROI just define a CGRect taking in consideration that the values are represented in percentages ( values from 0 to 100 ). E.g. CGRect(10, 10, 25, 50) x = 0.1*screen_width, y = 0.1*screen_height, w = 0.25*screen_width and h = 0.50 *screen_height

```objective-c
CGRect ROI1 = CGRectMake(5, 5, 20, 20);
[aumMotion addButtonWithRect:ROI1];
```

You can remove the ROIs one by one with their unique Id or clear all of them at once:

```objective-c
[aumMotion clearButtons];
```

### Callbacks

Your class should implement the **VSMotionProtocol**

header:
```objective-c
@interface ViewController : UIViewController<VSMotionProtocol, CameraCaptureDelegate>
```

implementation:
```objective-c
[aumMotion setVSMotionDelegate:self];
```

We got 2 functions: **buttonClicked** and **buttonsActive**

The first one will be called when a button is clicked providing the button unique id.

```objective-c
 - (void)buttonClicked:(NSNumber *)buttonId
{
    VSLog("Clicked button %d", buttonId.intValue);
}
```

When a button is clicked all the rest remain inactive for some frames. The second function will let us know if the buttons are active or inactive.

```objective-c
- (void)buttonsActive:(BOOL)isActive
{
    if ( !isActive )
    {
        VSLog("Buttons disabled");
    }
}
```
