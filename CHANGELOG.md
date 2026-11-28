# next-devtools-mcp

## 0.4.3

### Patch Changes

- [#164](https://github.com/vercel/next-devtools-mcp/pull/164) [`61022ca`](https://github.com/vercel/next-devtools-mcp/commit/61022cae51667aa2dbd3694c08aef2e616089ae9) Thanks [@tlq5l](https://github.com/tlq5l)! - Accept `null` for the optional `port` argument of `nextjs_index` and the optional `args` argument of `nextjs_call`, treating it as omitted.

## 0.4.2

### Patch Changes

- [#171](https://github.com/vercel/next-devtools-mcp/pull/171) [`548df2c`](https://github.com/vercel/next-devtools-mcp/commit/548df2c5a2632cd7ae4839d3d02c1fd1b593e0ee) Thanks [@aurorascharff](https://github.com/aurorascharff)! - Report why `nextjs_index` could not reach an explicit port (for example "Cannot connect to Next.js dev server") instead of "No MCP tools found ... may not be running Next.js 16+", and use `NEXT_DEVTOOLS_HOST` in the URLs of auto-discovered servers.

- [#168](https://github.com/vercel/next-devtools-mcp/pull/168) [`68618cb`](https://github.com/vercel/next-devtools-mcp/commit/68618cb62fc734c25fb8e14a5613e4742d137fa5) Thanks [@aurorascharff](https://github.com/aurorascharff)! - Include the MIT license in the published npm package.

- [#169](https://github.com/vercel/next-devtools-mcp/pull/169) [`d58baee`](https://github.com/vercel/next-devtools-mcp/commit/d58baee2e2f90628846b254c627385bd10b55f28) Thanks [@aurorascharff](https://github.com/aurorascharff)! - Upgrade Zod to 4.6.7 to address GHSA-mrhx-c7xc-m3w5.

## 0.4.1

### Patch Changes

- [#151](https://github.com/vercel/next-devtools-mcp/pull/151) [`9c0744d`](https://github.com/vercel/next-devtools-mcp/commit/9c0744da2ad2c1819eabaeb88dde9ebdcd67ad31) Thanks [@gaojude](https://github.com/gaojude)! - Generate MCP input schemas with the SDK converter so object arguments, required fields, and accepted port types match runtime validation.

- [#156](https://github.com/vercel/next-devtools-mcp/pull/156) [`ec7987b`](https://github.com/vercel/next-devtools-mcp/commit/ec7987b9e1cd3b36ee9dc12b9518e49667f7959d) Thanks [@gaojude](https://github.com/gaojude)! - Propagate MCP cancellation to upstream requests, bound response reads with a deadline, and release unused probe response bodies.

- [#152](https://github.com/vercel/next-devtools-mcp/pull/152) [`57ba793`](https://github.com/vercel/next-devtools-mcp/commit/57ba7930aecbea171a3032fe60bc87ea698c8070) Thanks [@gaojude](https://github.com/gaojude)! - Provide online documentation guidance when the installed Next.js package has no bundled docs, and distinguish this from missing dependencies.

- [#153](https://github.com/vercel/next-devtools-mcp/pull/153) [`6bd996f`](https://github.com/vercel/next-devtools-mcp/commit/6bd996f785df2eb5634984aedb6397f5306844b5) Thanks [@gaojude](https://github.com/gaojude)! - Preserve downstream MCP tool error status in nextjs_call responses and mark connection failures as tool errors.

- [#155](https://github.com/vercel/next-devtools-mcp/pull/155) [`eaa7cc8`](https://github.com/vercel/next-devtools-mcp/commit/eaa7cc8a34af31a304bc44b589427ad3e2454a05) Thanks [@gaojude](https://github.com/gaojude)! - Resolve the installed Next.js package from the project so hoisted dependencies report the correct version and absolute documentation path.

- [#154](https://github.com/vercel/next-devtools-mcp/pull/154) [`7a14fa6`](https://github.com/vercel/next-devtools-mcp/commit/7a14fa65a2992c7a1c4c1da62cb00045d925ef6c) Thanks [@gaojude](https://github.com/gaojude)! - Exclude server candidates whose MCP tool listing fails, including ordinary HTTP catch-all applications.
