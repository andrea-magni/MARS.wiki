### Since the fork from MARS-library (Jan 2016)
- fixed binary streaming
- several fixes for bugs and memory leaks
- integration of (part of) JWT method (http://jwt.io/) against Indy's (cookie based) session management
- enhanced support for HTTP custom headers
- refactoring (from Java-like to more Delphi-like approach)
- added some utilities (i.e. Parameters support) and shortcuts
- added Engine registry
- restructured Source folder (unique folder now)

### Since August 2016
- heavy refactoring of invocation mechanism
- added MessageBodyReader mechanism
- metadata support and emission

### Since September 2016
- bugfixing
- added integration with [DelphiRazor project](https://github.com/marcocantu/DelphiRazor)
- support for JWT token expiration
- improved error handling on client side
- added multiple parallel request execution (client side)
- added cookie support (JWT tokens can now be stored in cookies)
- added Gallery demo
- package re-structured to better support Delphi editions (Enterprise / Professional / ...) [still WIP]