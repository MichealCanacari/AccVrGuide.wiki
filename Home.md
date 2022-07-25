# Introduction

As of version 1.8 getting ACC to run in a way that is performant and also visually clear is quite a challenge. Being personally frustrated with the amount of information out there - different methods of optimization, it has become very evident that there is a lot of good info out there and a lot not so good. Unfortunately, due to the limitation of screen capturing tools it can be quite tough to get a judge of what works well and what doesn't without implementing it yourself. 

## Goal

We submit that there is not perfect universal VR setup for ACC - Just like optimizing your car setups in ACC, there are some things that work well, and others that don't; there are for sure "operating windows" of the specifications of your hardware and system. Like building a car setup, your VR setup should be to the needs of the user. Different specs are going to have require different optimizations. Thinks of these options as your baseline "aggressive setup". You start with a benchmark or good foundation and optimize from there.

## Out of Scope

Just like learning how different settings in a car change the behavior of your vehicle, there are lots of different settings and configuration you are going to change in hardware, configurable files, etc. With all of these options, it would be quite a long document to explain them all, and candidly I don't have the expertise to explain the innerworkings of all these settings. But know along the journey of this creation as you get a solid benchmark you like, learning the best ways to optimize for your setup will require time, research and trial + error. 

## Hardware Specs 

All of the options below have been configured with my setup - all of them for my system, work pretty well. Of course, know there are compromises and benefits to each one. I will do my best to summarize these compromises along the way. 

* Ryzen 7 5800X
* GeForce RTX3080 
* 32 GB ram 3200mhz ddr 4
* Headgear G2 reverb V2 
* Windows 10

# Before you get started
## Get you hardware right
Before even touching ACC, downloading any 3rd party tools or messing with in game files. Start with optimizing your PC. This is the foundation that you are going to build everything from. Safely overclock your system, get as fancy as you like - or in my case not so fancy. I downloaded [MSI Afterburner](https://www.msi.com/Landing/afterburner/graphics-cards) and used it's scan tool (following their tutorial). 

I also implemented XMP in my bios so that from a RAM perspective I made sure I was getting the MhZ (32000) that were on my spec. There is a [Linus tech tip video](https://youtu.be/68or8XXIKZY) that is easy to implement. 

## Test as you implement
On each of these steps including overclocking your system, it is important that you consistently test as you go. Trust me when I say, there is nothing more frustrating than blindly implementing everything in this guide, something doesn't work and now you are blindly debugging what is the problem. If you test each step, after implementing and get a fatal error, simply undo your last step and your back on track, or at least have a point in time to understand where the problem is coming from. 

## Plan to back everything up
No matter which of these implementation options you are implementing, first back up your system to recover (always a good idea)- and as you go, if you are touching engine files, config files, etc. Always keep a copy of the orginal - rename it in the folder. Trust me it will come in handy along the way. Especially if you end up trying all of the options. 

# Options for optimizing
There are three different guides here and they all have their pros and cons:
* Least intrusive 

