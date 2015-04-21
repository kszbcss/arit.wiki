Arit is a tool that helps identifying and monitoring common types of class loader leaks in J2EE environments without the need to take a heap dump of the Java process. Instead, Arit is deployed as a simple Web application and is able to generate an online report of the detected leaks.

To learn more about class loader leaks and how Arit works, have a look at the [Getting Started](GettingStarted) page.

Binaries for the latest version of arit can be downloaded from bintray: [ ![Download](https://api.bintray.com/packages/kszbcss/maven/arit/images/download.svg) ](https://bintray.com/kszbcss/maven/arit/_latestVersion)

<!-- &lt;wiki:gadget url="http://www.ohloh.net/p/584028/widgets/project\_basic\_stats.xml" height="220" border="1"/&gt; -- ohloh gadget doesn't work in markdown, and points to old SVN on google code-->

Table of contents:
  * Getting started
    * [[Introduction|GettingStarted]]
    * [[Installing Arit|Installation]]
  * Resource types
    * [[Threads and timers|ThreadsAndTimers]]
    * [[ThreadLocals|ThreadLocal]]
    * [[JUL handlers|JULHandler]]
    * [[JCL LogFactory instances Cached|JCLLogFactory]]
  * [[Real-world use cases|UseCases]]
  * [[Release notes|ReleaseNotes]]