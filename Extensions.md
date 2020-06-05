If you've created an nREPL client, transport, or middleware, add it here!

## Other nREPL clients

* OCaml: [grenchman](https://github.com/technomancy/grenchman) — far more
  than just an nREPL client, but it contains one
* ObjectiveC: [LVReplClient](https://github.com/sdegutis/LVReplClient)
* Python: [nrepl-python-client](https://github.com/cemerick/nrepl-python-client)

## Transports

* [nrepl-hornetq](https://github.com/pallet/ritz/blob/develop/nrepl-hornetq),
  which routes nREPL messages over [HornetQ](http://www.jboss.org/hornetq/).
* [Drawbridge](http://github.com/nrepl/drawbridge), Ring middleware
  implementing an nREPL HTTP/HTTPS endpoint and an nREPL transport to connect
to such endpoints.
* [concerto](https://github.com/jamii/concerto/), which "adds a broadcast mode
  to nREPL, so that when multiple users are logged into the same nREPL server
they can each see what the others are doing".
* [fastlane](https://github.com/nrepl/fastlane), which adds transit transport
  to nREPL using [transit-clj](https://github.com/cognitect/transit-clj).
  It supports message pack, json and json verbose.

## Middlewares

* ClojureScript support to nREPL session
  * [Piggieback](https://github.com/cemerick/piggieback), which  (though you should probably use
  * [Austin](https://github.com/cemerick/austin), which itself uses Piggieback,
  * [Weasel](https://github.com/tomjakubowski/weasel)
  * [figwheel](https://github.com/bhauman/lein-figwheel)
  * [drawbridge-cljs](https://github.com/hiredman/drawbridge-cljs)
* [drawbridge](https://github.com/cemerick/drawbridge).
* [cider-nrepl](https://github.com/clojure-emacs/cider-nrepl) A collection of nREPL middleware designed to enhance CIDER (and Clojure editors in general).
* [nrepl-client](https://www.npmjs.com/package/nrepl-client)
* [nrepl-refactor](https://github.com/clojure-emacs/refactor-nrepl)
* [nrepl-middleware](https://github.com/pallet/ritz/tree/develop/nrepl-middleware),
  part of [ritz](https://github.com/pallet/ritz) that provides a variety of
nREPL middleware supporting various enhanced REPL operations (including
apropos, javadoc lookup, code completion, and an alternative eval
implementation)
* [nrepl-project](https://github.com/pallet/ritz/tree/develop/nrepl-project),
  part of [ritz](https://github.com/pallet/ritz) that provides "nREPL
middleware for controlling the classpath of a REPL"
* [nrepl-codeq](https://github.com/pallet/ritz/tree/develop/nrepl-codeq), part
  of [ritz](https://github.com/pallet/ritz) that provides "middleware for use
with datomic's codeq"
* [contrib-repl](https://github.com/rplevy/contrib-repl),
  launch a repl with the latest versions of all contrib libraries added as dependencies
* [nrepl-cljs-middleware](https://github.com/hiredman/nrepl-cljs-middleware),
  offering ClojureScript compilation-as-a-middleware-service
* [nrepl-transcript](https://github.com/jonase/nrepl-transcript), saves transcripts of repl interactions.
* [Javert](https://github.com/technomancy/javert) provides a basic object inspector
* [nrepl-rebl](https://github.com/DaveWM/nrepl-rebl) sends eval'd forms to [REBL](http://rebl.cognitect.com/download.html)
* [nREBL](https://github.com/RickMoynihan/nrebl.middleware) sends eval'd forms to [REBL](http://rebl.cognitect.com/download.html)
