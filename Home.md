# Problems with TweenService
TweenService has limitations in its API, particularly in that it does not permit the use of non-instance values or the simultaneous manipulation of multiple instances. Additionally, it lacks built-in functions for manually resetting values, sequences not existing, which can hinder developers' ability to manage animations effectively. 

The architecture of TweenService is fundamentally flawed because it is exclusively designed for instances. This limitation has compelled developers to seek workarounds to address the issues


# Limitations of TweenService
TweenService is a powerful tool for creating animations in Roblox, but it has some significant limitations:

* Non-Instance Values: TweenService only works with instances, which means you cannot animate non-instance values directly.

* Single Instance Manipulation: It does not allow for the simultaneous animation of multiple instances, which can be a constraint for developers working on complex animations.

* Manual Resetting: There are no built-in functions for manually resetting values, making it challenging to manage animations effectively.
* Lack of Sequences: TweenService does not support sequences, which can hinder the ability to create intricate animation flows.

**Due to these limitations, developers often find themselves creating workarounds to achieve their desired animation effects.**

## TweenWave Introduction 
Multiple Instances Support: TweenWave allows you to animate multiple instances simultaneously, making it easier to create complex animations without the need for workarounds.

Update Functionality: Unlike TweenService, TweenWave provides an update function that can be used with non-instance values, allowing for more versatility in your animations.

Declarative API: TweenWave features a declarative API, which focuses on what you want to achieve with your animations rather than how to achieve it. This makes it easier to specify your animation goals.

Reactive API: is opposite of declarative, which is TweenService uses, this includes Keyword Play, Resume, Cancel

Quick Tween API: Spawn Tweens, which played immediately. without having to use Reactive Play


## Installation Guide

```lua
    print("Hello World!")
```
