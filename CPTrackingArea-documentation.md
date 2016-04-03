#CPTrackingArea documentation#

Cappuccino 0.9.9 introduces CPTrackingArea. Although this is a great leap forward, you must be aware that this is a disruptive update. Mouse events management changes radically with this update.

If your application relies on tracking mouse movements, it will, without any doubt, be broken with the introduction of CPTrackingArea.

Why ?

Because mouse events handling was really straightforward: every event was sent to all involved views.

With CPTrackingArea, only requesting views will receive requested events.

So, if you do nothing, your application with receive nothing (except, of course, standard Cappuccino controls).


```
@implementation MyViewClass (CPTrackingArea)

- (void)updateTrackingAreas
{
    [self removeAllTrackingAreas];

    [self addTrackingArea:[[CPTrackingArea alloc] initWithRect:CGRectMakeZero()
                                                       options:CPTrackingMouseEnteredAndExited | options:CPTrackingMouseMoved | CPTrackingActiveInKeyWindow | CPTrackingInVisibleRect
                                                         owner:self
                                                      userInfo:nil]];
}

@end
```
As a special first call to updateTrackingArea (see comments on source code) is implemented, this method is the simplest way to do the trick...
