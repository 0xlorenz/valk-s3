# valk-s3

An S3 client for [Valk](https://valk-lang.dev): AWS S3 and S3-compatible services such as
MinIO, Cloudflare R2, DigitalOcean Spaces, Backblaze B2, Tigris and RustFS. Uploads, downloads,
parallel ranged downloads, streaming readers and writers, automatic and explicit multipart
uploads, >5 GiB server-side copies, listings, versioning, object/bucket tagging, bucket CORS
and lifecycle, SSE (`AES256`, `aws:kms`, SSE-C), presigned URLs, presigned POST policies, and
`aws-chunked` streaming signatures, signed with AWS Signature Version 4.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-s3
```

## Example

```rust
use s3

let client = s3.Client.new(s3.Config {
    region: "eu-west-1"
    access_key: "AKIA..."
    secret_key: "..."
}) ! panic(E.message)

client.put_object("my-bucket", "notes/hello.txt", "Hello world", s3.PutOptions {
    content_type: "text/plain"
    metadata: .{ "author" => "ada" }
}) ! panic(E.message)

let text = client.get_object("my-bucket", "notes/hello.txt") ! panic(E.message)

let info = client.head_object("my-bucket", "notes/hello.txt") ! panic(E.message)
println("%{info.size} bytes, %{info.content_type}")

client.delete_object("my-bucket", "notes/hello.txt") ! panic(E.message)
```

## Services & Configuration

`Config` has the endpoint, region and credentials. Without an `endpoint` it talks to AWS in
`region`. Most other services need `path_style`, which puts the bucket in the path instead of in
the host name:

```rust
// MinIO
s3.Config { endpoint: "http://127.0.0.1:9000", path_style: true, access_key: "minioadmin", secret_key: "minioadmin" }
// Cloudflare R2
s3.Config { endpoint: "https://<account-id>.r2.cloudflarestorage.com", region: "auto", access_key: key, secret_key: secret }
// DigitalOcean Spaces
s3.Config { endpoint: "https://ams3.digitaloceanspaces.com", region: "ams3", access_key: key, secret_key: secret }
// Backblaze B2
s3.Config { endpoint: "https://s3.us-west-004.backblazeb2.com", region: "us-west-004", access_key: key, secret_key: secret }
```

`s3.Config.from_env()` reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`,
`AWS_REGION` (or `AWS_DEFAULT_REGION`), `AWS_ENDPOINT_URL_S3` (or `AWS_ENDPOINT_URL`),
`AWS_CA_BUNDLE` and `AWS_S3_USE_PATH_STYLE`. Without keys, requests go out unsigned, which
public buckets accept.

Long-running services using temporary STS/IAM credentials can rotate credentials manually or
automatically via a `CredentialsProvider`:

```rust
// Manual rotation in place without dropping the connection pool
client.set_credentials(new_access_key, new_secret_key, new_session_token) ! panic(E.message)

// Or implement s3.CredentialsProvider on Config.credentials_provider:
// Client caches Credentials until `expires_at - credentials_refresh_margin_seconds` (default 60s)
// and refreshes automatically before signing. Call client.refresh_credentials() to force a refresh.
```

Other settings: `timeout_ms` (per-I/O timeout), `total_timeout_ms` (optional overall deadline
per attempt), `retries` (retries broken connections, timeouts, and HTTP 408, 429, 500, 502,
503 and 504 with jittered exponential backoff and numeric or HTTP-date `Retry-After` support),
`verify_tls`, `ca_file`, and the multipart / parallel-download settings below.

## Simple & High-Performance APIs

`valk-s3` provides both simple one-call APIs and safe, high-performance buffer-reusing and
streaming APIs:

| Task | Simple API | High-performance / streaming API |
| --- | --- | --- |
| Upload from memory | `put_object(bucket, key, String)` | `put_bytes(bucket, key, local &[u8])` (zero-copy `String` slicing on multipart) |
| Streaming upload | `put_file` / `put_stream(reader)` | `open_writer` (`MultipartWriter`: push-based `io.Writer` + `io.Closer`) |
| Download to memory | `get_object(bucket, key)` | `get_object_in(bucket, key, buf: ByteBuffer)` (reuses buffer capacity) |
| Streaming download | `get_file` / `get_object_into(writer)` | `open_reader` (`ObjectReader`: pull-based `io.Reader` + `io.Seeker` + `io.Closer`) |
| Large downloads | Single stream (`download_concurrency: 1`) | Parallel ranged GETs (`download_concurrency > 1`, `If-Match` ETag-verified) |
| Listing | `list_objects` / `list_all` | `each_object(bucket, local fn)` / `objects` (`ObjectIterator`) |
| Multipart control | Automatic above `multipart_threshold` | `create_multipart_upload`, `upload_part`, `upload_part_copy`, `complete_multipart_upload`, `abort_multipart_upload`, `list_multipart_uploads`, `list_parts` |
| Signing & encoding | `Signer.sign` / `presign` / `uri_encode` / `amz_date` / `sha256_hex` | `sign_into` / `presign_into` / `ChunkSigner` / `uri_encode_into` / `uri_encode_in` / `amz_date_in` / `sha256_hex_in` / `canonical_query_into` |

## Uploads

```rust
client.put_object(bucket, key, text, options)       // a String (zero-copy part slicing on multipart)
client.put_bytes(bucket, key, bytes, options)       // any local &[u8] (ByteBuffer, [u8], String)
client.put_file(bucket, key, "video.mp4", options)  // content type guessed from extension
client.put_stream(bucket, key, reader, options)     // any io.Reader; size need not be known

// Push-based streaming upload (io.Writer / io.Closer)
let writer = client.open_writer(bucket, "archive.tar") ! panic(E.message)
defer writer.abort() _
writer.write(chunk1) ! panic("write failed")
writer.write(chunk2) ! panic("write failed")
let etag = writer.finish() ! panic(E.message)
```

`PutOptions` sets `content_type`, `cache_control`, `content_disposition`, `content_encoding`,
`storage_class`, server-side encryption (`sse: s3.ServerSideEncryption.aes256` / `.kms`,
`sse_kms_key_id`, or 32-byte `sse_customer_key` for SSE-C), inline `tagging` (`x-amz-tagging`),
user `metadata` (`x-amz-meta-*`), extra `headers`, conditional writes (`if_match`,
`if_none_match` such as `"*"` for atomic create), `content_md5: true`, and AWS S3 flexible
checksums (`checksum: s3.ChecksumAlgorithm.crc32` / `.crc32c` / `.sha1` / `.sha256`).

Anything larger than `multipart_threshold` (16 MiB) goes up as a multipart upload in parts of
`part_size` (8 MiB), `upload_concurrency` (4) parts at a time. Failed multipart uploads are
aborted automatically so no orphaned parts are left behind. For resumable or externally
orchestrated uploads, use `create_multipart_upload`, `upload_part`, `upload_part_copy`,
`list_parts`, `list_multipart_uploads`, `complete_multipart_upload` and `abort_multipart_upload`.

## Copies

```rust
// <= 5 GiB (automatically falls back to multipart copy if the server reports EntityTooLarge)
client.copy_object(from_bucket, from_key, bucket, key)

// Fine-grained copy: preserve or replace metadata, copy a specific source version, SSE, conditional headers
client.copy_object_with(from_bucket, from_key, bucket, key, s3.CopyOptions {
    metadata_directive: s3.MetadataDirective.copy
    source_version_id: vid
    storage_class: "STANDARD_IA"
    sse: s3.ServerSideEncryption.aes256
})

// Explicit concurrent multipart copy (> 5 GiB, ETag-pinned via If-Match)
client.copy_object_multipart(from_bucket, from_key, bucket, key)
```

## Downloads

```rust
let data = client.get_object(bucket, key)                 // into a String
let info = client.get_file(bucket, key, "out.bin")        // atomic temp-file + rename
let info = client.get_object_into(bucket, key, writer)    // stream to any io.Writer
let part = client.get_object(bucket, key, s3.GetOptions { offset: 100, length: 50 })

// Buffer-reusing download: reuses buf's allocation across calls
let buf = ByteBuffer.new(1024 * 1024)
let info = client.get_object_in(bucket, key, buf) ! panic(E.message)

// Pull-based random-access streaming reader (io.Reader, io.Seeker, io.Closer)
let reader = client.open_reader(bucket, key) ! panic(E.message)
defer reader.close() _
```

`get_file` writes to a sibling temporary file and atomically renames it into place on success,
so an existing local file is never truncated or deleted if the download fails. Set
`Config.download_concurrency > 1` (with `download_part_size` and `download_threshold`) to enable
parallel ranged GETs verified by `If-Match` against the object's ETag.

`GetOptions` supports byte ranges (`offset`, `length`), conditional reads (`if_match`,
`if_none_match`, `if_modified_since`, `if_unmodified_since`), `version_id`, `checksum_mode`
(`x-amz-checksum-mode: ENABLED`), `sse_customer_key` (SSE-C), and custom `headers`.
`head_object` returns `ObjectInfo` (`size`, `total_size`, `etag`, `content_type`,
`last_modified`, `version_id`, `cache_control`, `content_disposition`, `content_encoding`,
`sse`, `sse_kms_key_id`, `checksum_crc32`, `checksum_crc32c`, `checksum_sha1`,
`checksum_sha256`, `metadata`) without downloading the body, and `object_exists` checks existence.

## Listing, Versioning & Tagging

`list_objects` returns one page of up to 1000 keys (using `encoding-type=url` for safe
round-tripping of special characters), `list_all` fetches every page, `each_object` streams
with a zero-allocation `local fn` callback, and `objects` / `objects_with` stream one page at a
time via `ObjectIterator`:

```rust
client.each_object("my-bucket", fn(obj: s3.ObjectInfo) bool {
    println(obj.key)
    return true // return false to stop early
}, s3.ListOptions { prefix: "logs/" }) ! panic(E.message)

let iter = client.objects_with("my-bucket", s3.ListOptions { prefix: "logs/", start_after: "logs/2026-01" })
while true {
    let obj = iter.next() ! panic(E.message)
    if !isset(obj) : break
    println(obj.key)
}
```

Object versioning and tagging:
- `get_bucket_versioning`, `put_bucket_versioning`, `list_object_versions`,
  `list_all_versions`, `each_object_version`, `delete_object(bucket, key, version_id)`,
  `delete_object_versions(bucket, ids)`
- `get_object_tagging`, `put_object_tagging`, `delete_object_tagging`

## Deleting

`delete_object` deletes one key (or version). `delete_objects(bucket, keys)` and
`delete_object_versions(bucket, objects)` delete up to 1000 entries per request with
`Content-MD5` and return a `DeleteFailure` for each entry the server refused.

## Presigned URLs, Presigned POST & Streaming Signatures

```rust
let download = client.presign_get("my-bucket", "report.pdf", 3600)
let upload = client.presign_put("my-bucket", "uploads/photo.jpg")
let head = client.presign_head("my-bucket", "report.pdf", 600) ! panic(E.message)
let del = client.presign_delete("my-bucket", "temp.bin", 600) ! panic(E.message)

// Validated presign with query overrides and signed headers
let custom = client.presign_url("PUT", "my-bucket", "data.json", s3.PresignOptions {
    expires_seconds: 900
    content_type: "application/json"
    headers: .{ "x-amz-meta-owner" => "ada" }
}) ! panic(E.message)

// Presigned POST policy for direct browser multipart/form-data uploads
let post = client.presign_post("my-bucket", "uploads/", s3.PresignPostOptions {
    expires_seconds: 900
    key_starts_with: true
    content_type_starts_with: "image/"
    min_content_length: 1
    max_content_length: 10 * 1024 * 1024
}) ! panic(E.message)
// POST multipart/form-data to post.url with post.fields before the `file` field
```

Anyone with a presigned URL or POST policy can perform that request until it expires (between
1 second and 7 days). `s3.Signer` signs custom requests (`sign`, `sign_into`, `presign`,
`presign_into`, `presign_post`, `sign_post_policy`) and `aws-chunked` streaming uploads
(`chunk_signer` returning a reusable `s3.ChunkSigner`).

## Buckets

- Lifecycle & discovery: `create_bucket`, `delete_bucket`, `bucket_exists`, `head_bucket`,
  `list_buckets`, `list_buckets_info`
- Configuration: `get_bucket_versioning`, `put_bucket_versioning`, `get_bucket_cors`,
  `put_bucket_cors`, `delete_bucket_cors`, `get_bucket_lifecycle`, `put_bucket_lifecycle`,
  `delete_bucket_lifecycle`, `get_bucket_tagging`, `put_bucket_tagging`, `delete_bucket_tagging`

## Errors

Every method throws `s3.Error` (a tagged union), with getters `s3_code` (such as `NoSuchKey`),
`status`, `request_id` and `message`, and `to_string()` conversion to `String`:

| variant | when |
| --- | --- |
| `not_found` | the bucket or the object does not exist |
| `access_denied` | the credentials are wrong or not allowed to do this |
| `response` | any other error answer of the server; see `s3_code` |
| `connection` | the server could not be reached, or the connection broke |
| `timeout` | the server did not answer in time |
| `io` | reading the local file or stream, or writing the output, failed |
| `invalid` | an argument or a setting cannot be used |
| `protocol` | the server sent an answer that cannot be read |

## Development

`make server` starts MinIO in docker on port 9100 (`make server-down` removes it), `make test`
runs the full suite against it, and `make test-unit` runs the offline signing, unit and
scripted tests without Docker. `make example` runs the example against the same server,
`make lint` checks the sources with `--deny-warnings`, `make bench` runs throughput benchmarks,
and `make docs` regenerates `docs/api.md` and `docs/api-full.md`. Override the compiler with
`make vc=/path/to/valk test`.

## Not supported

ACL and bucket policy calls, and built-in `~/.aws` config/IMDS credential file parsers (use
`Config.credentials_provider` to plug in custom credential sources).

## License

[MIT](LICENSE).
