Welcome to the [mly wiki](/viant/mly/wiki)!

# Active Development Branches

## TensorFlow 2.17.0

- [`main`](https://github.com/viant/mly) and symbolically `v1.0.x` - contains latest. Updates `libtensorflow` requirement to `2.17.0`.

## Tensorflow 2.4.2

- [`dev`](https://github.com/viant/mly/tree/dev) - Active development branch.
- [`v0.19.x`](https://github.com/viant/mly/tree/v0.19.x) - Non-`string` Auxiliary types work as intended.

# Deprecated branches (or archived as tags)

- [`v0.18.x`](https://github.com/viant/mly/tree/v0.18.x) - Breaking Changes. Add `singleflight` usage on Aerospike put operations.
    - `shared/datastore/client.Service.Client` is no longer a `struct *github.com/aerospike/aerospike-client-go.Client` but is now `interface shared/datastore/client.Aero`. This removes a lot of methods that are bound to `github.com/aerospike/aerospike-client-go.Client`.
- [`v0.17.x`](https://github.com/viant/mly/tree/v0.17.x) - Adds `recover()` options to `v0.16.x`.
- [`v0.16.x`](https://github.com/viant/mly/tree/v0.16.x) - Adds Aerospike `ClientPolicy` options `v0.15.x`.
- [`v0.15.x`](https://github.com/viant/mly/tree/v0.15.x) - Adds Aerospike pooling `shared/client.Option` to `v0.14.x`.
- [`v0.14.x`](https://github.com/viant/mly/tree/v0.14.x) - Adds TLS details to configuration to `v0.13.x`.
- [`v0.13.x`](https://github.com/viant/mly/tree/v0.13.x) - Adds server-side timeout based batching to `v0.12.x`.
- [`v0.12.x`](https://github.com/viant/mly/tree/v0.12.x) - Adds `EnableCPUProf` and `AllowedSubnet` to configuration to `v0.11.x`.
