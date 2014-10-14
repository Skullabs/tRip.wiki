There is two (simple) ways to provide tell _tRip Context_ that a class should be managed and provided by him:
- [automatically](https://github.com/Skullabs/tRip/wiki/Providing-Services:-Automatically-Way), through ```@Singleton``` and ```@Stateless``` annotations
- or [manually](https://github.com/Skullabs/tRip/wiki/Providing-Services:-Manually-Way), through a programmatically API

Keep in mind that the intent of having services is to provide low coupling during the software developement. As we grow the usage of abstractions also grows the stability of code.
