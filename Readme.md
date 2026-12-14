# Web Standard IO

> [!WARNING]
> This repository is no longer used or maintained. It has reached End of Life (EOL) and will no longer receive updates.
>
> These libraries were only needed until we could rely on Node's `fetch` implementation. [Remix v2.9.0](https://github.com/remix-run/remix/releases/tag/remix%402.9.0) began using [`undici`](https://github.com/nodejs/undici) (the implementation behind Node's `fetch`) as its fetch polyfill ([#9106](https://github.com/remix-run/remix/pull/9106)), available via `installGlobals({ nativeFetch: true })` ([#9198](https://github.com/remix-run/remix/pull/9198)). See the [`@remix-run/node` v2.9.0 changelog](https://github.com/remix-run/remix/blob/v2/packages/remix-node/CHANGELOG.md#290) for details. The default `installGlobals()` continued to use `@remix-run/web-fetch` through the end of Remix v2.
>
> When we [upstreamed Remix v2 into React Router v7](https://remix.run/blog/react-router-v7), these packages were dropped entirely: [`@react-router/node` v7.0.0](https://github.com/remix-run/react-router/blob/react-router%407.0.0/packages/react-router-node/package.json) no longer depends on `@remix-run/web-fetch`.

Set of libraries that provide standard web IO APIs so they can be imported and used across web and node runtimes without any configurations.
