![Seneca](http://senecajs.org/files/assets/seneca-logo.png)
> A [Seneca.js][] data storage plugin.

# @seneca/cloudflare-r2-store

[![npm version][npm-badge]][npm-url]
[![Build](https://github.com/senecajs/SenecaCloudflareR2Store/actions/workflows/build.yml/badge.svg)](https://github.com/senecajs/SenecaCloudflareR2Store/actions/workflows/build.yml)

| ![Voxgig](https://www.voxgig.com/res/img/vgt01r.png) | This open source module is sponsored and supported by [Voxgig](https://www.voxgig.com). |
|---|---|

## Description

`@seneca/cloudflare-r2-store` is a [Seneca](http://senecajs.org) plugin that provides an entity data store backed by [Cloudflare R2](https://developers.cloudflare.com/r2/) object storage.

R2 is an S3-compatible object storage service. Each entity is stored as a single object keyed by its canon and id. Because R2 is id-addressed, `list$` always returns `[]` — use [@seneca/cloudflare-d1-store](https://github.com/senecajs/SenecaCloudflareD1Store) if you need field-based queries.

## Install

```sh
npm install seneca@^4 @seneca/entity @seneca/cloudflare-r2-store
```

Needs Seneca 4, `@seneca/entity` 29 and Node.js 24 or later.

## Usage

### Worker binding mode

Pass the `R2Bucket` binding from your Cloudflare Worker directly:

```js
import CloudflareR2Store from '@seneca/cloudflare-r2-store'

seneca
  .use('@seneca/entity')
  .use(CloudflareR2Store, {
    r2: { binding: env.MY_BUCKET },
  })
```

### S3-compatible API mode (Node / CI)

Use R2's S3-compatible API with your R2 access key credentials:

```js
seneca
  .use('@seneca/entity')
  .use(CloudflareR2Store, {
    shared: { Bucket: 'my-bucket' },
    r2: {
      accountId: 'your-account-id',
      accessKeyId: 'your-access-key-id',
      secretAccessKey: 'your-secret-access-key',
    },
  })
```

### Local folder mode (dev / testing)

```js
seneca
  .use('@seneca/entity')
  .use(CloudflareR2Store, {
    local: { active: true, folder: '/tmp/r2-dev' },
  })
```

## Options

| Option | Default | Description |
|---|---|---|
| `prefix` | `'seneca/r2/'` | Key prefix prepended to every object key |
| `suffix` | `'.json'` | Key suffix appended to every object key |
| `folder` | — | If set, overrides prefix/suffix and uses `folder/<id>` as the key |
| `shared` | `{}` | Merged into every S3 command (e.g. `{ Bucket: 'my-bucket' }`) |
| `r2.binding` | — | `R2Bucket` Workers binding (takes priority over S3 client) |
| `r2.accountId` | `''` | Cloudflare account ID (for S3-compatible API) |
| `r2.accessKeyId` | `''` | R2 access key ID |
| `r2.secretAccessKey` | `''` | R2 secret access key |
| `local.active` | `false` | Use local filesystem instead of R2 |
| `local.folder` | `''` | Local folder path when `local.active` is true |
| `s3` | `{}` | Extra options merged into the `S3Client` constructor, such as `endpoint`, `region` and `forcePathStyle` for another S3-compatible server |
| `ent` | `{}` | Per entity canon, the field stored as JSONL (`jsonl`) or as raw bytes (`bin`), e.g. `{ '-/doc/file': { bin: 'data' } }` |
| `generate_id` | returns `undefined` | Function `(ent) => id` for new entities. When it returns `undefined`, the entity plugin generates the id |

## Object key scheme

Keys follow the same convention as `@seneca/s3-store`:

```
<prefix><zone>/<base>/<name>/<id><suffix>
```

For example, `seneca.entity('foo/bar').save$()` with defaults produces:

```
seneca/r2/-/foo/bar/<id>.json
```

If `folder` is set, the key is simply `<folder>/<id><suffix>`.

For JSONL or binary fields, the suffix is omitted and the field content is stored as the raw object body.

## JSONL and binary fields

To store a large array field efficiently as newline-delimited JSON:

```js
// save
await seneca.entity('doc/chunk')
  .data$({ chunks: [{ text: 'a' }, { text: 'b' }] })
  .save$({ jsonl$: 'chunks' })

// load
const ent = await seneca.entity('doc/chunk')
  .load$({ id, jsonl$: 'chunks' })
// ent.chunks === [{ text: 'a' }, { text: 'b' }]
```

To store a raw binary buffer:

```js
await seneca.entity('doc/file')
  .data$({ data: buffer })
  .save$({ bin$: 'data' })

const ent = await seneca.entity('doc/file')
  .load$({ id, bin$: 'data' })
// ent.data === Buffer
```

## Query limitation

`list$` always returns `[]`. R2 is an object store addressed by key — there is no index to query against. Use [@seneca/cloudflare-d1-store](https://github.com/senecajs/SenecaCloudflareD1Store) for structured queries.

## Seneca compatibility

Supports Seneca **4.x**, with `@seneca/entity` 29.x.

## Native driver

```js
const { client } = seneca.export('CloudflareR2Store/native')()
```

Returns the active `StorageClient` instance (S3Client wrapper, R2 binding adapter, or local-folder client).

## Test

The tests run on the Node.js test runner (`node:test`) with
`node:assert/strict`, on Node.js 24 or later (`.nvmrc` selects 24):

```sh
npm install
npm test
```

The tests are TypeScript. `npm test` compiles them with `src/` into
`dist-test/` with `tsc -p test`, runs them and prints a coverage report
of `src/`. Run the tests whose names match a pattern with
`TEST_PATTERN='crud' npm run test-some`.

Tests run against a local folder and a local R2 bucket provided by
[Miniflare](https://miniflare.dev). The S3-compatible API tests need a
local S3 server, such as S3Mock, and are skipped unless
`SENECA_TEST_S3_ENDPOINT` is set:

```sh
SENECA_TEST_S3_ENDPOINT=http://127.0.0.1:19100 npm test
```

## License

Copyright (c) 2024 the Seneca Project Contributors, MIT License.

[Seneca.js]: http://senecajs.org
[npm-badge]: https://img.shields.io/npm/v/@seneca/cloudflare-r2-store.svg
[npm-url]: https://npmjs.com/package/@seneca/cloudflare-r2-store
