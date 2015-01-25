If you don't want to analyse the whole frame but part of it, you can crop it:

```objective-c
- (void)addCropRect
{
    CGRect myRect = CGRectMake(20, 20, 200, 125);
     
    [self addRectToView:myRect];
     
    [_myVs setImageCropRect:myRect];
}
```