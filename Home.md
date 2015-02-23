## +++ Applying for Google Summer of Code 2015 +++

![](https://1-ps.googleusercontent.com/sxk/lUi00NOiZZtaYcm5-HDw_Ypz0k/s.google-melange.appspot.com/www.google-melange.com/soc/content/2-1-20150218/images/gsoc/logo/banner-gsoc2015.png.pagespeed.ce.1-XG35qq3RrtSZu6d9nl.png)

The Wiselib project is applying for [Google Summer of Code 2015](https://www.google-melange.com/gsoc/homepage/google/gsoc2015)!

We hope that we will have the support of Google to give talented students the opportunity to solve interesting problems in algorithms and protocols for networked embedded systems, such as wireless sensor nodes, or smartphones. Projects around the Wiselib involve working with embedded devices, solving diverse challenges w.r.t. communication protocols and standards, embedded platforms, and embedded applications. Depending on the problem at hand this includes programming on PCs, testbeds of sensor nodes, and Android or iOS smartphones.
We are looking forward to get to know students that want to work on the Wiselib
during GSoC, if you are interested be sure to check out our [Wiselib GSoC Page](http://www.wiselib.org/gsoc) for project ideas and further information and visit our freenode IRC channel **#wiselib**!

## What is the Wiselib?

The Wiselib is an algorithms library for networked embedded devices. It contains various algorithm classes (for instance, localization or routing) that can be compiled for several platforms such as iSense or Contiki, or the sensor network simulator [Shawn](http://shawn.sf.net). It is completely written in C++, and uses templates in the same way as [Boost](http://www.boost.org) and [CGAL](http://www.cgal.org). This makes it possible to write generic and platform independent code that is very efficiently compiled for the various platforms.

We provide easy-to-use interfaces to the OS, which simplifies the development process and decreases the need for dealing with low-level functionality of specific hardware platforms. Algorithms can even be run in a simulation environment first (for debugging purposes, for example), and then compiled for real hardware platforms without changing a single line of algorithm code.

Algorithms can be directly integrated in your application. For example, when developing an application for iSense that collects sensor data values, a Wiselib routing algorithm can be used to route the data to a sink. Another scenario are pure Wiselib applications: We provide an own `application_main` that is called by Wiselib code, and you can integrate algorithm implementations there. The advantage is that these applications can be compiled for any supported platform, without changing a single line of code (instead, just makefile targets).

## Wiselib Download & Support

* **Anonymous github Access:**

  - ``git://github.com/ibr-alg/wiselib.git``

* **Download zipped archive: (probably outdated - use the git!)**

  - [Wiselib Source (tgz)](http://www.ibr.cs.tu-bs.de/users/tbaum/wiselib/wiselib.tgz>) - *2011-07-20*
  - [Wiselib Source (zip)](http://www.ibr.cs.tu-bs.de/users/tbaum/wiselib/wiselib.zip>) - *2011-07-20*

* **Mailinglist Subscription:**

  - Write an empty mail to ``wiselib-subscribe@wiselib.org``, and confirm as described in the received mail.
  - If sth doesn't work properly, or you have any not-public questions just write a mail to ``info@wiselib.org``

* Virtual Machine (contains compilers for all supported systems - Ubuntu, 6.5GB, ~2GB packed)

  - [Machine contents](https://docs.google.com/spreadsheet/pub?hl=en_US&hl=en_US&key=0AhLyHruAqG0ndDlBcHdEd3Y4SW9XRE9FU3NsNEhRelE&single=true&gid=2&output=html)
  - VM v1.1 [.zip](http://www.ibr.cs.tu-bs.de/alg/wisebed/wisebed.zip) (zip archive), alternatively as [rar file](http://www.ibr.cs.tu-bs.de/alg/wisebed/wisebed.rar).

* Anonymous SVN Access (**outdated!**):

  - ``https://svn.itm.uni-luebeck.de/wisebed/wiselib/trunk/``
  - ``https://svn.itm.uni-luebeck.de/wisebed/wiselib/tags/2011-07-19-github`` (*tag made directly before moving to github*)


## Wiselib Papers and Presentations

### Wiselib Design

* Wiselib: A Generic Algorithm Library for Heterogeneous Sensor Networks (EWSN2010) [paper](http://arxiv.org/abs/1101.3067), [slides](http://www.ibr.cs.tu-bs.de/users/tbaum/paper/2010-02-ewsn-wiselib.ppt).

### Algorithm Implementations in Wiselib

* Topology control algorithms in WISELIB (ICSE2010) [paper](http://portal.acm.org/citation.cfm?id=1809111.1809118),
* A Protocol for Self-Synchronized Duty-Cycling in Sensor Networks: Generic Implementation in Wiselib (MSN10) [paper](http://arxiv.org/abs/1010.4385),
* Distributed Game-Theoretic Vertex Coloring (OPODIS'10) [paper](http://www.springerlink.com/index/4062434442L7360R.pdf),
* Bridging the Gap between Simulated Sensor Nodes and the Real World (REALWSN10) [paper](http://www.springerlink.com/content/v475321590823640/).

### Wiselib as Development Framework for Experimentation

* Distributed algorithm engineering for networks of tiny artifacts (Computer Science Review) [paper](http://www.sciencedirect.com/science/journal/15740137),
* Distributed Self-organized Societies of Tiny Artefacts [book](http://www.lulu.com/shop/ioannis-chatzigiannakis-and-paul-spirakis/distributed-self-organized-societies-of-tiny-artefacts%3A/ebook/product-17351459.html).


## Wiselib Development

### Introduction

* [[Basic Design Components|Basic-Design-Components]]
* [[C++ Usage: *Dos and Dont's* within the Wiselib|Cpp-Usage]]

### First Steps

* **Important:** [[Copy std_config*.h to config*.h|Config-Files]]
* [[Supported Platforms]]
* [[Compiler Setup]]
* [[Coding Guidelines]]
* [[Implemented algorithms, protocols|Implemented-algorithms,-protocols]]
* [[Basic Rules for Algorithm Development]]
* Wiselib Application Development - Examples of how to integrate an algorithm in an application

  - [[Generic Wiselib Application]] (How to write an application that can be compiled for different platforms)

    + [[iSense: Prepare Generic Wiselib Application|Generic-Wiselib-Application-iSense]]
    + [[Shawn: Prepare Generic Wiselib Application|Generic-Wiselib-Application-Shawn]]
    + [[Contiki: Prepare Generic Wiselib Application|Generic-Wiselib-Application-Contiki]]
    + [[TinyOs: Prepare Generic Wiselib Application|Generic-Wiselib-Application-TinyOs]]

  - [[iSense Wiselib Application|Direct-Integration-iSense-Application]] (Direct integration in iSense applications)
  - [[Shawn Wiselib Application|Direct-Integration-Shawn-Application]] (Direct integration in Shawn processor)

### Services

* [Wiselib Online Editing Service](http://wisebender.cti.gr/)

### Tutorials

* [Wiselib Einführung - German Wiselib Introduction Slides](http://www.wiselib.org/va.pdf)
* [[Wiselib School - Slides and Source Code|Tutorials-Wiselib-School]]
* [[Programming Hints]]
* [[All-in-one - Wiselib and Shawn installation and integration]]
* [[Updating Wiselib / iSense]]

### Advanced Topics

* [[Callbacks|Advanced-Topics-Callbacks]]
* [[Message Delivery in Heterogeneous Networks|Advanced-Topics-Message-Delivery]]


## Wiselib Design

### Concepts and Models

Wiselib Design (concepts and models) is documented as Doxygen documentation. Follow the link for details:

* [Wiselib Design](http://www.ibr.cs.tu-bs.de/users/tbaum/wiselib/doxygen/testing/html/index.html) (Doxygen generated Documentation)
* [Backup Wiselib Concepts](http://www.wiselib.org/wiki/design/backup) (old Wiki-based documentation)

### Message ID Allocation

* [[Reserved Message IDs]]


## Background Information

* [[General C++ Issues|Background-General-Cpp]]
* [[C++-Compiler for Embedded Systems|Background-Cpp-Compiler]] (and their restrictions)
* [[Sensor Node Hardware|Background-Sensor-Node-Hardware]]
* [[Sensor Node OSs|Background-Sensor-Node-OSs]] (Information about Contiki, TinyOS, iSense OS, ...)
* [[Delegates|Background-Delegates]] (concept for callback realization without virtual member functions)


## GSoC results

* [[OpenWrt Port + Zeroconf Neighborhood]]
* [[Android Port + Zeroconf Neighborhood]]
* [[Arduino Port + Zeroconf Neighborhood]]
* [[Documentation and tutorial for the IPv6 support|IPv6-support-for-the-Wiselib]]