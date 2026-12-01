# mdns

Multicast DNS (mDNS / DNS-SD, RFC 6762 and 6763) for [Clay](https://github.com/mseminatore/clay):
advertise a service on the local network so Bonjour, Avahi and friends can find it, and
optionally find other services yourself. IPv4 only for now.

Nothing runs in the background. Advertising and browsing happen while you call `poll(ms)`,
so your program decides where it waits.

## Advertise

```clay norun
import("mdns")

svc = Mdns Service new("My Web Server", "_http._tcp", 8080)
svc txt = ["path=/", "version=1"]

responder = Mdns Responder new("mybox")     // this host becomes mybox.local
responder add(svc)
responder start                              // returns at once

{ true } whileTrue { responder poll(250) }   // probes, announces, answers queries
// responder stop                            // sends "goodbye" so caches forget you
```

`start` returns immediately. Over the next ~750 ms of `poll` calls it asks the network three
times whether the names are taken (`responder ready` turns true when it's done, or call
`responder awaitReady`, or set `responder onReady = { ... }`). If they are, the host becomes `mybox-2` (or the instance `My Web Server (2)`); read
`responder hostname` / `svc instance` afterwards or set `responder onRename = { |what, old, new| ... }`.

The host's address is detected with `Mdns localAddress`; pass one explicitly if it guesses
wrong: `Mdns Responder new("mybox", "192.168.1.20")`.

## Receive (optional)

```clay norun
import("mdns")

// one-shot: look for 3 seconds
Mdns browse("_http._tcp", 3000) each { |s|
    (s instance + " at " + s addresses first + ":" + s port toString) println
}

Mdns lookup("mybox.local", 2000)             // "192.168.1.20", or nil

// continuous: callbacks as services appear and disappear
b = Mdns Browser new("_http._tcp")
b onFound = { |s| ("up: " + s toString) println }
b onRemoved = { |s| ("down: " + s toString) println }
b start
{ true } whileTrue { b poll(250) }

// passive: see every mDNS packet, send nothing
Mdns listen(5000, { |msg, host, port| msg records each { |r| r toString println } })
```

A `Service` found by a browser has `instance`, `type`, `host`, `port`, `addresses`, `txt`
(and `txtDict`). It appears in `services` once its port and an address are known.

## Examples

Run these in two terminals to see it work end to end:

```sh
clay examples/advertise.clay 60 "Clay Demo" _http._tcp 8080   # advertise for 60 s
clay examples/browse.clay _http._tcp 10                       # watch for 10 s
```

## Notes

- Uses Clay's `Socket udp` on port 5353 with `reuse` on, so it coexists with the system's
  own responder. Multicast uses the default network interface.
- A reply to a "unicast please" question is multicast anyway, which RFC 6762 allows; only
  legacy (non-mDNS) resolvers get a unicast reply.
- Not implemented: IPv6/AAAA when advertising, multiple interfaces, probe tie-breaking when
  two hosts probe the same name at the same instant, NSEC records.
- Tests that use the network send real multicast datagrams on this computer; they are skipped
  where there is no multicast route.

## Develop

```sh
clay tests/test_mdns.clay       # a brick can import itself by name
```

`.github/workflows/test.yml` runs the tests on Linux, macOS and Windows for every push and
pull request on GitHub (it builds Clay from source; pin `CLAY_REF` to a release once you
depend on one). On another Git host, delete it.

## Publish

3. Tag a release: `git tag v0.1.0 && git push --tags`.
4. To let people find it, list it in the
   [clay-registry](https://github.com/mseminatore/clay-registry) with a pull request.
