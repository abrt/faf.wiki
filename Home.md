FAF is a python application for tracking software problems. It is designed to handle problems from several operating systems and all of their components (unlike [Mozilla Socorro](https://wiki.mozilla.org/Socorro), which is designed to handle problems from a small amount of applications running on several operating systems). FAF helps problem debugging: identifying problems that only happen on a specific CPU architecture, on a specific operating system, or in a specific version of the software; as well as prioritizing work: count the most often encountered problems and problems that started happening some time ago, but have not been fixed yet.

FAF handles reports in [uReport](https://github.com/abrt/faf/wiki/uReport) format - a small JSON object describing the problem. This gives FAF the possibility to be pluginable in several ways - operating systems, problem types, software repositories etc. We are trying to keep the plugin API as straightforward as possible, to make the implementing of a new plugin simple and to encourage 3rd parties to write their own plugins.

### Get Started 

- [Install FAF](https://github.com/abrt/faf/wiki/Installation-Guide)
- [Report a bug](https://github.com/abrt/faf/issues/new)

### Development

- [Design](https://github.com/abrt/faf/wiki/Design)
- [Roadmap](https://github.com/abrt/faf/wiki/Roadmap)
- [HTTP API](https://github.com/abrt/faf/wiki/HTTP-API)
- [Send Patches](https://github.com/abrt/faf/wiki/Sending-Patches)
- [Join our mailing list](https://lists.fedorahosted.org/mailman/listinfo/crash-catcher) <<crash-catcher@lists.fedorahosted.org>>

### Authors

- Michal Toman <<mtoman@redhat.com>>
- Richard Marko <<rmarko@redhat.com>>
- Miroslav Lichvar <<mlichvar@redhat.com>>
- Jakub Filak <<jfilak@redhat.com>>
- Martin Milata <<mmilata@redhat.com>>
- Karel Klic
- Matej Grabovsky <<mgrabovs@redhat.com>>