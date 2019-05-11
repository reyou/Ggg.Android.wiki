### Performance

Generally, **100 to 200ms is the threshold** at which users perceive a delay or “jank” in an application,
so you should always endeavor to respond to user input within that timeframe.

### Android Support Library Package

It’s good practice to use the Support Library rather than the framework APIs when you want to support devices running earlier platform releases, and where the Support Library offers all the functionality you require.
Accordingly, the examples in this book will target Android 8.1 (API Level 27) and use the support library APIs where available, in preference to the framework, while highlighting specific areas where the Support Library may not be a
suitable alternative.

![](https://i.imgur.com/p6HKe8V.png)

![](https://i.imgur.com/CfPSrVJ.png)

* * * 

**AppCompatActivity** is a variation of the Activity class supplied by the Android Support Library,
which provides backward compatibility. Using AppCompatActivity in preference to the Activity
class is considered best practice.

* * * 

### enabling developer mode

Start by enabling developer mode on your device. Open the phone’s Settings and find and
select System ➪ “About phone.” Scroll to the bottom of the resulting list until “Build number” is visible.

![](https://i.imgur.com/GcdYHND.png)

### Android Software Stack

The Android software stack is a **Linux kernel and a collection of C/C++ libraries exposed through**
**an application framework** that provides services for, and management of, the run time and applications.

![](https://i.imgur.com/2d2NSVM.png)