# libdnf5TomlCorruption

### warning: very strong language ahead. close your eyes.

Have you ever been in a situation where your fucking homelab's `/usr/lib/sysimage/libdnf5/*.toml`s corrupted itself out of nowhere in the middle of open sourcing it and updating all your drivers and packages? Have you ever just wanted to fucking throw DNF out the window for just that moment alone and not know what to do? Oh and every search engine was being very broken and obscure with you looking up this shit? Well have I got news for you!

# Because I ran into exactly that fucking situation, and dear god was I fucking pissed.

```bash
asoji@peridotv3 /s/c/beszel> sudo dnf update -y
[sudo] password for asoji: 
Updating and loading repositories:
 Tailscale stable                                                                                                                                  100% |   1.3 KiB/s |   3.8 KiB |  00m03s
 The friendly interactive shell (Fedora_41)                                                                                                        100% | 587.0   B/s |   1.6 KiB |  00m03s
 RPM Fusion for Fedora 42 - Nonfree - Updates                                                                                                      100% |   1.4 KiB/s |   5.6 KiB |  00m04s
 RPM Fusion for Fedora 42 - Free - Updates                                                                                                         100% | 976.0   B/s |   3.2 KiB |  00m03s
 ROCm 6.3 repository                                                                                                                               100% |   1.1 KiB/s |   3.0 KiB |  00m03s
 nvidia-container-toolkit                                                                                                                          100% |   1.1 KiB/s |   2.9 KiB |  00m03s
 Mullvad VPN                                                                                                                                       100% | 580.0   B/s |   1.5 KiB |  00m03s
 Fedora 42 - x86_64 - Updates                                                                                                                      100% |   4.3 KiB/s |  13.1 KiB |  00m03s
 cuda-fedora41-x86_64                                                                                                                              100% |   1.5 KiB/s |   3.9 KiB |  00m03s
 Docker CE Stable - x86_64                                                                                                                         100% | 862.0   B/s |   2.0 KiB |  00m02s
 Copr repo for asus-linux owned by lukenukem                                                                                                       100% | 691.0   B/s |   1.5 KiB |  00m02s
Loading system state TOML file /usr/lib/sysimage/libdnf5/packages.toml failed (see dnf5-system-state(7)): [error] toml::value::at: key "version" not found
 --> /usr/lib/sysimage/libdnf5/packages.toml
  |
 0 | 
  | -- in this table
asoji@peridotv3 /s/c/beszel [1]> sudo micro /usr/lib/sysimage/libdnf5/packages.toml 
asoji@peridotv3 /s/c/beszel> sudo dnf update -y
Updating and loading repositories:
 Tailscale stable                                                                                                                                  100% |   2.0 KiB/s |   3.8 KiB |  00m02s
 RPM Fusion for Fedora 42 - Nonfree - Updates                                                                                                      100% |   2.2 KiB/s |   5.6 KiB |  00m03s
 RPM Fusion for Fedora 42 - Free - Updates                                                                                                         100% |   1.3 KiB/s |   3.2 KiB |  00m02s
 Mullvad VPN                                                                                                                                       100% | 814.0   B/s |   1.5 KiB |  00m02s
 Fedora 42 - x86_64 - Updates                                                                                                                      100% |   6.3 KiB/s |  13.1 KiB |  00m02s
 cuda-fedora41-x86_64                                                                                                                              100% |   2.1 KiB/s |   3.9 KiB |  00m02s
 Docker CE Stable - x86_64                                                                                                                         100% |   1.1 KiB/s |   2.0 KiB |  00m02s
Loading system state TOML file /usr/lib/sysimage/libdnf5/nevras.toml failed (see dnf5-system-state(7)): [error] toml::value::at: key "version" not found
 --> /usr/lib/sysimage/libdnf5/nevras.toml
  |
 0 | 
  | -- in this table
  ```

```bash
asoji@peridotv3 /s/c/beszel> sudo dnf update
Updating and loading repositories:
 Tailscale stable                                                                                                                                  100% |   2.0 KiB/s |   3.8 KiB |  00m02s
 RPM Fusion for Fedora 42 - Nonfree - Updates                                                                                                      100% |   2.2 KiB/s |   5.6 KiB |  00m03s
 RPM Fusion for Fedora 42 - Free - Updates                                                                                                         100% |   1.3 KiB/s |   3.2 KiB |  00m02s
 Mullvad VPN                                                                                                                                       100% | 817.0   B/s |   1.5 KiB |  00m02s
 Fedora 42 - x86_64 - Updates                                                                                                                      100% |   6.3 KiB/s |  13.1 KiB |  00m02s
 cuda-fedora41-x86_64                                                                                                                              100% |   2.1 KiB/s |   3.9 KiB |  00m02s
 Docker CE Stable - x86_64                                                                                                                         100% |   1.3 KiB/s |   2.0 KiB |  00m02s
Loading system state TOML file /usr/lib/sysimage/libdnf5/system.toml failed (see dnf5-system-state(7)): [error] toml::value::at: key "system" not found
 --> /usr/lib/sysimage/libdnf5/system.toml
   |
 1 | version = "1.0"
   | ^-- at the top-level table

asoji@peridotv3 /s/c/beszel [1]> 
```

You may be entitled to some insanely stupid compensation, if you just follow these steps!

## Okay, so, why does this happen?

From what I can find, this seems to be some weird upstream bug with dnf5, where either if you run out of space or in a middle of a bad transaction, it could just.. flush the files and never complete re-writing the TOMLs. [#2157](https://github.com/rpm-software-management/dnf5/issues/2157), [1609](https://github.com/rpm-software-management/dnf5/issues/1609)

And for some reason, at least at the time of typing this up, there's no repair/regeneration mechanism for it either, [#1610](https://github.com/rpm-software-management/dnf5/issues/1610)

Supposedly writing it more atomically was supposed to save this from happening but clearly it didnt save my ass? [#2289](https://github.com/rpm-software-management/dnf5/pull/2289)

There was this to-do but it seems to have never been completed? [state.cpp](https://github.com/rpm-software-management/dnf5/blob/19972e58263291fc00abd66179c57a7d4a37eaed/libdnf5/system/state.cpp#L676-L678)

In turn, you get what I get above, affecting *every* TOML file in that directory. There goes your `environments.toml`, `groups.toml`, `modules.toml`, `nevras.toml`, `packages.toml` and `system.toml`. Amazing.

## Okay, so, how do I fix this?

Simple, you basically go to every TOML and add the `version = "1.0"` and their respective empty table to it, and it'll regenerate. The only exception to this rule *kinda*, is system.toml where you'll need to provide an `rpmdb_cookie`, but from what me and a friend have found, this could be *any* bullshit value. After all of this, just run `sudo dnf update` again and it'll start correctly writing into the files again and repopulate everything, putting in the correct values. Don't worry, your aren't resetting your packages or anything like that, just basically having the TOML repopulate to correctly track everything again.

This is what I ended up with. Files can be found in this repository as well under /usr/lib/sysimage/libdnf5 folder if you want to copy that instead. 

I do not recommend directly cloning the files as you might run into permissions fuckery, so much as well just `nano`/`vi`/`vim`/`whateveryoureinto` that file and just copy paste the contents.

environments.toml
```toml
version = "1.0"

[environments]
```

groups.toml
```toml
version = "1.0"

[groups]
```

modules.toml
```toml
version = "1.0"

[modules]
```

nevras.toml
```toml
version = "1.0"

[nevras]
```

packages.toml
```toml
version = "1.0"

[packages]
```

system.toml
```toml
version = "1.0"
system = {rpmdb_cookie = "insertrandombullshitvaluehereitllgetreplacedanywayonceyourunsudodnfupdate"}
```

## Closing thoughts

I love Fedora a lot, and I really do love DNF as well, it's one of the best package managers I've ever used on Linux, point blank. But the fact that this can happen, and I have no idea how this could've even happened on my system to begin with, and issues filed stemming from at least a year back have not been fully resolved, nor is there some mechanism in DNF to repair it automatically, or even a command, is kinda fucking mind-boggling to me to be honest. I truly hope that Red Hat and Fedora can get their shit together and fix this ASAP, because this shouldn't be happening to begin with, and there should always be repair mechanisms to fix errors like this. Throwing at me an error over something that a TOML repopulation should've fixed, kinda [rightfully] annoyed me a bit, as I was in between a lot of things, and I thought I genuinely fucked up my system somehow. Searching this stuff on Kagi, Google, and Bing didn't get me anywhere [if anything, the search pages just ended up empty], so I'm a little surprised I found the GitHub issues that I did. I also had to ask 2 friends to give me those TOML files to figure out how to fix it, and they were rightfully sketched out that I even asked. So yeah.. in the tone of 3kliksphilip, `Red Hat, please fix.`

# License

[BSD0](LICENSE).

I don't care, just hope your system or homelab or whatever gets fixed. I'm sorry it happened to you, but I at least hope this helped.