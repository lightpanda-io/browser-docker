# Changelog

## 1.0.0

- **Breaking:** the entrypoint is now `lightpanda`. Remove `lightpanda` from the start of your command: `docker run lightpanda/browser fetch ...`
- **Breaking:** the image is built from `scratch` instead of `debian:stable-slim`. It has no shell or package manager.
- **Breaking:** `tini` is removed. The browser runs as PID 1 and handles `SIGTERM` and `SIGINT` itself.
- Add static musl images: `latest-musl`, `nightly-musl` and `VERSION-musl`.
- Add `-glibc` tags, the same images as the tags without a suffix.
- Rename `Dockerfile` to `Dockerfile.glibc`.
