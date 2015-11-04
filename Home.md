## iPad 多任务 & Size Class

### iOS 9 New Feature
> **Multitasking Enhancements for iPad**

Slide Over, Spilt View and Picture in Picture

### 面临的问题
* Memory Pressure

[Adopting Multitasking Enhancements on iPad](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/AdoptingMultitaskingOniPad/index.html#//apple_ref/doc/uid/TP40015145-CH3-SW1)

### Slide Over
后续应该考虑系统占用了从右到左划入时存在的Slide Over事件拦截，so在设计中应该避免此类交互，例如网易新闻iPad端的评论划出功能

### Spilt View
Both Apps in Spilt View are running in the foreground
The app that provided the video, if it isn’t the primary or secondary app, is running in the background.

如果遵循iOS 8引入的新的UI最佳实践，那么适配多任务适配将会是一件很容易的实情。

**Actually：**
1. Most of us not use the best practice introduce by iOS8
2. Most of our UI & UE not consider adaptive design

> **Every iOS app—even one that opts out of using multitasking features—needs to operate as a good citizen in iOS 9.**
> 
> Now, even full-screen apps don’t have exclusive use of screen real estate, the CPU, memory, or other resources.

To participate effectively in this environment, an iOS 9 developer must carefully tune resource usage. If an app consumes too much time, screen updates can fall below 60 frames per second. 

### Characterize Your App and Scope Your Work
**Adopt Slide Over and Split View unless you have a specific reason not to.** From a customer’s perspective, an iOS 9 app that doesn’t adopt Slide Over and Split View feels out of place.

Consider opting out only if your app falls into one of these narrow categories:

> * Camera-centric apps, where using the entire screen for preview and capturing a moment quickly is your primary feature
> * Full-device apps, such as games that use iPad sensors as part of their core gameplay


To opt out of being eligible to participate in Slide Over and Split View, add the **UIRequiresFullScreen** key to your Xcode project’s **Info.plist** file and apply the Boolean value **YES**.

### Development Environment
Xcode 7 supports adopting multitasking enhancements on iPad.

Use the new features in Xcode 7, Simulator, and Instruments:
> * Each iOS app template in Xcode 7 is preconfigured to support Slide Over and Split View, including, for example, a LaunchScreen.storyboard file and a preconfigured Info.plist file. See Xcode Overview.
> * Auto Layout
> * Size Class
> * Asset Catalogs

![Alt text](./Screen Shot 2015-11-02 at 下午3.28.57.png)

### A Multitasking Mindset
Before iOS 9, you could write your app to use any available CPU, GPU, memory, I/O, and hardware resources and maintain a great experience. In iOS 9, this changes. It’s critical for every app to use resources efficiently so a user’s iPad experience is fluid and responsive.

For best user experience, the system tightly manages resource usage and terminates apps that are using more than their fair share.

**In iOS 9, it’s no longer appropriate to think in terms of device idiom or interface orientation.** Your app can find itself in either a compact or regular horizontal size class on iPad, with size changes independent of interface orientation. Instead, employ trait collections and size classes (see UITraitCollection Class Reference), and adopt the UIContentContainer and UITraitEnvironment protocols, as described in Slide Over and Split View Quick Start.

**Likewise, in iOS 9 it’s no longer appropriate to employ the screen’s bounds to gauge your app’s visible area. Instead, obtain the value of your app’s window’s bounds property (which the UIWindow class inherits from the UIView class.)**

> Your app’s bounds are under the user’s control. You cannot set your app’s bounds, nor can you prevent the bounds from changing.

**At a minimum, your required LaunchScreen.storyboard file must employ Auto Layout.** Throughout your app, use storyboards to help your views adapt to changing size classes as a user opens and uses your app in different contexts. Read Storyboard Help.

> TIP: 
> A user can disable Slide Over and Split View in Settings > General > Multitasking. If you think you’ve set up everything correctly and find that these features still don’t work, check this setting.

### How to adopt Spilt View
* Use latest iOS SDK(iOS 9 and later)
* Provide a **LaunchScreen.storyboard** file(instead of a .png image file)
* In your project's Info.plist file， Supported All interface Orientations

In Slide Over and Split View, the primary and secondary apps both run in the foreground and have equal standing with the system for most purposes. Only the primary app:
* Owns the status bar
* Is eligible to work with a second physical screen
* Can participate in Picture in Picture automatic invocation
* Can occupy two-thirds of the screen in landscape orientation, obtaining a regular horizontal size class in Split View (the secondary app can occupy, at most, half of the screen in landscape Split View, remaining in a compact horizontal size class)

**In Split View, the user controls the size of your app window. The user does this by rotating the device (as in previous versions of iOS) or by horizontally sliding the vertical divider that separates the primary and secondary apps. The system communicates either type of change to your app in the same way: as a bounds change to your window with concomitant changes to your root view controller’s size classes. (User movement of the divider also figures prominently in app state transitions, as described later in this section.)**

Previously, iPad horizontal and vertical size classes were always “regular.” With Slide Over and Split View, this changes dramatically. The following illustration shows the various size classes your app can encounter as a user configures the apps on an iPad screen in iOS 9.

![](https://developer.apple.com/library/ios/documentation/WindowsViews/Conceptual/AdoptingMultitaskingOniPad/Art/multitasking-size-classes_2x.png)

### Very Import

Correctly handling your app’s state transitions is more important in iOS 9. 

When the user moves the divider, the system calls your app delegate object with the **applicationWillResignActive**: protocol method. The system then resizes your app (offscreen) to capture one or more snapshots to provide a smooth user experience when the user eventually releases the divider. This is because the final bounds of your app’s window, at the time the user releases the divider, cannot be predicted. Complicating the story is the fact that the user might rotate the device while moving the divider.

If the user moves the divider all the way to the screen edge to dismiss your app, the system calls your **applicationDidEnterBackground**: protocol method.

## [Strategies for Handling App State Transitions](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/StrategiesforHandlingAppStateTransitions/StrategiesforHandlingAppStateTransitions.html#//apple_ref/doc/uid/TP40007072-CH8-SW1)

#### What to Do at Launch Time
When your app is launched (either into the foreground or background), use your app delegate’s **application:willFinishLaunchingWithOptions:** and **application:didFinishLaunchingWithOptions:** methods to do the following:
* Check the contents of the launch options dictionary for information about why the app was launched, and respond appropriately.
* Initialize your app’s critical data structures.
* Prepare your app’s window and views for display:
	* Apps that use OpenGL ES for drawing must not use these methods to prepare their drawing environment. Instead, defer any OpenGL ES drawing calls to the **applicationDidBecomeActive:** method.
	* Show your app window from your **application:willFinishLaunchingWithOptions:** method. UIKit delays making the window visible until after the application:didFinishLaunchingWithOptions: method returns.

**At launch time, the system automatically loads your app’s main storyboard file and loads the initial view controller.** 

Your application:willFinishLaunchingWithOptions: and application:didFinishLaunchingWithOptions: methods should always be as lightweight as possible to reduce your app’s launch time. Apps are expected to launch, initialize themselves, and start handling events in less than 5 seconds. 

#### The Launch Cycle
When your app is launched, it moves from the not running state to the active or background state, transitioning briefly through the inactive state. As part of the launch cycle, the system creates a process and main thread for your app and calls your app’s main function on that main thread. The default main function that comes with your Xcode project promptly hands control over to the UIKit framework, which does most of the work in initializing your app and preparing it to run.

Figure 4-1 shows the sequence of events that occurs when an app is launched into the foreground, including the app delegate methods that are called.
![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_launch_fg_2x.png)

When your app is launched into the background—usually to handle some type of background event—the launch cycle changes slightly to the one shown in Figure 4-2. The main difference is that instead of your app being made active, it enters the background state to handle the event and may be suspended at some point after that. **When launching into the background, the system still loads your app’s user interface files but it does not display the app’s window.**

![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_launch_bg_2x.png)

To determine whether your app is launching into the foreground or background, check the **applicationState** property of the shared UIApplication object in your **application:willFinishLaunchingWithOptions:** or **application:didFinishLaunchingWithOptions:** delegate method. When the app is launched into the foreground, this property contains the value **UIApplicationStateInactive**. When the app is launched into the background, the property contains the value **UIApplicationStateBackground** instead. You can use this difference to adjust the launch-time behavior of your delegate methods accordingly.

#### What to Do When Your App Is Interrupted Temporarily

* Save data and any relevant state information.
* Stop timers and other periodic tasks.
* Stop any running metadata queries.
* Do not initiate any new tasks.
* Pause movie playback (except when playing back over AirPlay).
* Enter into a pause state if your app is a game.
* Throttle back OpenGL ES frame rates.
* Suspend any dispatch queues or operation queues executing non-critical code. (You can continue processing network requests and other time-sensitive background tasks while inactive.)

When your app is moved back to the active state, its **applicationDidBecomeActive**: method should reverse any of the steps taken in the **applicationWillResignActive**: method. Thus, upon reactivation, your app should restart timers, resume dispatch queues, and throttle up OpenGL ES frame rates again.

#### Responding to Temporary Interruptions
![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_interruptions_2x.png)

#### What to Do When Your App Enters the Foreground

![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_enter_foreground_2x.png)

##### Be Prepared to Process Queued Notifications
An app in the suspended state must be ready to handle any queued notifications when it returns to a foreground or background execution state. A suspended app does not execute any code and therefore cannot process notifications related to orientation changes, time changes, preferences changes, and many others that would affect the app’s appearance or state. To make sure these changes are not lost, the system queues many relevant notifications and delivers them to the app as soon as it starts executing code again (either in the foreground or background). To prevent your app from becoming overloaded with notifications when it resumes, the system coalesces events and delivers a single notification (of each relevant type) that reflects the net change since your app was suspended.

![Alt text](./Screen Shot 2015-11-02 at 下午4.23.17.png)

Queued notifications are delivered on your app’s main run loop and are typically delivered before any touch events or other user input. Most apps should be able to handle these events quickly enough that they would not cause any noticeable lag when resumed.

**An app running in the background can still call the setNeedsDisplay or setNeedsDisplayInRect: methods to request an update for its views. However, because the views are not visible, the system coalesces the requests and updates the views only after the app returns to the foreground.**

#### What to Do When Your App Enters the Background

When moving from foreground to background execution, use the applicationDidEnterBackground: method of your app delegate to do the following:
* **Prepare to have your app’s picture taken.** When your applicationDidEnterBackground: method returns, the system takes a picture of your app’s user interface and uses the resulting image for transition animations. If any views in your interface contain sensitive information, you should hide or modify those views before the applicationDidEnterBackground: method returns. If you add new views to your view hierarchy as part of this process, you must force those views to draw themselves, as described in Prepare for the App Snapshot.

* Save any relevant app state information.
* Free up memory as needed. 

Your app delegate’s **applicationDidEnterBackground**: method has **approximately 5 seconds** to finish any tasks and return. In practice, this method should return as quickly as possible. If the method does not return before time runs out, your app is killed and purged from memory. If you still need more time to perform tasks, call the **beginBackgroundTaskWithExpirationHandler:** method to request background execution time and then start any long-running tasks in a secondary thread. Regardless of whether you start any background tasks, the applicationDidEnterBackground: method must still exit within 5 seconds.

![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_bg_life_cycle_2x.png)

##### Prepare for the App Snapshot

Shortly after an app delegate’s applicationDidEnterBackground: method returns, the system takes a snapshot of the app’s windows. Similarly, when an app is woken up to perform background tasks, the system may take a new snapshot to reflect any relevant changes. For example, when an app is woken to process downloaded items, the system takes a new snapshot so that can reflect any changes caused by the incorporation of the items. The system uses these snapshot images in the multitasking UI to show the state of your app.

If you make changes to your views upon entering the background, you can call the **snapshotViewAfterScreenUpdates**: method of your main view to force those changes to be rendered. Calling the setNeedsDisplay method on a view is ineffective for snapshots because the snapshot is taken before the next drawing cycle, thus preventing any changes from being rendered. Calling the snapshotViewAfterScreenUpdates: method with a value of **YES** forces an immediate update to the underlying buffers that the snapshot machinery uses.

#### Reduce Your Memory Footprint
To help reduce your app’s memory footprint, the system automatically purges some data allocated on behalf of your app when your app moves to the background.
* **The system purges the backing store for all Core Animation layers. This effort does not remove your app’s layer objects from memory, nor does it change the current layer properties. It simply prevents the contents of those layers from appearing onscreen, which given that the app is in the background should not happen anyway**
* It removes any system references to cached images.
* It removes strong references to some other system-managed data caches.

#### Handling URL Requests

An app that has its own custom URL scheme must be able to handle URLs passed to it. All URLs are passed to your app delegate, either at launch time or while your app is running or in the background. To handle incoming URLs, your delegate should implement the following methods:

* Use the **application:willFinishLaunchingWithOptions**: and **application:didFinishLaunchingWithOptions**: methods to retrieve information about the URL and decide whether you want to open it. If either method returns NO, your app’s URL handling code is not called.
* Use the **application:openURL:sourceApplication:annotation**: method to open the file.

If your app is not running when a URL request arrives, it is launched and moved to the foreground so that it can open the URL. The implementation of your **application:willFinishLaunchingWithOptions**: or **application:didFinishLaunchingWithOptions**: method should retrieve the URL from its options dictionary and determine whether the app can open it. If it can, return YES and let your ***application:openURL:sourceApplication:annotation***: (or application:handleOpenURL:) method handle the actual opening of the URL. (If you implement both methods, both must return YES before the URL can be opened.) Figure 6-1 shows the modified launch sequence for an app that is asked to open a URL.

![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_open_url_2x.png)

If your app is running but is in the background or suspended when a URL request arrives, it is moved to the foreground to open the URL. Shortly thereafter, the system calls the delegate’s **application:openURL:sourceApplication:annotation**: to check the URL and open it. Figure 6-2 shows the modified process for moving an app to the foreground to open a URL.

![](https://developer.apple.com/library/ios/documentation/iPhone/Conceptual/iPhoneOSProgrammingGuide/Art/app_bg_open_url_2x.png)

#### Displaying a Custom Launch Image When a URL is Opened
Apps that support custom URL schemes can provide a custom launch image for each scheme. When the system launches your app to handle a URL and no relevant snapshot is available, it displays the launch image you specify. To specify a launch image, provide a PNG image whose name uses the following naming conventions:

“basename-url_scheme<other_modifiers>.png”

## [Size Class](https://developer.apple.com/library/ios/recipes/xcode_help-IB_adaptive_sizes/chapters/DeployingSizeClassesonEarlieriOSVersions.html#//apple_ref/doc/uid/TP40014436-CH13-SW1)

To create a view controller that uses size classes, begin by laying out your design abstractly—a height and width size class of any. To design for more specific available areas, choose appropriate size classes. As needed, add or remove views, change the font used to display text, and add, remove, or edit constraints. In this way, you can more easily deploy your app to different devices in various orientations.

These four changes enable you to adapt your interface for a size class by:
* Changing the size or position of views
* Adding or removing views
* Adding or removing constraints
* Changing the font in labels, fields, text views, and buttons

### Changing the Size or Position of a View for a Size Class

There are three ways you can change the size or position of a view for a size class:

* Change the constant for one or more constraints controlling the size or position of the view. For help, see Changing Constraint Constants for a Size Class.
* Disable one or more of the constraints controlling the size or position of the view, and then add new constraints that result in the desired size or position. For help, see Installing and Uninstalling Constraints for a Size Class.
* Disable a view and associated constraints, and then add a new view with constraints. For help, see Installing and Uninstalling Views for a Size Class.

#### Changing Constraint Constants for a Size Class
Changing a constant for a constraint is one to way change the layout of your interface for a specific size class.

#### Installing and Uninstalling Constraints for a Size Class

#### Installing and Uninstalling Views for a Size Class
A runtime object for an uninstalled view is still created. However, the view and any related constraints are not added to the view hierarchy and the view has a superview property of nil. This is different from being hidden. A hidden view is in the view hierarchy along as are any related constraints

#### Changing the font for a size class

#### Deploying an App with Size Classes on Earlier iOS Versions
For apps supporting versions of iOS earlier than iOS 8, most size classes are backward compatible.

Size classes are backward compatible when:

* The app is built using Xcode version 6 or later
* The deployment target of the app is earlier than iOS 8
* Size classes are specified in a storyboard or xib file
* The value of the height component is not compact

##### Compatibility Through Nibs
Backward compatibility for size classes is implemented by generating nibs that are included in the app bundle. These nibs are used when the app is run on versions of iOS earlier than iOS 8. One nib is generated for the iPhone and another for the iPad.

> **Important:** Compatibility occurs at build time, not at run time.

## [UITraitEnvironment](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitEnvironment_Ref/index.html#//apple_ref/doc/uid/TP40014306-CH1-SW5)

The iOS interface environment, which includes such traits as horizontal and vertical size class, display scale, and user interface idiom, is available to apps through the **UITraitEnvironment** protocol. The following interface classes adopt this protocol: **UIScreen, UIWindow, UIViewController, UIPresentationController, and UIView.**

To access the trait environment of an object that adopts this protocol, use the **traitCollection** property. The protocol also provides an overridable method that the system calls when the interface environment changes. Implement this method as part of creating an adaptive iOS app.

> **WWDC 2014:** [Building Adaptive Apps with UIKit](https://developer.apple.com/videos/play/wwdc2014-216/)

### traitCollection
The trait collection for a view controller (an instance of the **UIViewController** class or one of its subclasses) or a view (an instance of the **UIView** class or one of its subclasses). (read-only)

> **IMPORTANT**
Use the **traitCollection** property directly. Do not override it. Do not provide a custom implementation.

### - traitCollectionDidChange:
The system calls this method when the iOS interface environment changes. Implement this method in view controllers and views, according to your app’s needs, to respond to such changes. For example, you might adjust the layout of the subviews of a view controller when an iPhone is rotated from portrait to landscape orientation. The default implementation of this method is empty.

At the **beginning** of your implementation, call **super** to ensure that interface elements higher in the view hierarchy have an opportunity to adjust their layout first. 

在多任务时，显示尺寸的变化并不一定对应的Size Class的变换，so还需要别的技术来补充

## [UIContentContainer](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIContentContainer_Ref/#//apple_ref/occ/intfm/UIContentContainer/willTransitionToTraitCollection:withTransitionCoordinator:)

The methods of the UIContentContainer protocol help you adapt the contents of your view controllers to size and trait changes. All UIViewController and UIPresentationController objects provide default implementations for the methods of this protocol. **When creating your own custom view controller or presentation controller, you can override the default implementations to make adjustments to your content.** 

When overriding the methods of this protocol, **you should generally call super** to give UIKit a chance to perform any default behaviors.

### - viewWillTransitionToSize:withTransitionCoordinator:

UIKit calls this method before changing the size of a presented view controller’s view. You can override this method in your own objects and use it to perform additional tasks related to the size change. For example, a container view controller might use this method to override the traits of its embedded child view controllers. Use the provided coordinator object to animate any changes you make.


### - willTransitionToTraitCollection:withTransitionCoordinator:

**UIKit calls this method before changing the current object’s traits and before calling the traitCollectionDidChange: method of any affected views and view controllers**. Implementors of this method can use it to adapt the interface based on the values in the newCollection parameter. A common use of this method is to make changes to the high-level presentation style when the current size class changes. For example, a container view controller that manages multiple child view controllers might change the number of child view controllers it displays onscreen when the size class changes. A standard view controller might use this method to change the constraints on the views it manages. Use the provided coordinator object to animate any changes you make.

### - sizeForChildContentContainer:withParentContainerSize:
Container view controllers use this method to return the sizes for their child view controllers. UIKit calls the method as part of the default implementation of the viewWillTransitionToSize:withTransitionCoordinator: method for view controllers. It calls the method once for each child view controller embedded in the view controller. If you are implementing a custom container view controller, you should override this method and use it to return the sizes of the contained children.

**View controllers and presentation controllers return the value in parentSize by default.**

### - preferredContentSizeDidChangeForChildContentContainer:

Notifies an interested controller that the preferred content size of one of its children changed.

### - systemLayoutFittingSizeDidChangeForChildContentContainer:
 
Notifies the container that a child view controller was resized using auto layout.

This method is called when a view controller that does not use auto layout has a child view controller that uses auto layout and the child view controller is resized. When the child view controller responds to the **systemLayoutSizeFittingSize**: method, the **systemLayoutFittingSizeDidChangeForChildContentContainer**: method is sent to the parent view controller.

### preferredContentSize
The preferred size for the container’s content. 

## [UITraitCollection](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/index.html#//apple_ref/c/tdef/UIForceTouchCapability)

To make your view controllers and views responsive to changes in the iOS interface environment, override the **traitCollectionDidChange**: method from the trait environment protocol. To customize view controller animations in response to interface environment changes, override the **willTransitionToTraitCollection:withTransitionCoordinator**: method of the **UIContentContainer** protocol.

![](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UITraitCollection_ClassReference/Art/size_classes_2x.png)

### 3D Touch and Trait Collections
Starting in iOS 9, you can use this class to check whether the device on which your app is running supports 3D Touch. Read the value of the **forceTouchCapability** property on the trait collection for any object in your app with a trait environment.

Because a user can turn off 3D Touch in Settings, check the value of the forceTouchCapability property in your implementation of the **traitCollectionDidChange**: method, and adjust your code paths according to the property’s value.


#### + traitCollectionWithTraitsFromCollections:
This method takes an array of one or more trait collections and merges them to create a new trait collection. **If the array contains more than one element, the highest-indexed element that contains a given trait is used for that trait.** 


#### + traitCollectionWithForceTouchCapability:
Creates a trait collection containing only a specified force touch capability trait.

### Trait Information
```
displayScale				Property
horizontalSizeClass			Property
userInterfaceIdiom			Property
verticalSizeClass			Property
forceTouchCapability		Property
```

#### - containsTraitsInCollection:
Returns a Boolean value that indicates whether a trait collection contains all of another trait collection’s values.

#### UIForceTouchCapability
```
typedef NS_ENUM (NSInteger,
   UIForceTouchCapability ) {
   UIForceTouchCapabilityUnknown = 0,
   UIForceTouchCapabilityUnavailable = 1,
   UIForceTouchCapabilityAvailable = 2
};
```

#### UIUserInterfaceSizeClass

```
typedef NS_ENUM (NSInteger, UIUserInterfaceSizeClass {
   UIUserInterfaceSizeClassUnspecified = 0,
   UIUserInterfaceSizeClassCompact     = 1,
   UIUserInterfaceSizeClassRegular     = 2,
};
```

## [UIImageAsset](https://developer.apple.com/library/ios/documentation/UIKit/Reference/UIImageAsset_Ref/index.html#//apple_ref/doc/uid/TP40014440)

A UIImageAsset object is a container for a collection of images that represent multiple ways of describing a single piece of artwork. A common use case for UIImageAsset is the grouping of multiple images of the same item at different display scales.

UIImageAsset objects are not assigned to instances of UIImage rather; UIImage provides an asset when multiple representations of an image are available. Images retrieved from image asset catalogs using the **imageNamed:** or **imageNamed:inBundle:compatibleWithTraitCollection:** methods automatically have a UIImageAsset object that allows access to other images from the catalog.

### Registering an Image
When you register an image with an image asset, you associate a UITraitCollection object with the image. The trait collection must contain the displayScale and userInterfaceIdiom trait properties. If you do not define these traits in the trait collection, the following defaults are assigned:
```
displayScale = 1.0

userInterfaceIdiom = UIUserInterfaceIdiomUnspecified
```
### Retrieving an Image
When you retrieve or unregister an image from an image asset, you do so using the trait collection that was used to register the image. To ensure the correct image is retrieved, the trait collection used must contain the **displayScale** and **userInterfaceIdiom** traits. If these traits are not defined in the trait collection, the following defaults are assigned:
```
displayScale = scale of the current device.

userInterfaceIdiom = the type of interface used on the current device.
```

UIImageView automatically retrieves the correct image when **traitCollectionDidChange**: is called on it.

#### - registerImage:withTraitCollection:
Each image in an image asset must have a unique set of traits. If two images are registered with equivalent trait collections, the second image added to the image asset overwrites the first image.

#### - unregisterImageWithTraitCollection:
Removes the image associated with the trait collection from an image asset.

#### - imageWithTraitCollection:
Returns the image that is registered to an image asset with a specified trait collection.

> If no image is registered that exactly matches the trait collection, the image with the trait collection that best matches the requested trait collection is returned.

## [WWDC15 Session笔记 - iOS 9 多任务分屏要点](http://onevcat.com/2015/06/multitasking/)


