## Introduction

Ever since getting on the App Store, I have been brainstorming how I can prevent LunaSea from getting removed from the App Store. Applications of this nature have a history of being striken down by Apple. If you try searching for a torrent-related application on the App Store for example, you'll find absolutely nothing.

It wasn't until just this last week that I contacted Apple about supporting torrent clients that I got the response that the application will get removed from the App Store as this would violate the App Store Policy. This response is what caused me to rethink this again, and finally make a decision on the direction that LunaSea will be taking in the future, and where all development will be shifted immediately.

I had a few options:
- Keep the application as is, only allowing modules that each store allows
  - This puts an unwanted restriction on the capabilities of LunaSea
- Split LunaSea into different "flavours," keeping the App Store posting clean and hosting an IPA with more features
  - This is against Apple's developer ToS, and I would rather not get my account banned
- The below implementation, which I am ultimately chosing:
    
Now, the plan for LunaSea is to **strip individual module logic out of the application entirely, and instead build a new tool that would run on your host machine**. This tool/server would now act as a middleman, receiving data from your services, manipulating it to meet LunaSea's structure, and then passing it over to you (and vice versa). The language used for the server will be (suprise, suprise): **Dart**.

Now why Dart for the backend? The biggest reason is to try to contain LunaSea to one language. If a user approaches LunaSea in the future and wants to contribute, they would not have to worry that they know Dart /Flutter but do not know C++, Golang, Python, JavaScript, etc.

But there are a lot of positives when it comes to using Dart.
- While Dart is a single-threaded language, the HTTP framework that I will be using, [Aqueduct](https://aqueduct.io/), has support for multithreading via Dart's isolates.
- Using Dart allows for quickly transferring the currently implemented logic without much if any changes required, meaning the initial release of this server-client model should be relatively quick.
- Dart allows for compiling down to native executables for Windows, MacOS, and Linux. This means users would not need to install SDKs or any other software on their machine, just download, configure, and run!
- I really enjoy and am really familiar with Dart’s syntax, which means no slowdowns in releases (if anything, this will allow for a much faster release cycle).

## Pros

- ***This will allow LunaSea to live-on in the App Store***. By abstracting this and claiming it is an "open-source mobile framework for self-hosted applications," it would reduce the risk (or completely eliminate the risk) of Apple removing the app from the App Store. Think how Apple won't remove downloader applications because users use it to download music, movies, etc.
- I could (and will) build a "generic frontend adapter" which would allow for quickly adding basic and core support for applications without having to update the frontend at all.
  - This is how I will ultimately implement torrent logic as well. The torrent applications will not directly show up in the application, but be addable via the "generic" type (but still be fully fleshed out).
- It would allow updates to the logic layer to be stripped out of the App Store, meaning less updates in the App Store and less waiting for approval times.
- There are many types of authentication types out there, from API keys to username combinations, to client certificates, the list goes on... Every time I want to make a general change to the internal HTTP client, I have to worry about how it communicates with (currently) SIX different services, alongside dozens of user-implemented authentication methods. Having one point of entry will hugely improve the experience, as it would allow the frontend to have a fully fleshed out network controller that I can now guarantee works against with the backend endpoint.
- It will allow easier management of multiple instances of applications, like the possibility of truly merging multiple Radarr instances into one, invisible to the client.
- Allowing the mobile application to focus just on the UI allows for the ability to have a much more fleshed out, enjoyable and modern user experience. This would include things like platform-specific styling, smooth and clean animations, etc.

## Cons

- Not all users want to install another program on their machine
  - I understand this, and this was the biggest deterrent for starting on this shift in direction, but it is becoming increasingly risky with each new update
- It would require a user to ensure that the server tool is updated to be compatible with the frontend
  - I plan on including an autoupdate feature, as well as designing both tools to be intercompatable between versions

## Conclusion

> TL;DR: LunaSea will be shifting to a model which includes installing a middleman on your host machine, and stripping (most) module logic from the app itself.

Starting from today, I will be starting the shift to this new model, and LunaSea in the state it is now will no longer be updated. There will be one more update this coming week to fix a few bugs (like the snackbar bug), but it is now classified as deprecated.

I will likely be submitting the new version of LunaSea as a separate listing in the stores, and adding a deprecated flag in the title of both the Play Store and App Store releases for the old application. This will allow users who do not want to use LunaSea's new logic architecture, but it will no longer be getting updates.