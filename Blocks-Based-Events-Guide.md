**MGBoxKit** provides any extremely lightweight API for responding to user interaction, keypath observing, and custom events. With the goal being to allow similar event handling convenience for Objective-C to what [jQuery](http://www.jquery.com/) provides for Javascript.

## Tap, Swipe, and Hold

Tap, swipe, and hold handlers are available on all [MGBox](MGBox) derivatives, and are part of the [MGLayoutBox](MGLayoutBox) protocol. To use them, simply assign a block to the appropriate handler property. You can toggle them on and off with [tappable](-[MGLayoutBox tappable]), [swipable](-[MGLayoutBox swipable]), and [longPressable](-[MGLayoutBox longPressable]). If necessary, you can access and modify the gesture recognisers directly through [tapper](-[MGLayoutBox tapper]), [swiper](-[MGLayoutBox swiper]), and [longPresser](-[MGLayoutBox longPresser]).

    box.onTap = ^{
        NSLog(@"you tapped my box!");    
    };
    box.onSwipe = ^{
        NSLog(@"you swiped, m'lord?");
    };
    box.onLongPress = ^{
        NSLog(@"you can let go now.");
    };
  
Read the gesture sections of the MGLayoutBox docs for full details.

## Keypath Observing

**Cocoa**'s keypath observing API is verbose, sometimes cumbersome, and often a source of crashes. **MGBoxKit** provides a concise, precise alternative that won't crash. 

### Observing in MGBoxKit

At the top of your `.m` file:

    #import "NSObject+MGEvents.h"

Somewhere in the `.m` file:

    [box onChangeOf:@"selected" do:^{
        NSLog(@"the new selected value is: %d", box.selected);
    }];

See NSObject(MGEvents) for further details. (**Note:** There aren't any. That's all there is to it.)

### Observing in Plain Cocoa

Add an observer:

    [box addObserver:self forKeyPath:@"selected" options:NSKeyValueObservingOptionNew context:nil];

Implement an observer method (that may require code to distinguish between multiple keypath/object combinations):

    - (void)observeValueForKeyPath:(NSString *)keypath ofObject:(id)object
                            change:(NSDictionary *)change context:(void *)context {
        if (object == box && [keypath isEqualToString:@"selected"]) {
            NSLog(@"the new selected value is: %d", [object selected]);
        }
    }

And avoid crashes:

    - (void)dealloc {
        [box removeObserver:self forKeyPath:@"selected"];
    }

## Control Event Observing

Responding to button taps and other `UIControl` events in **Cocoa** isn't awful, but it could be better. **MGBoxKit** provides a more modern approach.

### Control Events in MGBoxKit

At the top of your `.m` file:

    #import "UIControl+MGEvents.h"

Somewhere in the `.m` file:

    [button onControlEvent:UIControlEventTouchUpInside do:^{
        NSLog(@"i've been touched up inside. golly.");
    }];

See UIControl(MGEvents) for further details.

### Control Events in Plain Cocoa

Add a target:

    [button addTarget:self action:@selector(tappedTheButton) forControlEvents:UIControlEventTouchUpInside];

And implement a method to respond to the event:

    - (void)tappedTheButton {
        NSLog(@"the button has been touched up inside.");
    }

## Custom Events and Triggers

In plain **Cocoa**, custom events are provided by `NSNotificationCenter`. The API isn't awful, but could be less cumbersome.

### Custom Events in MGBoxKit

At the top of your `.m` file:

    #import "UIControl+MGEvents.h"

Somewhere in the `.m` file:

    [earth on:@"ChangedShape" do:^{
        NSLog(@"the earth has changed shape");
    }];

Then trigger the event:

    [earth trigger:@"ChangedShape"];

See NSObject(MGEvents) for further details, including alternative triggers and handlers for providing context, and for once-off events.

### Custom Events in Plain Cocoa

In your `.h` file:

    @property (nonatomic, retain) id earthObserver;

Somewhere in the `.m` file:

    self.earthObserver = [NSNotificationCenter.defaultCenter addObserverForName:@"ChangedShape" object:earth queue:nil 
        usingBlock:^(NSNotification *note) {
            NSLog(@"the earth has changed shape");
        }];

Then trigger the event:

    [NSNotificationCenter.defaultCenter postNotificationName:@"ChangedShape" object:earth];
