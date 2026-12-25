# valk-s3

Pure-[Valk](https://valk-lang.dev) client for AWS S3 and S3-compatible object storage — streaming uploads, parallel downloads, multipart transfers, presigned URLs, and SigV4 signing.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-s3
```

## Quick start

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

// Presigned download URL valid for 1 hour
let url = client.presign_get("my-bucket", "notes/hello.txt", 3600)

client.delete_object("my-bucket", "notes/hello.txt") ! panic(E.message)
```

Stream uploads, random-access downloads, and listings without buffering whole objects:

```rust
let writer = client.open_writer("my-bucket", "archive.tar") ! panic(E.message)
defer writer.abort() _
writer.write(chunk) ! panic("write failed")
let etag = writer.finish() ! panic(E.message)

client.each_object("my-bucket", fn(obj: s3.ObjectInfo) bool {
    println(obj.key)
    return true
}, s3.ListOptions { prefix: "logs/" }) ! panic(E.message)
```

## Highlights

- **AWS S3 & S3-compatible** — Works with AWS S3, MinIO, Cloudflare R2, DigitalOcean Spaces, Backblaze B2, Tigris, and RustFS via virtual-host or `path_style` URLs and `Config.from_env()`.
- **Automatic & explicit multipart** — Uploads over 16 MiB split into 8 MiB concurrent parts (auto-aborted on failure), with >5 GiB multipart server-side copies and `If-Match`-verified parallel ranged downloads.
- **Streaming & zero-copy I/O** — Push-based `MultipartWriter` (`io.Writer`), random-access `ObjectReader` (`io.Reader` + `io.Seeker`), buffer-reusing `get_object_in`, atomic `get_file` temp-file renames, and `aws-chunked` signatures.
- **Presigned URLs & browser POSTs** — SigV4 `presign_get`, `presign_put`, `presign_head`, `presign_delete`, custom `presign_url`, and `presign_post` multipart/form-data upload policies.
- **Full bucket & object lifecycle** — Safe URL-encoded pagination, versioning, batch deletes (up to 1000 keys), object/bucket tagging, CORS, lifecycle rules, SSE (`AES256`, `aws:kms`, SSE-C), and flexible checksums (`CRC32`, `CRC32C`, `SHA1`, `SHA256`).
- **Production-ready resilience** — Jittered exponential backoff retries with `Retry-After` handling, live STS credential rotation (`set_credentials` / `CredentialsProvider`), and a typed `s3.Error` union.

<details>
<summary><strong>Ergonomic vs. high-performance & streaming APIs</strong></summary>

| Task | Ergonomic API | High-performance / streaming API |
| :--- | :--- | :--- |
| Upload from memory | `put_object(bucket, key, String)` | `put_bytes(bucket, key, local &[u8])` (zero-copy `String` slicing on multipart) |
| Streaming upload | `put_file` / `put_stream(reader)` | `open_writer` (`MultipartWriter`: push-based `io.Writer` + `io.Closer`) |
| Download to memory | `get_object(bucket, key)` | `get_object_in(bucket, key, buf: ByteBuffer)` (reuses buffer capacity) |
| Streaming download | `get_file` / `get_object_into(writer)` | `open_reader` (`ObjectReader`: pull-based `io.Reader` + `io.Seeker` + `io.Closer`) |
| Large downloads | Single stream (`download_concurrency: 1`) | Parallel ranged GETs (`download_concurrency > 1`, `If-Match` ETag-verified) |
| Listing | `list_objects` / `list_all` | `each_object(bucket, local fn)` / `objects` (`ObjectIterator`) |
| Multipart control | Automatic above `multipart_threshold` | `create_multipart_upload`, `upload_part`, `upload_part_copy`, `complete_multipart_upload`, `abort_multipart_upload`, `list_multipart_uploads`, `list_parts` |
| Signing & encoding | `Signer.sign` / `presign` / `uri_encode` / `amz_date` / `sha256_hex` | `sign_into` / `presign_into` / `ChunkSigner` / `uri_encode_into` / `uri_encode_in` / `amz_date_in` / `sha256_hex_in` / `canonical_query_into` |

</details>

<details>
<summary><strong>Provider configs, presigned POST, errors & limitations</strong></summary>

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

- **Environment & credentials**: `s3.Config.from_env()` reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION` / `AWS_DEFAULT_REGION`, `AWS_ENDPOINT_URL_S3` / `AWS_ENDPOINT_URL`, `AWS_CA_BUNDLE`, and `AWS_S3_USE_PATH_STYLE`. Rotate temporary STS credentials in place via `client.set_credentials(...)` or `Config.credentials_provider`.
- **Presigned POST policies**:
  ```rust
  let post = client.presign_post("my-bucket", "uploads/", s3.PresignPostOptions {
      expires_seconds: 900, key_starts_with: true, content_type_starts_with: "image/",
      min_content_length: 1, max_content_length: 10 * 1024 * 1024
  }) ! panic(E.message)
  ```
- **Error variants (`s3.Error`)** with `s3_code`, `status`, `request_id`, `message`, and `to_string()`:
  `not_found`, `access_denied`, `response`, `connection`, `timeout`, `io`, `invalid`, `protocol`.
- **Not supported**: ACL and bucket policy calls, and built-in `~/.aws` config/IMDS parsers (plug custom sources into `Config.credentials_provider`).

</details>

## Development

```sh
make test-unit    # Run offline signing, unit & scripted tests (no Docker)
make server       # Start local MinIO in Docker on port 9100
make test         # Run the full integration suite against MinIO
make server-down  # Stop and remove the MinIO container
make example      # Run the example against MinIO
make lint         # Lint with --deny-warnings
make bench        # Run throughput benchmarks
make docs         # Regenerate docs/api.md and docs/api-full.md
```

Override the compiler with `make vc=/path/to/valk test`.

## License

[MIT](LICENSE).
