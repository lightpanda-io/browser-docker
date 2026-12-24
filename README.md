# Lightpanda Browser

Official Docker image for [Lightpanda
browser](https://github.io/lightpanda-io/browser).

Lightpanda is the open-source browser made for headless usage:

- Javascript execution
- Support of Web APIs
- Compatible with CDP clients like Playwright, Puppeteer or Chromedp.

Fast web automation for AI agents, LLM training, scraping and testing:

- Ultra-low memory footprint (9x less than Chrome)
- Exceptionally fast execution (11x faster than Chrome)
- Instant startup

## Image variants

| Tags | Base | Command format |
|---|---|---|
| `latest-glibc`, `nightly-glibc`, `VERSION-glibc` | `scratch`, with glibc | `fetch ...` |
| `latest-musl`, `nightly-musl`, `VERSION-musl` | `scratch`, static binary | `fetch ...` |
| `latest`, `nightly`, `VERSION` (deprecated) | Debian | `lightpanda fetch ...` |

### Debian image deprecation

The Debian image is deprecated. The `latest`, `nightly` and `VERSION` tags still
use it, but they will move to the glibc image in a future release.

To migrate, use a `-glibc` or `-musl` tag and remove `lightpanda` from the start
of your command:

```diff
- docker run --rm lightpanda/browser:latest lightpanda fetch --dump html https://lightpanda.io
+ docker run --rm lightpanda/browser:latest-glibc fetch --dump html https://lightpanda.io
```

The glibc and musl images have no shell or package manager. `docker exec ... sh`
and health checks that call `curl` don't work with them.

If you need more time, the `-debian-deprecated` tags (for example
`latest-debian-deprecated`) keep the Debian image after the other tags move.

## Usage

Using docker run.

```
$ docker run -d --name lightpanda -p 127.0.0.1:9222:9222 lightpanda/browser:latest-glibc
```

Using docker compose.

```
services:
    lightpanda:
        image: lightpanda/browser:latest-glibc
        restart: unless-stopped
        ports:
            - '127.0.0.1:9222:9222'
```

### Fetch command

```
$ docker run --rm lightpanda/browser:latest-glibc fetch --dump html https://lightpanda.io
```

### CDP server

```
$ docker run -d --name lightpanda -p 127.0.0.1:9222:9222 lightpanda/browser:latest-glibc serve --host 0.0.0.0 --port 9222 --log_level debug
```

### Program version

```
$ docker run -d --name lightpanda -p 127.0.0.1:9222:9222 lightpanda/browser:latest-glibc version
```

## Environment variables

The image sets `LIGHTPANDA_DISABLE_CORE_DUMP=1` by default to disable core
dumps.

To re-enable core dumps, unset the variable at run time by passing `-e` with
the variable name only (and no value set in your shell):

```
$ docker run -d --name lightpanda -p 127.0.0.1:9222:9222 -e LIGHTPANDA_DISABLE_CORE_DUMP lightpanda/browser:latest-glibc
```
