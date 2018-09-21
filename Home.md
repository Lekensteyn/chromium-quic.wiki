The Chromium git repository is very large. To make it easier to learn about gQUIC, this repo contains the commit history for a subset of directories:
- https://github.com/chromium/chromium/tree/master/net/quic
- https://github.com/chromium/chromium/tree/master/net/tools/quic
- https://github.com/chromium/chromium/tree/master/net/third_party/quic

Note that these directories do not cover all parts of QUIC in Chromium (e.g. it lacks some tests, integration, etc.), but generally it should be sufficient. The upstream software license obviously applies.

Other potentially helpful links:
- Code Search: https://cs.chromium.org/
- Mailing list: https://groups.google.com/a/chromium.org/forum/#!topic/proto-quic

## Update history
| date | master revision | new commits |
| ---- | --------------- | ------- |
| Fri Sep 21 11:13:00 2018 +0000 | [cc89c8a8d425e31ec8907d464c433170ce5fd47e](https://github.com/chromium/chromium/tree/cc89c8a8d425e31ec8907d464c433170ce5fd47e) | 2909 |

## Update Instructions
Initial repo setup (assuming that https://chromium.googlesource.com/chromium/src.git is checked out at `/cr`):
```
mkdir chromium-quic && cd chromium-quic
git init
git -C /cr format-patch --stdout 7a7c8d0cbdef^..origin/master -- net/quic/ net/tools/quic/ net/third_party/quic/ | git am
```

Subsequent updates should modify `7a7c8d0cbdef^` to the commit hash of the previous git master.
```
cd chromium-quic
git -C /cr format-patch --stdout cc89c8a8d425..origin/master -- net/quic/ net/tools/quic/ net/third_party | git am
```
