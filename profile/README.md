<p align="center">
  <img src="./logo-animated.svg" width="96" height="96" alt="Veilgate">
</p>

<h1 align="center">Veilgate</h1>

<p align="center">
  Post-quantum encryption between the browser and your server, inside the HTTPS you already use.
</p>

<p align="center">
  <a href="https://veilgate-io.github.io/">Website</a> ·
  <a href="https://veilgate-io.github.io/docs/">Docs</a> ·
  <a href="https://github.com/veilgate-io/spec/blob/main/SPEC.md">Specification</a>
</p>

<p align="center">
  <a href="https://github.com/veilgate-io/veilgate-js"><img src="https://img.shields.io/github/stars/veilgate-io/veilgate-js?style=flat&logo=github&label=veilgate-js" alt="veilgate-js stars"></a>
  <a href="https://github.com/veilgate-io/veilgate-go"><img src="https://img.shields.io/github/stars/veilgate-io/veilgate-go?style=flat&logo=github&label=veilgate-go" alt="veilgate-go stars"></a>
  <a href="https://github.com/veilgate-io/veilgate-java"><img src="https://img.shields.io/github/stars/veilgate-io/veilgate-java?style=flat&logo=github&label=veilgate-java" alt="veilgate-java stars"></a>
  <br>
  <a href="https://github.com/orgs/veilgate-io/followers"><img src="https://img.shields.io/github/followers/veilgate-io?style=flat&label=followers" alt="Followers"></a>
  <img src="https://komarev.com/ghpvc/?username=veilgate-io&label=views&style=flat" alt="Profile views">
</p>

<p align="center">
  <img src="./banner.svg" width="840" alt="A request leaves the browser as plaintext, crosses the wire as encrypted records, and reaches your handlers as plaintext again.">
</p>

---

Veilgate adds a second layer of encryption to the requests your front end sends. Each session
starts with a hybrid key exchange (ML-KEM together with X25519 or P-384), and every request and
response then travels as an AES-256-GCM record. An attacker who records the traffic today and
breaks classical key exchange later still cannot read it.

Your handlers do not change. The server library restores each request before it reaches your
routes or controllers, and seals the response on the way back.

## Repositories

| Repository | What it is | Install |
|---|---|---|
| [veilgate-js](https://github.com/veilgate-io/veilgate-js) | Browser and Node client; server middleware for Express, Fastify and node:http; NestJS module | `npm install @veilgate-io/client` |
| [veilgate-java](https://github.com/veilgate-io/veilgate-java) | Spring Cloud Gateway and WebFlux filter; Spring MVC and Servlet filter (Tomcat, Jetty, Undertow) | `io.github.veilgate-io:veilgate-servlet` |
| [veilgate-go](https://github.com/veilgate-io/veilgate-go) | Go library and a standalone proxy to put behind nginx, Apache, Caddy or HAProxy | `ghcr.io/veilgate-io/veilgate-proxy` |
| [spec](https://github.com/veilgate-io/spec) | Wire protocol, test vectors, and interop tests that run the real client against every server | |
| [examples](https://github.com/veilgate-io/examples) | A runnable quickstart: Spring Boot server and a browser page that shows the bytes on the wire | |
| [veilgate-io.github.io](https://github.com/veilgate-io/veilgate-io.github.io) | Website and documentation, in 11 languages | |

## In two files

Client:

```js
import { VeilgateTunnel } from '@veilgate-io/client';

const api = new VeilgateTunnel({ baseUrl: '/pq', getToken: () => token });

const me = await api.get('/api/users/me');
await api.post('/api/payments', { amount: 1200 });
```

Server (Spring Boot; the controllers stay as they are):

```yaml
veilgate:
  token: ${VEILGATE_TOKEN}
  protected-paths:
    - /api/payments/**     # refuse these outside the tunnel
```

Other servers: [Node and Express](https://veilgate-io.github.io/docs/servers/node/),
[NestJS](https://veilgate-io.github.io/docs/servers/nestjs/),
[Spring WebFlux](https://veilgate-io.github.io/docs/servers/webflux/),
[Spring MVC](https://veilgate-io.github.io/docs/servers/servlet/),
[standalone proxy](https://veilgate-io.github.io/docs/servers/proxy/).

## Cipher suites

| Suite | Key exchange | NIST level |
|---|---|---|
| `hybrid-768` (default) | ML-KEM-768 + X25519 | 3 |
| `hybrid-1024` | ML-KEM-1024 + P-384 | 5 |

## License

Everything here is released under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
