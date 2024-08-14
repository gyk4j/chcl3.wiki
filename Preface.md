# Preface

It is well-known that telemetry collection was designed and incorporated into 
Windows operating system since the release of Windows 8 in 2012 with its tight
integration with online services and user identity management with a Microsoft 
account. Subsequent versions of Windows roll out increasingly comprehensive and 
detailed user and device profiling.

Privacy-conscious users who were still on Windows 7 made a decision not 
to adopt the newer Windows 8 and 10; they tried to delay the switchover. Seeing 
that users were procrastinating and against adopting Windows 8 and 10,
[Microsoft decided to push telemetry collection to Windows 7 users in 2015.][ms-telemetry]
This came as a series of Windows updates. Any Windows 7 users with Windows 
automatic updates turned on would have received and installed telemetry-related 
functionalities without their knowledge or intervention.

This prompted various efforts by users to develop similar scripts to automate
the removals of such Windows updates. This resulted in a cat-and-mouse arm 
race that made Microsoft release yet more updates to reinstall removed telemetry 
collection functions. It finally stopped when Microsoft officially ended 
support for Windows 7 on January 14, 2020.

_CHCl<sub>3</sub>_ is one of the many user scripts that were developed to thwart
Windows telemetry data collection. It was never intended for public 
distribution or use.

## Disclaimer

Honestly speaking, there are other well-tested popular alternatives which I 
highly recommend you to use if you are looking to debloat your Windows device.
Examples are [O&O ShutUp10++][ooshutup10], [Spybot Anti-Beacon][spybot], 
[Tron script][tron] and [Windows10Debloater][win10debloater].

_CHCl<sub>3</sub>_ is simply a personal tool which is chiefly developed for my 
personal use. I make no guarantee on its effectiveness, reliability, stability 
or fitness for use. Consult the [MIT license][mit-license] should you have any 
doubt or query.

[[assets/images/chcl3-services.png|alt=Services]]
[[assets/images/chcl3-ipaddrs.png|alt=IP Addresses]]
[[assets/images/chcl3-dns.png|alt=DNS Names]]
[[assets/images/chcl3-schtasks.png|alt=Scheduled Tasks]]
[[assets/images/chcl3-regkeys.png|alt=Registry Keys]]
[[assets/images/chcl3-files.png|alt=Data Files]]


[ms-telemetry]: https://www.linkedin.com/pulse/microsoft-pushes-win10-telemetry-win78-brian-clark
[ooshutup10]: https://www.oo-software.com/en/shutup10
[spybot]: https://www.safer-networking.org/products/spybot-anti-beacon/
[tron]: https://github.com/bmrf/tron
[win10debloater]: https://github.com/Sycnex/Windows10Debloater
[mit-license]: https://github.com/gyk4j/chcl3?tab=MIT-1-ov-file
