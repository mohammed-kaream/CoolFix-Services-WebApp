# Technical Notes

## 1. The biggest Docker problem I faced — and how I solved it

**Problem: the image built successfully, but the container stayed `unhealthy` and both `/health` and the home page returned HTTP 500.**

`docker build` finished without errors and `docker ps` showed the container `Up`, but after the
start period Docker marked it **`(unhealthy)`**. Instead of guessing, I debugged it from inside Docker:

```powershell
docker ps --format "table {{.Names}}\t{{.Status}}"   # -> Up 2 minutes (unhealthy)
curl.exe -s -o NUL -w "%{http_code}" http://localhost:8000/health   # -> 500
docker logs coolfix-standalone 2>&1 | Select-String "local.ERROR"
```

The logs (Laravel writes to `stderr`, so `docker logs` shows them) revealed **two separate bugs**:

1. **`/health` → `Session store not set on request`.**
   I had removed the session middleware from the health route so that Docker's check (every 30 s)
   would not create a new session row each time. But in Laravel 13 the CSRF middleware
   (`PreventRequestForgery`) still runs for GET requests and tries to attach an `XSRF-TOKEN` cookie
   taken from the session — which no longer existed.
   **Fix:** register `/health` in `bootstrap/app.php` (`withRouting(then: ...)`) **outside the `web`
   middleware group**, so it has no session, cookies or CSRF at all — exactly what a health probe needs.

2. **`/index` → `Call to undefined method CoolController::home()`.**
   This bug already existed in the original project: the route pointed to a method that had been moved
   to `MainPageController`. On my local WAMP setup I always opened `/`, so I never noticed it.
   **Fix:** point `/index` to `MainPageController::home`.

After fixing the code, the container was *still* unhealthy — because I had only restarted the old
container. An image is a snapshot of the code at build time, so every code change needs
`docker build` again and a new container (`docker rm` + `docker run`). After rebuilding, the
container became `(healthy)`, `/health` returned `{"status":"ok","database":"ok"}` and `/index` returned 200.

**What I learned:** a container that is *running* is not the same as an application that *works*.
The `HEALTHCHECK` caught a problem that `docker run` alone would have hidden, and a clean, reproducible
environment exposed a bug my local machine was hiding.

**Other things handled in the Docker setup**

- **Database not ready yet:** with Compose, the app waits for MySQL using a `healthcheck` on the `db`
  service plus `depends_on: condition: service_healthy`, and `entrypoint.sh` also retries the
  connection before running migrations.
- **Windows line endings:** a CRLF shell script fails in Linux (`exec ... no such file or directory`),
  so `.gitattributes` forces LF for `*.sh` and the Dockerfile strips `\r` as a safety net.
- **Secrets & size:** `.dockerignore` keeps `.env`, `vendor/`, `node_modules/` and `.git/` out of the
  build context; the multi-stage build leaves Node.js and Composer out of the final image.
- **APP_KEY:** generated on first start and stored in a volume, so no secret is baked into the image.

## 2. The most important Git/GitHub lesson I learned

**Work on a feature branch and merge through a Pull Request — and never commit secrets.**

- My original project history had messages like `new new5`, which tell nobody what changed.
  Writing one small commit per logical step (`chore:`, `docker:`, `docs:`, `fix:`...) makes the
  history readable and lets me revert one change without touching the others.
- Developing the Compose / healthcheck / CI work on the `feature/docker-compose-ci` branch kept
  `main` stable. The Pull Request showed the full diff, triggered the CI build automatically,
  and only got merged after the checks passed.
- `.env` contains real API keys and passwords. Adding it to `.gitignore` *before* the first commit
  is essential — once a secret is pushed to GitHub it must be considered leaked, even if deleted later.

## 3. Deploying to a VPS (Assignment #3): challenges and how I solved them

**1. The recommended provider no longer existed.**
The assignment recommended ClawCloud Run, but `run.claw.cloud` returned `DNS_PROBE_FINISHED_NXDOMAIN`.
After searching, I found that ClawCloud Run stopped new sign-ups in April 2026 and shut down its free tier
on 11 May 2026. The free tiers of the big cloud providers (Oracle, AWS, Google Cloud) all need a funded
payment card for identity verification, and my virtual card had no balance. I deployed on **Killercoda**, a free
Ubuntu 24.04 cloud server with a browser terminal and root access, which was also shared by the instructor
as an alternative.
**Lesson:** always have a plan B for infrastructure; a provider can disappear.

**2. Docker Compose was missing on the server.**
Git 2.43 and Docker 29.1 were already installed, but `docker compose version` failed with
`docker: unknown command: docker compose`. The Docker Engine from Ubuntu's repository does not include the
Compose v2 plugin, so I installed it with `apt-get install -y docker-compose-v2 docker-buildx`.
After that the same command I used locally, `docker compose up -d --build`, worked without any change to the project.

**3. Limited resources and slow internet.**
The server had only 2 GB of RAM, and my own internet connection in Gaza is slow. Building the image
**on the server** instead of uploading a ready image from my laptop meant that only small text commands went
over my connection, while the server downloaded PHP, Node.js and MySQL from its own fast network.
The multi-stage build kept memory use low, and the whole build plus MySQL start took about 6 minutes.

**4. Reaching the app from the internet over HTTPS.**
The playground does not expose ports directly. Its **Traffic / Ports** feature puts an HTTPS reverse proxy in
front of port 8000. Behind a proxy, Laravel could generate `http://` links on an `https://` page, which
browsers block (mixed content). Because the app already trusts proxies (`trustProxies(at: '*')`), Laravel read
the `X-Forwarded-Proto` header and generated correct HTTPS URLs, so the styled pages, login and dashboard all
worked on the production URL.

**5. The server is temporary.**
The free plan keeps a server for 60 minutes, so I prepared all commands in advance and verified everything in one
session: `docker compose ps` (both containers `healthy`), `curl /health` (`"database":"ok"`), and the live
site in the browser. I documented the exact steps in the README so the deployment can be repeated on any
Ubuntu server in about 10 minutes.

**What I learned:** Docker made the deployment almost identical to my local run. The only differences were
server setup (installing Compose) and networking (ports and the proxy), not the application itself.
