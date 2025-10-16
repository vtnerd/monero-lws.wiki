## Docker
(WIP) Images are hosted at `docker.io/vtnerd` and `ghcr.io/vtnerd`. The latter has better download availability, so use where possible. The "latest" tag always refers to the most recent stable build ready for mass-deployment; use a specific version tag if you want to stick to a version until it is no longer supported. The "beta" tag is a rolling release, where users get early access to features but higher probability of bugs. If no tag is specified, Docker defaults to "latest".

### `monero-lws`
Images with this name contain static binaries for `monero-lws-daemon` and `monero-lws-admin`. Official download paths are `docker pull vtnerd/monero-lws` and `docker pull ghcr.io/vtnerd/monero-lws`.

## Releases
### 0.3 ("latest" tag)
  * Supported while 0.4 rolls out
### 0.4 ("0.4" tag)
  * New features:
    * Remote scanning
      * Dynamically launch remote clients for account scanning
      * Builtin passwords to limit access
      * Does not encrypt by default - combine with SSH
    * Transition to `boost::beast` for HTTP REST (wallet and admin) APIs
      * All endpoints are non-blocking whereas previously some REST endpoints blocked while waiting for `monerod` response
    * Transition to `boost::beast` for all HTTP client calls (webhooks and exchange rates)
      * Webhooks are now non-blocking, which should improve scan performance
    * Optional Git submodule for compiling upstream monero
      * Building from source is streamlined - the Monero project no longer has to be managed
### 0.5 ("beta" tag)
  * Planned Features:
    * Carrot/fcmp++
    * Improved DB writing for performance