* Include the following frameworks

![Include these frameworks](https://s3-us-west-1.amazonaws.com/aumentia/wiki/configure/vs1.png)


* Add the below linker flags:
`-mthumb -lstdc++ -lz -lm -mfpu=neon -mtune=cortex-a8` 

![Other Linker Flags](https://s3-us-west-1.amazonaws.com/aumentia/wiki/configure/vs2.png)


* Include the **VS.framework** and add its protocols 
```objective-c
#import <VS/vsPlugin.h>
...
 
@interface ViewController : UIViewController<imageMatchedProtocol, QRMatchedProtocol,...>

@end
```

* The .m file where you include the framework must be compiled supporting cpp, so change the “**File Type**” to “**Objective-C++ Source**“. 

![objc++](https://s3-us-west-1.amazonaws.com/aumentia/wiki/configure/vs3.png)

* Add your own camera. You should create a protocol that will be receiving each output frame. We will send this frame to the engine to analyse it.
 We provide the CaptureSessionManager class to take care of all the camera aspects.
 You just will need to set it up:

```objective-c
#pragma mark - Add external camera
 
- (void)initCapture {
     
    // init capture manager
    _captureManager = [[CaptureSessionManager alloc] init];
     
    _captureManager.delegate = self;
     
    // set video streaming quality
    _captureManager.captureSession.sessionPreset = AVCaptureSessionPresetMedium;   //480x360
     
    [_captureManager setOutPutSetting:[NSNumber numberWithInt:kCVPixelFormatType_32BGRA]]; //kCVPixelFormatType_420YpCbCr8BiPlanarVideoRange
     
    [_captureManager addVideoInput:AVCaptureDevicePositionBack]; //AVCaptureDevicePositionFront / AVCaptureDevicePositionBack
    [_captureManager addVideoOutput];
    [_captureManager addVideoPreviewLayer];
     
    CGRect layerRect = self.view.bounds;
     
    [[_captureManager previewLayer] setOpaque: 0];
    [[_captureManager previewLayer] setBounds:layerRect ];
    [[_captureManager previewLayer] setPosition:CGPointMake( CGRectGetMidX(layerRect), CGRectGetMidY(layerRect) ) ];
     
    // create a view, on which we attach the AV Preview layer
    _cameraView = [[UIView alloc] initWithFrame:self.view.bounds];
    [[_cameraView layer] addSublayer:[_captureManager previewLayer]];
     
    // add the view we just created as a subview to the View Controller's view
    [self.view addSubview: _cameraView];
     
    // start !
    [self performSelectorInBackground:@selector(start_captureManager) withObject:nil];
     
}
 
- (void)removeCapture
{
    [_captureManager.captureSession stopRunning];
    [_cameraView removeFromSuperview];
    _captureManager     = nil;
    _cameraView         = nil;
}
 
- (void)start_captureManager
{
    @autoreleasepool
    {
        [[_captureManager captureSession] startRunning];
    }
}
```
and implement its callbacks:

```objective-c
#pragma mark - External Camera Delegates
 
- (void)processNewCameraFrameRGB:(CVImageBufferRef)cameraFrame
{
    [_myVs processRGBFrame:cameraFrame saveImageToPhotoAlbum:NO ];
}
 
- (void)processNewCameraFrameYUV:(CVImageBufferRef)cameraFrame
{
    [_myVs processYUVFrame:cameraFrame saveImageToPhotoAlbum:NO];
}
```