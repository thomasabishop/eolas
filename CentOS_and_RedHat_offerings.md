---
tags:
  - devops
  - operating-systems
created: 27/05/2026 11:13
updated: 2026-05-27T11:44
---
> CentOS as a name is being discontinued. It is now known as CentOS stream

CentOS is modelled on Red Hat Enterprise Linux but is upstream of it, containing features that have not yet been released on RHEL. 

Originally CentOS was an exact copy of RHEL but free to use. This was before CentOS Stream. Now it is a less stable version of RHEL because it receives continuous updates but still free. However CentOS Stream is still more stable than Fedora, which sits at the bottom of the stability tree and is the proving ground for features and changes that later make it to Cent and RHEL. 

RHEL is the most stable and has a slower release cycle. 

There are some differences in deployment context and application too. Fedora is really designed as desktop OS for client machines and comes with Gnome by default. Both Cent and RHEL are command-line-only, headless servers. This obviously makes them more lightweight. 

For containers, RedHat has created more minimalist versions of all three OSs. 

_Why would you use it over RHEL?_ 

Assuming cost isn't a factor, why would Google say, use Cent over RHEL. The answer is really to do with delivery. As RHEL releases minor releases in sudden dumps every 6 months - this is a lot to accommodate at once over thousands of servers. 

As CentOS delievers updates in more of a continuous trickle, the updates can be ingested by hyperscale enterprises slowly and continuously. 

Also software and hardware designers need to know if their products work with RHEL but they can't afford to wait for six-month increments. They need to be able to test and iterate more quickly. 

CentOS is also an excellent, free foundation for building platforms on top of (like [Kubernetes](Kubernetes_purpose.md)) which they can legally modify. 