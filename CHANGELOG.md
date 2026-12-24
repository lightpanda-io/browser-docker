# Changelog

## 1.0.0

- **Deprecated:** the Debian image, used by the `latest`, `nightly` and `VERSION` tags. These tags will move to the glibc image in a future release. Use a `-glibc` or `-musl` tag instead.
- Add glibc images built from `scratch`: `latest-glibc`, `nightly-glibc` and `VERSION-glibc`.
- Add static musl images built from `scratch`: `latest-musl`, `nightly-musl` and `VERSION-musl`.
- The entrypoint of the new images is `lightpanda`. Remove `lightpanda` from the start of your command: `docker run lightpanda/browser:latest-glibc fetch ...`
- The new images have no shell, package manager or `tini`.
- Add `-debian-deprecated` tags, the same images as the tags without a suffix.
- Rename `Dockerfile` to `Dockerfile.debian-deprecated`.
