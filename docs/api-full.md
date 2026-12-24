
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// The SHA-256 of an empty body, as lowercase hex.
+ value EMPTY_SHA256 ("e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
// The payload hash (`x-amz-content-sha256`) of an `aws-chunked` streaming SigV4 upload.
+ value STREAMING_PAYLOAD ("STREAMING-AWS4-HMAC-SHA256-PAYLOAD")
// The payload hash of a request whose body is not signed.
+ value UNSIGNED_PAYLOAD ("UNSIGNED-PAYLOAD")
```

### EMPTY_SHA256

The SHA-256 of an empty body, as lowercase hex.

### STREAMING_PAYLOAD

The payload hash (`x-amz-content-sha256`) of an `aws-chunked` streaming SigV4 upload.

### UNSIGNED_PAYLOAD

The payload hash of a request whose body is not signed.

## Enums for 'main'

```js
// Additional integrity checksum sent with an upload (AWS S3 flexible checksums).
+ enum ChecksumAlgorithm { none, crc32, crc32c, sha1, sha256 }
// Whether a server-side copy keeps the source object's metadata or replaces it.
+ enum MetadataDirective { copy, replace }
// Server-side encryption mode for stored objects.
+ enum ServerSideEncryption { none, aes256, kms }
```

### ChecksumAlgorithm

Additional integrity checksum sent with an upload (AWS S3 flexible checksums).

### MetadataDirective

Whether a server-side copy keeps the source object's metadata or replaces it.

### ServerSideEncryption

Server-side encryption mode for stored objects.

## Functions for 'main'

```js
// Returns the time as `x-amz-date` writes it: `20130524T000000Z`.
+ fn amz_date(unix_seconds: uint) String
// Writes `unix_seconds` in `x-amz-date` format (`20130524T000000Z`, 16 bytes) into `out` without allocating, and returns 16. Throws `invalid` when `out` has fewer than 16 bytes.
+ fn amz_date_in(unix_seconds: uint, out: local mut &[u8]) uint !Error
// Returns the query parameters encoded and sorted as a signature expects; also a valid query string to send.
+ fn canonical_query(query: Map[String]) String
// Writes the canonical query string for `query` directly into `out` and returns the number of bytes written.
+ fn canonical_query_into(query: Map[String], out: Writer) uint !io:IoError
// Returns the SHA-256 of `data` as lowercase hex, the form a payload hash takes in a signature.
+ fn sha256_hex(data: local &[u8]) String
// Writes the SHA-256 of `data` as 64 lowercase hex bytes into `out` without allocating and returns 64. Throws `invalid` when `out` has fewer than 64 bytes.
+ fn sha256_hex_in(data: local &[u8], out: local mut &[u8]) uint !Error
// Returns `text` percent-encoded the way AWS signatures expect: everything but `A-Z a-z 0-9 - . _ ~` becomes `%XX`, and `/` too unless `keep_slash` is set, as for an object key in a path.
+ fn uri_encode(text: String, keep_slash: bool (false)) String
// Writes `data` percent-encoded as `uri_encode` does into the fixed slice `out` without allocating, and returns the number of bytes written. Throws `invalid` when `out` is too small.
+ fn uri_encode_in(data: local &[u8], out: local mut &[u8], keep_slash: bool (false)) uint !Error
// Writes `data` percent-encoded as `uri_encode` does into `out`, without allocating when `out` is a `ByteBuffer` with enough capacity, and returns the number of bytes written.
+ fn uri_encode_into(data: local &[u8], out: Writer, keep_slash: bool (false)) uint !io:IoError
```

### amz_date

Returns the time as `x-amz-date` writes it: `20130524T000000Z`.

### amz_date_in

Writes `unix_seconds` in `x-amz-date` format (`20130524T000000Z`, 16 bytes) into `out` without
allocating, and returns 16. Throws `invalid` when `out` has fewer than 16 bytes.

### canonical_query

Returns the query parameters encoded and sorted as a signature expects; also a valid query
string to send.

### canonical_query_into

Writes the canonical query string for `query` directly into `out` and returns the number of
bytes written.

### sha256_hex

Returns the SHA-256 of `data` as lowercase hex, the form a payload hash takes in a signature.

### sha256_hex_in

Writes the SHA-256 of `data` as 64 lowercase hex bytes into `out` without allocating and
returns 64. Throws `invalid` when `out` has fewer than 64 bytes.

### uri_encode

Returns `text` percent-encoded the way AWS signatures expect: everything but `A-Z a-z 0-9
- . _ ~` becomes `%XX`, and `/` too unless `keep_slash` is set, as for an object key in a path.

### uri_encode_in

Writes `data` percent-encoded as `uri_encode` does into the fixed slice `out` without
allocating, and returns the number of bytes written. Throws `invalid` when `out` is too small.

### uri_encode_into

Writes `data` percent-encoded as `uri_encode` does into `out`, without allocating when `out`
is a `ByteBuffer` with enough capacity, and returns the number of bytes written.

## Classes for 'main'

```js
// A bucket returned by `list_buckets_info` or `head_bucket`.
+ class BucketInfo {
    + creation_date: String
    + name: String
    + region: String
}
```

### BucketInfo

A bucket returned by `list_buckets_info` or `head_bucket`.

```js
// Signs and frames chunks of an AWS SigV4 streaming upload (`STREAMING-AWS4-HMAC-SHA256-PAYLOAD`).
+ class ChunkSigner {
    // The `Authorization` header value for the initial HTTP request.
    ~ authorization: String
    // The rolling signature of the most recently signed chunk (starts at `seed_signature`).
    ~ current_signature: String
    // The seed signature from the HTTP request headers.
    ~ seed_signature: String

    // Returns the exact encoded byte length (`Content-Length`) of an `aws-chunked` payload of `decoded_length` bytes split into chunks of `chunk_size` bytes (minimum 1).
    + static fn encoded_size(decoded_length: uint, chunk_size: uint) uint
    // Writes the terminating 0-byte chunk (`0;chunk-signature=<sig>\r\n\r\n`) into `out`.
    + fn finish_into(out: Writer) uint !io:IoError
    // Resets the rolling signature state so this `ChunkSigner` can be reused for another upload using the same derived signing key (same day, region, service, secret key).
    + fn reset(amz_date_str: String, seed_signature: String) void
    // Computes the SigV4 chunk signature for `data`, advances `current_signature`, and returns it.
    + fn sign_chunk(data: local &[u8]) String
    // Signs `data` and writes one `aws-chunked` frame (`<hex-len>;chunk-signature=<sig>\r\n<data>\r\n`) into `out`, returning the number of bytes written.
    + fn write_chunk_into(data: local &[u8], out: Writer) uint !io:IoError
}
```

### ChunkSigner

Signs and frames chunks of an AWS SigV4 streaming upload (`STREAMING-AWS4-HMAC-SHA256-PAYLOAD`).

Created by `Signer.chunk_signer`. Reusable across uploads via `reset()`.

#### authorization

The `Authorization` header value for the initial HTTP request.

#### current_signature

The rolling signature of the most recently signed chunk (starts at `seed_signature`).

#### seed_signature

The seed signature from the HTTP request headers.

#### encoded_size

Returns the exact encoded byte length (`Content-Length`) of an `aws-chunked` payload of
`decoded_length` bytes split into chunks of `chunk_size` bytes (minimum 1).

#### finish_into

Writes the terminating 0-byte chunk (`0;chunk-signature=<sig>\r\n\r\n`) into `out`.

#### reset

Resets the rolling signature state so this `ChunkSigner` can be reused for another upload
using the same derived signing key (same day, region, service, secret key).

#### sign_chunk

Computes the SigV4 chunk signature for `data`, advances `current_signature`, and returns it.

#### write_chunk_into

Signs `data` and writes one `aws-chunked` frame (`<hex-len>;chunk-signature=<sig>\r\n<data>\r\n`)
into `out`, returning the number of bytes written.

```js
// A connection to an S3-compatible service.
+ class Client {
    ~ config: Config

    // Aborts an in-progress multipart upload, freeing storage for all uploaded parts.
    + fn abort_multipart_upload(bucket: String, key: String, upload_id: String) void !Error
    // Returns whether the bucket exists and the credentials may use it.
    + fn bucket_exists(bucket: String) bool !Error
    // Returns this same client: it is a handle to connections, which cannot be copied. Lets `defer client.close()` and coroutines capture it.
    + fn clone() Client
    // Closes the connections kept open; the client stays usable.
    + fn close() void
    // Finishes an explicit multipart upload by assembling `parts` (automatically sorted by `part_number`) and returns the resulting object's ETag.
    + fn complete_multipart_upload(bucket: String, key: String, upload_id: String, parts: Array[CompletedPart], options: ?PutOptions (null)) String !Error
    // Copies an object inside the service, without downloading it, and returns the ETag of the copy. Automatically falls back to multipart copy (`UploadPartCopy`) if the service reports the object exceeds the 5 GiB single-copy limit.
    + fn copy_object(from_bucket: String, from_key: String, bucket: String, key: String, options: ?PutOptions (null)) String !Error
    // Copies an object of any size (including > 5 GiB) inside the service using concurrent `UploadPartCopy` requests, pinned to the source object's ETag for consistency.
    + fn copy_object_multipart(from_bucket: String, from_key: String, bucket: String, key: String, options: ?CopyOptions (null)) String !Error
    // Copies an object inside the service with full control over `CopyOptions`, including `metadata_directive` (`copy` or `replace`), `source_version_id`, SSE, and conditional headers.
    + fn copy_object_with(from_bucket: String, from_key: String, bucket: String, key: String, options: ?CopyOptions (null)) String !Error
    // Creates a bucket. In regions other than `us-east-1` and `auto`, sends a `LocationConstraint` for the client's region. Throws `response` with `s3_code` `BucketAlreadyOwnedByYou` or `BucketAlreadyExists` when the name is taken.
    + fn create_bucket(bucket: String) void !Error
    // Starts an explicit multipart upload for `key` and returns its `upload_id`.
    + fn create_multipart_upload(bucket: String, key: String, options: ?PutOptions (null)) String !Error
    // Deletes a bucket, which must be empty.
    + fn delete_bucket(bucket: String) void !Error
    // Removes the CORS configuration from `bucket` (`DeleteBucketCors`).
    + fn delete_bucket_cors(bucket: String) void !Error
    // Removes the lifecycle configuration from `bucket` (`DeleteBucketLifecycle`).
    + fn delete_bucket_lifecycle(bucket: String) void !Error
    // Removes all tags from `bucket` (`DeleteBucketTagging`).
    + fn delete_bucket_tagging(bucket: String) void !Error
    // Deletes the object `key` (or a specific `version_id`). Deleting a key that does not exist is not an error.
    + fn delete_object(bucket: String, key: String, version_id: String ("")) void !Error
    // Removes all tags from the object `key` (or a specific `version_id`).
    + fn delete_object_tagging(bucket: String, key: String, version_id: String ("")) void !Error
    // Deletes many object keys or specific versions, up to 1000 per request, and returns any entries the server refused to delete.
    + fn delete_object_versions(bucket: String, objects: Array[ObjectIdentifier]) Array[DeleteFailure] !Error
    // Deletes many objects, up to 1000 per request, and returns the keys that could not be deleted. Keys that do not exist count as deleted.
    + fn delete_objects(bucket: String, keys: Array[String]) Array[DeleteFailure] !Error
    // Walks every object matching `options` page by page without allocating a combined array, calling `visit` for each object. Return `false` from `visit` to stop early.
    + fn each_object(bucket: String, visit: local fn(ObjectInfo)(bool), options: ?ListOptions (null)) void !Error
    // Walks every object version matching `options` page by page, calling `visit` for each version. Return `false` from `visit` to stop early.
    + fn each_object_version(bucket: String, visit: local fn(ObjectVersion)(bool), options: ?ListVersionsOptions (null)) void !Error
    // Returns the CORS rules configured on `bucket` (`GetBucketCors`).
    + fn get_bucket_cors(bucket: String) Array[CorsRule] !Error
    // Returns the lifecycle rules configured on `bucket` (`GetBucketLifecycleConfiguration`).
    + fn get_bucket_lifecycle(bucket: String) Array[LifecycleRule] !Error
    // Returns the tags attached to `bucket` (`GetBucketTagging`).
    + fn get_bucket_tagging(bucket: String) Map[String] !Error
    // Returns the versioning status of `bucket`: `"Enabled"`, `"Suspended"`, or `""` when versioning has never been enabled.
    + fn get_bucket_versioning(bucket: String) String !Error
    // Downloads the object `key` into the file at `path`, and returns what is known about the object.
    + fn get_file(bucket: String, key: String, path: String, options: ?GetOptions (null)) ObjectInfo !Error
    // Returns the content of the object `key`.
    + fn get_object(bucket: String, key: String, options: ?GetOptions (null)) String !Error
    // Downloads the object `key` into a reusable `ByteBuffer` `out`, replacing its contents while keeping its allocated capacity, and returns what is known about the object.
    + fn get_object_in(bucket: String, key: String, out: ByteBuffer, options: ?GetOptions (null)) ObjectInfo !Error
    // Writes the content of the object `key` to `out` as it arrives, and returns what is known about the object.
    + fn get_object_into(bucket: String, key: String, out: Writer, options: ?GetOptions (null)) ObjectInfo !Error
    // Returns the tags attached to the object `key` (or a specific `version_id`).
    + fn get_object_tagging(bucket: String, key: String, version_id: String ("")) Map[String] !Error
    // Checks that `bucket` exists and returns metadata such as its region (`x-amz-bucket-region`). Throws `not_found` when the bucket does not exist.
    + fn head_bucket(bucket: String) BucketInfo !Error
    // Returns what is known about the object `key` without downloading it; throws `not_found` when there is no such object.
    + fn head_object(bucket: String, key: String, options: ?GetOptions (null)) ObjectInfo !Error
    // Returns every key under `prefix`, reading page after page. With a `delimiter`, keys below it are grouped into `prefixes` instead.
    + fn list_all(bucket: String, prefix: String (""), delimiter: String ("")) ListPage !Error
    // Returns every object version and delete marker under `prefix`, reading page after page.
    + fn list_all_versions(bucket: String, prefix: String (""), delimiter: String ("")) ListVersionsPage !Error
    // Returns the names of the buckets the credentials own.
    + fn list_buckets() Array[String] !Error
    // Returns the buckets the credentials own, including each bucket's `creation_date`.
    + fn list_buckets_info() Array[BucketInfo] !Error
    // Lists in-progress multipart uploads in `bucket` (useful for cleanup and resumption).
    + fn list_multipart_uploads(bucket: String, options: ?ListUploadsOptions (null)) ListUploadsPage !Error
    // Lists object versions and delete markers in `bucket` (`ListObjectVersions`).
    + fn list_object_versions(bucket: String, options: ?ListVersionsOptions (null)) ListVersionsPage !Error
    // Returns one page of the keys in `bucket`, at most 1000 (ListObjectsV2).
    + fn list_objects(bucket: String, options: ?ListOptions (null)) ListPage !Error
    // Lists the parts already uploaded for `upload_id` (for resuming an interrupted upload).
    + fn list_parts(bucket: String, key: String, upload_id: String, options: ?ListPartsOptions (null)) ListPartsPage !Error
    // Returns a client for `config`. Throws `invalid` when the endpoint, region, credentials, or part-size settings cannot be used.
    + static fn new(config: Config) Client !Error
    // Returns whether the object `key` exists.
    + fn object_exists(bucket: String, key: String) bool !Error
    // Returns an iterator over the objects under `prefix`, which reads the next page when it needs it.
    + fn objects(bucket: String, prefix: String ("")) ObjectIterator
    // Returns an iterator over the objects matching `options` (such as `start_after`, `max_keys`, `prefix` or `delimiter`), reading one page at a time.
    + fn objects_with(bucket: String, options: ListOptions) ObjectIterator
    // Opens a pull-based streaming reader (`io.Reader`, `io.Seeker`, `io.Closer`) over the object `key`.
    + fn open_reader(bucket: String, key: String, options: ?GetOptions (null), chunk_size: uint (0)) ObjectReader !Error
    // Opens a push-based streaming uploader (`io.Writer`, `io.Closer`) for the object `key`.
    + fn open_writer(bucket: String, key: String, options: ?PutOptions (null)) MultipartWriter !Error
    // Returns a validated presigned URL for a `DELETE` request on `key`.
    + fn presign_delete(bucket: String, key: String, expires_seconds: uint (3600)) String !Error
    // Returns a URL that downloads the object `key` without credentials until it expires, at most 7 days (604800 seconds) from now.
    + fn presign_get(bucket: String, key: String, expires_seconds: uint (3600)) String
    // Returns a validated presigned URL for a `HEAD` request on `key`.
    + fn presign_head(bucket: String, key: String, expires_seconds: uint (3600)) String !Error
    // Generates a presigned POST policy and form fields (`PresignedPost`) for direct browser `multipart/form-data` uploads to `bucket` under `key`.
    + fn presign_post(bucket: String, key: String, options: ?PresignPostOptions (null)) PresignedPost !Error
    // Returns a URL that uploads the object `key` with a `PUT` request without credentials until it expires, at most 7 days (604800 seconds) from now.
    + fn presign_put(bucket: String, key: String, expires_seconds: uint (3600)) String
    // Returns a validated presigned URL for any HTTP `method` (such as `GET`, `PUT`, `HEAD`, `DELETE`), supporting custom query parameters (e.g. `response-content-disposition`) and signed headers (e.g. `content-type`, `content-md5`, `x-amz-meta-*`).
    + fn presign_url(method: String, bucket: String, key: String, options: ?PresignOptions (null)) String !Error
    // Replaces the CORS configuration on `bucket` (`PutBucketCors`).
    + fn put_bucket_cors(bucket: String, rules: Array[CorsRule]) void !Error
    // Replaces the lifecycle configuration on `bucket` (`PutBucketLifecycleConfiguration`).
    + fn put_bucket_lifecycle(bucket: String, rules: Array[LifecycleRule]) void !Error
    // Replaces the tags on `bucket` (`PutBucketTagging`).
    + fn put_bucket_tagging(bucket: String, tags: Map[String]) void !Error
    // Sets the versioning status of `bucket` to `"Enabled"` or `"Suspended"`.
    + fn put_bucket_versioning(bucket: String, status: String) void !Error
    // Stores raw bytes `data` as the object `key` and returns its ETag.
    + fn put_bytes(bucket: String, key: String, data: local &[u8], options: ?PutOptions (null)) String !Error
    // Uploads the file at `path` as the object `key` and returns its ETag.
    + fn put_file(bucket: String, key: String, path: String, options: ?PutOptions (null)) String !Error
    // Stores `data` as the object `key` and returns its ETag.
    + fn put_object(bucket: String, key: String, data: String, options: ?PutOptions (null)) String !Error
    // Replaces the tags on the object `key` (or a specific `version_id`).
    + fn put_object_tagging(bucket: String, key: String, tags: Map[String], version_id: String ("")) void !Error
    // Uploads everything `reader` gives as the object `key` and returns its ETag.
    + fn put_stream(bucket: String, key: String, reader: Reader, options: ?PutOptions (null)) String !Error
    // Immediately fetches fresh credentials from `Config.credentials_provider` and applies them. Does nothing when no provider is configured.
    + fn refresh_credentials() void !Error
    // Replaces the credentials used to sign future requests without dropping the client's connection pool. Clears any configured `credentials_provider`. Pass empty strings for all three to send requests unsigned.
    + fn set_credentials(access_key: String, secret_key: String, session_token: String ("")) void !Error
    // Sets or clears the dynamic `CredentialsProvider` without dropping the connection pool.
    + fn set_credentials_provider(provider: ?CredentialsProvider) void
    // Uploads one part (`part_number` in `1 ..= 10000`) of an explicit multipart upload and returns the `CompletedPart` to pass to `complete_multipart_upload`.
    + fn upload_part(bucket: String, key: String, upload_id: String, part_number: uint, data: local &[u8], options: ?PutOptions (null)) CompletedPart !Error
    // Copies a byte range (or whole object) from `from_bucket`/`from_key` into one part (`part_number` in `1 ..= 10000`) of an in-progress multipart upload (`UploadPartCopy`).
    + fn upload_part_copy(from_bucket: String, from_key: String, bucket: String, key: String, upload_id: String, part_number: uint, options: ?CopyPartOptions (null)) CompletedPart !Error
}
```

### Client

A connection to an S3-compatible service.

Requests to the same host share kept-alive connections. A `Client` belongs to the thread
that made it; the coroutines of that thread can use it at the same time.

```valk
let client = s3.Client.new(s3.Config.from_env()) ! panic(E.message)
client.put_object("my-bucket", "hello.txt", "Hello world") ! panic(E.message)
let text = client.get_object("my-bucket", "hello.txt") ! panic(E.message)
```

#### abort_multipart_upload

Aborts an in-progress multipart upload, freeing storage for all uploaded parts.

#### bucket_exists

Returns whether the bucket exists and the credentials may use it.

#### clone

Returns this same client: it is a handle to connections, which cannot be copied. Lets
`defer client.close()` and coroutines capture it.

#### close

Closes the connections kept open; the client stays usable.

#### complete_multipart_upload

Finishes an explicit multipart upload by assembling `parts` (automatically sorted by
`part_number`) and returns the resulting object's ETag.

#### copy_object

Copies an object inside the service, without downloading it, and returns the ETag of the
copy. Automatically falls back to multipart copy (`UploadPartCopy`) if the service
reports the object exceeds the 5 GiB single-copy limit.

The copy keeps the content type and metadata of the source, unless `options` is given:
then the copy gets those of `options` instead. Use `copy_object_with` to set headers such
as storage class without replacing source metadata, or to copy a specific `source_version_id`.

#### copy_object_multipart

Copies an object of any size (including > 5 GiB) inside the service using concurrent
`UploadPartCopy` requests, pinned to the source object's ETag for consistency.

Aborts the multipart upload automatically if any part fails.

#### copy_object_with

Copies an object inside the service with full control over `CopyOptions`, including
`metadata_directive` (`copy` or `replace`), `source_version_id`, SSE, and conditional headers.

Automatically falls back to `copy_object_multipart` if the service rejects a >5 GiB
single-request copy with `EntityTooLarge`.

#### create_bucket

Creates a bucket. In regions other than `us-east-1` and `auto`, sends a
`LocationConstraint` for the client's region. Throws `response` with `s3_code`
`BucketAlreadyOwnedByYou` or `BucketAlreadyExists` when the name is taken.

#### create_multipart_upload

Starts an explicit multipart upload for `key` and returns its `upload_id`.

Follow with `upload_part` (or `upload_part_copy`), then `complete_multipart_upload` or
`abort_multipart_upload`.

#### delete_bucket

Deletes a bucket, which must be empty.

#### delete_bucket_cors

Removes the CORS configuration from `bucket` (`DeleteBucketCors`).

#### delete_bucket_lifecycle

Removes the lifecycle configuration from `bucket` (`DeleteBucketLifecycle`).

#### delete_bucket_tagging

Removes all tags from `bucket` (`DeleteBucketTagging`).

#### delete_object

Deletes the object `key` (or a specific `version_id`). Deleting a key that does not exist
is not an error.

#### delete_object_tagging

Removes all tags from the object `key` (or a specific `version_id`).

#### delete_object_versions

Deletes many object keys or specific versions, up to 1000 per request, and returns any
entries the server refused to delete.

#### delete_objects

Deletes many objects, up to 1000 per request, and returns the keys that could not be
deleted. Keys that do not exist count as deleted.

#### each_object

Walks every object matching `options` page by page without allocating a combined array,
calling `visit` for each object. Return `false` from `visit` to stop early.

#### each_object_version

Walks every object version matching `options` page by page, calling `visit` for each version.
Return `false` from `visit` to stop early.

#### get_bucket_cors

Returns the CORS rules configured on `bucket` (`GetBucketCors`).

#### get_bucket_lifecycle

Returns the lifecycle rules configured on `bucket` (`GetBucketLifecycleConfiguration`).

#### get_bucket_tagging

Returns the tags attached to `bucket` (`GetBucketTagging`).

#### get_bucket_versioning

Returns the versioning status of `bucket`: `"Enabled"`, `"Suspended"`, or `""` when
versioning has never been enabled.

#### get_file

Downloads the object `key` into the file at `path`, and returns what is known about the
object.

Writes to a sibling temporary file and atomically renames it into place on success, so an
existing file at `path` is never truncated or deleted if the download fails. When
`Config.download_concurrency > 1` and the object is larger than
`Config.download_threshold`, downloads ranges in parallel verified with `If-Match`.

#### get_object

Returns the content of the object `key`.

`options` can ask for a byte range, conditional headers, or a specific version. When
`Config.download_concurrency > 1` and the object is larger than
`Config.download_threshold`, downloads ranges in parallel verified with `If-Match`.

#### get_object_in

Downloads the object `key` into a reusable `ByteBuffer` `out`, replacing its contents
while keeping its allocated capacity, and returns what is known about the object.

When the request fails before streaming begins, `out` is left untouched. When
`Config.download_concurrency > 1` and the object is larger than
`Config.download_threshold`, downloads ranges in parallel verified with `If-Match`.

#### get_object_into

Writes the content of the object `key` to `out` as it arrives, and returns what is known
about the object.

When the request fails nothing is written to `out`; when the connection breaks halfway,
part of the object may have been.

#### get_object_tagging

Returns the tags attached to the object `key` (or a specific `version_id`).

#### head_bucket

Checks that `bucket` exists and returns metadata such as its region (`x-amz-bucket-region`).
Throws `not_found` when the bucket does not exist.

#### head_object

Returns what is known about the object `key` without downloading it; throws `not_found`
when there is no such object.

Pass `options` for conditional checks (`if_match`, `if_none_match`, etc.), `checksum_mode`,
`sse_customer_key`, or a specific `version_id`.

#### list_all

Returns every key under `prefix`, reading page after page. With a `delimiter`, keys
below it are grouped into `prefixes` instead.

Holds all keys in memory; `objects` and `each_object` walk a large bucket one page at a time.

#### list_all_versions

Returns every object version and delete marker under `prefix`, reading page after page.

#### list_buckets

Returns the names of the buckets the credentials own.

#### list_buckets_info

Returns the buckets the credentials own, including each bucket's `creation_date`.

#### list_multipart_uploads

Lists in-progress multipart uploads in `bucket` (useful for cleanup and resumption).

#### list_object_versions

Lists object versions and delete markers in `bucket` (`ListObjectVersions`).

#### list_objects

Returns one page of the keys in `bucket`, at most 1000 (ListObjectsV2).

Uses `encoding-type=url` so keys containing XML-unsafe characters round-trip losslessly.

```valk
let options = s3.ListOptions { prefix: "photos/" }
while true {
    let page = client.list_objects("my-bucket", options) ! panic(E.message)
    each page.objects as obj : println(obj.key + " " + obj.size)
    if !page.truncated : break
    options.continuation_token = page.next_token
}
```

#### list_parts

Lists the parts already uploaded for `upload_id` (for resuming an interrupted upload).

#### new

Returns a client for `config`. Throws `invalid` when the endpoint, region, credentials,
or part-size settings cannot be used.

#### object_exists

Returns whether the object `key` exists.

#### objects

Returns an iterator over the objects under `prefix`, which reads the next page when it
needs it.

```valk
let iter = client.objects("my-bucket", "logs/")
while true {
    let obj = iter.next() ! panic(E.message)
    if !isset(obj) : break
    println(obj.key)
}
```

#### objects_with

Returns an iterator over the objects matching `options` (such as `start_after`,
`max_keys`, `prefix` or `delimiter`), reading one page at a time.

#### open_reader

Opens a pull-based streaming reader (`io.Reader`, `io.Seeker`, `io.Closer`) over the
object `key`.

`chunk_size` controls how many bytes each ranged GET fetches (0 uses
`Config.download_part_size`).

#### open_writer

Opens a push-based streaming uploader (`io.Writer`, `io.Closer`) for the object `key`.

Call `writer.finish()` to commit and retrieve the ETag, and `defer writer.abort() _` to
clean up any uploaded parts on early error.

#### presign_delete

Returns a validated presigned URL for a `DELETE` request on `key`.

#### presign_get

Returns a URL that downloads the object `key` without credentials until it expires, at
most 7 days (604800 seconds) from now.

#### presign_head

Returns a validated presigned URL for a `HEAD` request on `key`.

#### presign_post

Generates a presigned POST policy and form fields (`PresignedPost`) for direct browser
`multipart/form-data` uploads to `bucket` under `key`.

#### presign_put

Returns a URL that uploads the object `key` with a `PUT` request without credentials
until it expires, at most 7 days (604800 seconds) from now.

Only the host is signed, so the uploader chooses the content type and other headers.

#### presign_url

Returns a validated presigned URL for any HTTP `method` (such as `GET`, `PUT`, `HEAD`,
`DELETE`), supporting custom query parameters (e.g. `response-content-disposition`) and
signed headers (e.g. `content-type`, `content-md5`, `x-amz-meta-*`).

Throws `invalid` when `method`, `bucket`, or `key` is invalid or `expires_seconds` is not
between 1 and 604800 (7 days).

#### put_bucket_cors

Replaces the CORS configuration on `bucket` (`PutBucketCors`).

#### put_bucket_lifecycle

Replaces the lifecycle configuration on `bucket` (`PutBucketLifecycleConfiguration`).

#### put_bucket_tagging

Replaces the tags on `bucket` (`PutBucketTagging`).

#### put_bucket_versioning

Sets the versioning status of `bucket` to `"Enabled"` or `"Suspended"`.

#### put_bytes

Stores raw bytes `data` as the object `key` and returns its ETag.

Accepts any byte slice (`ByteBuffer`, `[u8]`, `String`) without requiring callers to
convert large buffers to a `String` up front. Payloads larger than
`Config.multipart_threshold` are sliced directly into concurrent multipart uploads.

#### put_file

Uploads the file at `path` as the object `key` and returns its ETag.

The content type comes from the file extension unless `options` sets one. A file larger
than `Config.multipart_threshold` goes up in parts, read one part at a time.

#### put_object

Stores `data` as the object `key` and returns its ETag.

Data larger than `Config.multipart_threshold` goes up in parts without copying `data`.

```valk
client.put_object("my-bucket", "notes/today.txt", "Hello", s3.PutOptions { content_type: "text/plain" }) ! panic(E.message)
```

#### put_object_tagging

Replaces the tags on the object `key` (or a specific `version_id`).

#### put_stream

Uploads everything `reader` gives as the object `key` and returns its ETag.

The size need not be known: up to `Config.multipart_threshold` bytes are read first, and
a longer stream goes up in parts, so memory holds a few parts at a time.

#### refresh_credentials

Immediately fetches fresh credentials from `Config.credentials_provider` and applies them.
Does nothing when no provider is configured.

#### set_credentials

Replaces the credentials used to sign future requests without dropping the client's
connection pool. Clears any configured `credentials_provider`. Pass empty strings for
all three to send requests unsigned.

#### set_credentials_provider

Sets or clears the dynamic `CredentialsProvider` without dropping the connection pool.

#### upload_part

Uploads one part (`part_number` in `1 ..= 10000`) of an explicit multipart upload and
returns the `CompletedPart` to pass to `complete_multipart_upload`.

#### upload_part_copy

Copies a byte range (or whole object) from `from_bucket`/`from_key` into one part
(`part_number` in `1 ..= 10000`) of an in-progress multipart upload (`UploadPartCopy`).

```js
// One uploaded part passed to `complete_multipart_upload`.
+ class CompletedPart {
    // Optional base64 CRC-32 checksum of the part (when using `ChecksumAlgorithm.crc32`).
    + checksum_crc32: String
    // Optional base64 CRC-32C checksum of the part (when using `ChecksumAlgorithm.crc32c`).
    + checksum_crc32c: String
    // Optional base64 SHA-1 checksum of the part (when using `ChecksumAlgorithm.sha1`).
    + checksum_sha1: String
    // Optional base64 SHA-256 checksum of the part (when using `ChecksumAlgorithm.sha256`).
    + checksum_sha256: String
    // ETag returned by `upload_part` or `upload_part_copy`.
    + etag: String
    // 1-based part number (1..=10000).
    + part_number: uint
}
```

### CompletedPart

One uploaded part passed to `complete_multipart_upload`.

#### checksum_crc32

Optional base64 CRC-32 checksum of the part (when using `ChecksumAlgorithm.crc32`).

#### checksum_crc32c

Optional base64 CRC-32C checksum of the part (when using `ChecksumAlgorithm.crc32c`).

#### checksum_sha1

Optional base64 SHA-1 checksum of the part (when using `ChecksumAlgorithm.sha1`).

#### checksum_sha256

Optional base64 SHA-256 checksum of the part (when using `ChecksumAlgorithm.sha256`).

#### etag

ETag returned by `upload_part` or `upload_part_copy`.

#### part_number

1-based part number (1..=10000).

```js
// The settings of a `Client`.
+ class Config {
    // The access key id; empty sends requests unsigned.
    + access_key: String
    // A PEM file with the certificate authority to check the server against, for a self-signed certificate.
    + ca_file: ?String
    // Optional dynamic credentials provider for automatic credential refresh (e.g. STS/IAM).
    + credentials_provider: ?CredentialsProvider
    // Seconds before `Credentials.expires_at` to proactively refresh credentials from `credentials_provider`.
    + credentials_refresh_margin_seconds: uint
    // How many ranged GETs run at the same time for large downloads (`get_file`, `get_object_in` and `get_object`). Set above 1 to enable parallel ranged downloads verified with `If-Match` against the object's ETag.
    + download_concurrency: uint
    // The size of each byte range in a parallel download (and the default chunk size of `ObjectReader`), between 1 KiB and 5 GiB.
    + download_part_size: uint
    // Minimum object size before `download_concurrency > 1` splits a download into parallel ranged GETs.
    + download_threshold: uint
    // The URL of the service, such as `https://nyc3.digitaloceanspaces.com`. Empty uses AWS: `https://s3.<region>.amazonaws.com`.
    + endpoint: String
    // Uploads larger than this go in parts (multipart upload), at most 5 GiB.
    + multipart_threshold: uint
    // The size of each part of a multipart upload, between 5 MiB and 5 GiB. An upload has at most 10000 parts: `put_object`, `put_bytes` and `put_file` use larger parts when they need to, and `put_stream` stops at 10000 parts, about 78 GiB with the default.
    + part_size: uint
    // Puts the bucket in the path (`endpoint/bucket/key`) instead of in the host name (`bucket.endpoint/key`). MinIO and most self-hosted services need it.
    + path_style: bool
    // The region the requests are signed for. Services without regions, like MinIO, accept `us-east-1`; Backblaze B2 wants its own, such as `us-west-004`, and R2 wants `auto`.
    + region: String
    // How often a request is tried again when the connection fails or the server answers 408, 429, 500, 502, 503 (`SlowDown`) or 504, with jittered exponential backoff (or `Retry-After` when the server sends one).
    + retries: uint
    // The secret access key.
    + secret_key: String
    // The token of temporary credentials, such as those of an AWS role.
    + session_token: String
    // Whether the body of an upload is part of the signature. Off sends `UNSIGNED-PAYLOAD`, which saves hashing the body; only do that over HTTPS.
    + sign_payload: bool
    // How long connecting, and each read and write on the connection, may take, in milliseconds.
    + timeout_ms: uint
    // Optional overall deadline for one HTTP request attempt, in milliseconds. 0 leaves only `timeout_ms` on each network operation.
    + total_timeout_ms: uint
    // How many parts of one multipart upload are sent at the same time.
    + upload_concurrency: uint
    // Whether the TLS certificate of the server is checked.
    + verify_tls: bool

    // Returns the settings from the standard AWS environment variables.
    + static fn from_env() Config
}
```

### Config

The settings of a `Client`.

For AWS, `region` and the keys are enough. Other S3-compatible services need their
`endpoint`, and most of them `path_style`:

```valk
// MinIO
let config = s3.Config { endpoint: "http://127.0.0.1:9000", path_style: true, access_key: "minioadmin", secret_key: "minioadmin" }
// Cloudflare R2
let config = s3.Config { endpoint: "https://<account-id>.r2.cloudflarestorage.com", region: "auto", access_key: key, secret_key: secret }
```

It holds the secret key, so keep it out of logs.

#### access_key

The access key id; empty sends requests unsigned.

#### ca_file

A PEM file with the certificate authority to check the server against, for a
self-signed certificate.

#### credentials_provider

Optional dynamic credentials provider for automatic credential refresh (e.g. STS/IAM).

#### credentials_refresh_margin_seconds

Seconds before `Credentials.expires_at` to proactively refresh credentials from
`credentials_provider`.

#### download_concurrency

How many ranged GETs run at the same time for large downloads (`get_file`,
`get_object_in` and `get_object`). Set above 1 to enable parallel ranged downloads
verified with `If-Match` against the object's ETag.

#### download_part_size

The size of each byte range in a parallel download (and the default chunk size of
`ObjectReader`), between 1 KiB and 5 GiB.

#### download_threshold

Minimum object size before `download_concurrency > 1` splits a download into parallel
ranged GETs.

#### endpoint

The URL of the service, such as `https://nyc3.digitaloceanspaces.com`. Empty uses AWS:
`https://s3.<region>.amazonaws.com`.

#### multipart_threshold

Uploads larger than this go in parts (multipart upload), at most 5 GiB.

#### part_size

The size of each part of a multipart upload, between 5 MiB and 5 GiB. An upload has at
most 10000 parts: `put_object`, `put_bytes` and `put_file` use larger parts when they
need to, and `put_stream` stops at 10000 parts, about 78 GiB with the default.

#### path_style

Puts the bucket in the path (`endpoint/bucket/key`) instead of in the host name
(`bucket.endpoint/key`). MinIO and most self-hosted services need it.

#### region

The region the requests are signed for. Services without regions, like MinIO, accept
`us-east-1`; Backblaze B2 wants its own, such as `us-west-004`, and R2 wants `auto`.

#### retries

How often a request is tried again when the connection fails or the server answers
408, 429, 500, 502, 503 (`SlowDown`) or 504, with jittered exponential backoff (or
`Retry-After` when the server sends one).

#### secret_key

The secret access key.

#### session_token

The token of temporary credentials, such as those of an AWS role.

#### sign_payload

Whether the body of an upload is part of the signature. Off sends `UNSIGNED-PAYLOAD`,
which saves hashing the body; only do that over HTTPS.

#### timeout_ms

How long connecting, and each read and write on the connection, may take, in
milliseconds.

#### total_timeout_ms

Optional overall deadline for one HTTP request attempt, in milliseconds. 0 leaves only
`timeout_ms` on each network operation.

#### upload_concurrency

How many parts of one multipart upload are sent at the same time.

#### verify_tls

Whether the TLS certificate of the server is checked.

#### from_env

Returns the settings from the standard AWS environment variables.

Reads `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`, `AWS_REGION`
(or `AWS_DEFAULT_REGION`), `AWS_ENDPOINT_URL_S3` (or `AWS_ENDPOINT_URL`),
`AWS_CA_BUNDLE` and `AWS_S3_USE_PATH_STYLE`. Variables that are not set keep the
defaults; without keys, requests go out unsigned, which public buckets accept.

```js
// Settings for `copy_object_with` and `copy_object_multipart`.
+ class CopyOptions {
    // The `Cache-Control` of the destination when `metadata_directive` is `replace`.
    + cache_control: String
    // The `Content-Disposition` of the destination when `metadata_directive` is `replace`.
    + content_disposition: String
    // The `Content-Encoding` of the destination when `metadata_directive` is `replace`.
    + content_encoding: String
    // The `Content-Type` of the destination when `metadata_directive` is `replace`.
    + content_type: String
    // Extra headers such as `x-amz-acl`.
    + headers: Map[String]
    // Conditional destination write: succeed only if destination ETag matches (`If-Match`).
    + if_match: String
    // Conditional destination write: succeed only if destination does not exist (`If-None-Match`).
    + if_none_match: String
    // User metadata for the destination when `metadata_directive` is `replace`.
    + metadata: Map[String]
    // Whether to keep (`copy`) or replace (`replace`) the source object's metadata.
    + metadata_directive: MetadataDirective
    // Copy only if the source ETag matches (`x-amz-copy-source-if-match`).
    + source_if_match: String
    // Copy only if the source was modified since (`x-amz-copy-source-if-modified-since`).
    + source_if_modified_since: String
    // Copy only if the source ETag does not match (`x-amz-copy-source-if-none-match`).
    + source_if_none_match: String
    // Copy only if the source was not modified since (`x-amz-copy-source-if-unmodified-since`).
    + source_if_unmodified_since: String
    // Optional raw 32-byte AES-256 customer key (SSE-C) for decrypting the source object.
    + source_sse_customer_key: String
    // Specific version id of the source object to copy.
    + source_version_id: String
    // Server-side encryption mode for the destination (`AES256` or `aws:kms`).
    + sse: ServerSideEncryption
    // Optional raw 32-byte AES-256 customer key (SSE-C) for encrypting the destination.
    + sse_customer_key: String
    // Optional KMS key ID or ARN for the destination; implies `aws:kms`.
    + sse_kms_key_id: String
    // Storage class for the destination (`x-amz-storage-class`).
    + storage_class: String
}
```

### CopyOptions

Settings for `copy_object_with` and `copy_object_multipart`.

#### cache_control

The `Cache-Control` of the destination when `metadata_directive` is `replace`.

#### content_disposition

The `Content-Disposition` of the destination when `metadata_directive` is `replace`.

#### content_encoding

The `Content-Encoding` of the destination when `metadata_directive` is `replace`.

#### content_type

The `Content-Type` of the destination when `metadata_directive` is `replace`.

#### headers

Extra headers such as `x-amz-acl`.

#### if_match

Conditional destination write: succeed only if destination ETag matches (`If-Match`).

#### if_none_match

Conditional destination write: succeed only if destination does not exist (`If-None-Match`).

#### metadata

User metadata for the destination when `metadata_directive` is `replace`.

#### metadata_directive

Whether to keep (`copy`) or replace (`replace`) the source object's metadata.

#### source_if_match

Copy only if the source ETag matches (`x-amz-copy-source-if-match`).

#### source_if_modified_since

Copy only if the source was modified since (`x-amz-copy-source-if-modified-since`).

#### source_if_none_match

Copy only if the source ETag does not match (`x-amz-copy-source-if-none-match`).

#### source_if_unmodified_since

Copy only if the source was not modified since (`x-amz-copy-source-if-unmodified-since`).

#### source_sse_customer_key

Optional raw 32-byte AES-256 customer key (SSE-C) for decrypting the source object.

#### source_version_id

Specific version id of the source object to copy.

#### sse

Server-side encryption mode for the destination (`AES256` or `aws:kms`).

#### sse_customer_key

Optional raw 32-byte AES-256 customer key (SSE-C) for encrypting the destination.

#### sse_kms_key_id

Optional KMS key ID or ARN for the destination; implies `aws:kms`.

#### storage_class

Storage class for the destination (`x-amz-storage-class`).

```js
// Settings for `upload_part_copy`.
+ class CopyPartOptions {
    // Number of bytes to copy from `offset`; required (> 0) when specifying a byte range.
    + length: uint
    // First byte of the source object to copy; when both `offset` and `length` are 0, the whole source object is copied into the part.
    + offset: uint
    // Copy only if the source ETag matches (`x-amz-copy-source-if-match`).
    + source_if_match: String
    // Copy only if the source was modified since (`x-amz-copy-source-if-modified-since`).
    + source_if_modified_since: String
    // Copy only if the source ETag does not match (`x-amz-copy-source-if-none-match`).
    + source_if_none_match: String
    // Copy only if the source was not modified since (`x-amz-copy-source-if-unmodified-since`).
    + source_if_unmodified_since: String
    // Optional raw 32-byte AES-256 customer key (SSE-C) for decrypting the source object.
    + source_sse_customer_key: String
    // Specific version id of the source object to copy.
    + source_version_id: String
    // Optional raw 32-byte AES-256 customer key (SSE-C) for the destination upload.
    + sse_customer_key: String
}
```

### CopyPartOptions

Settings for `upload_part_copy`.

#### length

Number of bytes to copy from `offset`; required (> 0) when specifying a byte range.

#### offset

First byte of the source object to copy; when both `offset` and `length` are 0, the
whole source object is copied into the part.

#### source_if_match

Copy only if the source ETag matches (`x-amz-copy-source-if-match`).

#### source_if_modified_since

Copy only if the source was modified since (`x-amz-copy-source-if-modified-since`).

#### source_if_none_match

Copy only if the source ETag does not match (`x-amz-copy-source-if-none-match`).

#### source_if_unmodified_since

Copy only if the source was not modified since (`x-amz-copy-source-if-unmodified-since`).

#### source_sse_customer_key

Optional raw 32-byte AES-256 customer key (SSE-C) for decrypting the source object.

#### source_version_id

Specific version id of the source object to copy.

#### sse_customer_key

Optional raw 32-byte AES-256 customer key (SSE-C) for the destination upload.

```js
// A CORS rule for `get_bucket_cors` and `put_bucket_cors`.
+ class CorsRule {
    + allowed_headers: Array[String]
    + allowed_methods: Array[String]
    + allowed_origins: Array[String]
    + expose_headers: Array[String]
    + id: String
    + max_age_seconds: uint
}
```

### CorsRule

A CORS rule for `get_bucket_cors` and `put_bucket_cors`.

```js
// Static or temporary AWS credentials returned by a `CredentialsProvider`.
+ class Credentials {
    // The access key id; empty sends requests unsigned.
    + access_key: String
    // Optional Unix timestamp in seconds when these credentials expire.
    + expires_at: uint
    // The secret access key.
    + secret_key: String
    // The token of temporary credentials (STS/IAM role), sent as `x-amz-security-token`.
    + session_token: String
}
```

### Credentials

Static or temporary AWS credentials returned by a `CredentialsProvider`.

It holds the secret key, so keep it out of logs.

#### access_key

The access key id; empty sends requests unsigned.

#### expires_at

Optional Unix timestamp in seconds when these credentials expire.

When non-zero, `Client` caches the credentials and automatically refreshes them
`Config.credentials_refresh_margin_seconds` before expiry. When 0, the provider is
consulted on every signing operation (suitable when the provider manages its own cache).

#### secret_key

The secret access key.

#### session_token

The token of temporary credentials (STS/IAM role), sent as `x-amz-security-token`.

```js
// Supplies fresh credentials on demand for `Client` (for STS, IAM roles, or rotating keys).
+ interface CredentialsProvider {
    // Returns the credentials to use for signing requests.
    + fn credentials() Credentials !Error
}
```

### CredentialsProvider

Supplies fresh credentials on demand for `Client` (for STS, IAM roles, or rotating keys).

#### credentials

Returns the credentials to use for signing requests.

```js
// A key that `delete_objects` or `delete_object_versions` could not delete, with the server's error code and message.
+ class DeleteFailure {
    + code: String
    + key: String
    + message: String
    + version_id: String
}
```

### DeleteFailure

A key that `delete_objects` or `delete_object_versions` could not delete, with the server's
error code and message.

```js
// A delete marker returned by `list_object_versions`.
+ class DeleteMarker {
    + is_latest: bool
    + key: String
    + last_modified: String
    + version_id: String
}
```

### DeleteMarker

A delete marker returned by `list_object_versions`.

```js
// Thrown by every operation of this package.
+ union Error {
    not_found(String, String, u16, String)
    access_denied(String, String, u16, String)
    response(String, String, u16, String)
    connection(String)
    timeout(String)
    io(String)
    invalid(String)
    protocol(String)

    + get message: String
    + get request_id: String
    + get s3_code: String
    + get status: u16
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

- `not_found(message, s3_code, status, request_id)`: the bucket or the object does not exist
  (`NoSuchKey`, `NoSuchBucket`, or a 404 answer without a body).
- `access_denied(message, s3_code, status, request_id)`: the credentials are wrong, or not
  allowed to do this (403).
- `response(message, s3_code, status, request_id)`: the server answered with any other error;
  `s3_code` says which.
- `connection(message)`: the server could not be reached, or the connection broke.
- `timeout(message)`: the server did not answer in time.
- `io(message)`: reading the local file or stream, or writing the output, failed.
- `invalid(message)`: an argument or the settings cannot be used, such as an empty bucket name.
- `protocol(message)`: the server sent an answer this package cannot read.

`s3_code` holds the error code the server sent, such as `NoSuchKey` or `SlowDown`, `status`
the HTTP status, and `request_id` the id the server gave the request, for its logs.

```js
// Settings for a download or `head_object`.
+ class GetOptions {
    // When true, sends `x-amz-checksum-mode: ENABLED` so S3 returns stored checksum headers.
    + checksum_mode: bool
    // Extra request headers.
    + headers: Map[String]
    // Only return the object if its ETag matches (`If-Match`).
    + if_match: String
    // Only return the object if modified since this HTTP date (`If-Modified-Since`).
    + if_modified_since: String
    // Only return the object if its ETag does not match (`If-None-Match`).
    + if_none_match: String
    // Only return the object if not modified since this HTTP date (`If-Unmodified-Since`).
    + if_unmodified_since: String
    // The number of bytes to download from `offset` on; 0 downloads up to the end.
    + length: uint
    // The first byte to download.
    + offset: uint
    // Optional raw 32-byte AES-256 customer-provided encryption key (SSE-C).
    + sse_customer_key: String
    // Specific object version id to read (`versionId`).
    + version_id: String
}
```

### GetOptions

Settings for a download or `head_object`.

#### checksum_mode

When true, sends `x-amz-checksum-mode: ENABLED` so S3 returns stored checksum headers.

#### headers

Extra request headers.

#### if_match

Only return the object if its ETag matches (`If-Match`).

#### if_modified_since

Only return the object if modified since this HTTP date (`If-Modified-Since`).

#### if_none_match

Only return the object if its ETag does not match (`If-None-Match`).

#### if_unmodified_since

Only return the object if not modified since this HTTP date (`If-Unmodified-Since`).

#### length

The number of bytes to download from `offset` on; 0 downloads up to the end.

#### offset

The first byte to download.

#### sse_customer_key

Optional raw 32-byte AES-256 customer-provided encryption key (SSE-C).

#### version_id

Specific object version id to read (`versionId`).

```js
// A lifecycle rule for `get_bucket_lifecycle` and `put_bucket_lifecycle`.
+ class LifecycleRule {
    // Abort incomplete multipart uploads after this many days (0 = unset).
    + abort_incomplete_multipart_days: uint
    + enabled: bool
    // Expire current object versions on this ISO-8601 UTC date (e.g. `2027-01-01T00:00:00Z`).
    + expiration_date: String
    // Expire current object versions after this many days (0 = unset).
    + expiration_days: uint
    // Remove expired object delete markers when no versions remain.
    + expired_object_delete_marker: bool
    + id: String
    // Expire noncurrent object versions after this many days (0 = unset).
    + noncurrent_expiration_days: uint
    // Key prefix this rule applies to; empty applies to all objects in the bucket.
    + prefix: String
}
```

### LifecycleRule

A lifecycle rule for `get_bucket_lifecycle` and `put_bucket_lifecycle`.

#### abort_incomplete_multipart_days

Abort incomplete multipart uploads after this many days (0 = unset).

#### expiration_date

Expire current object versions on this ISO-8601 UTC date (e.g. `2027-01-01T00:00:00Z`).

#### expiration_days

Expire current object versions after this many days (0 = unset).

#### expired_object_delete_marker

Remove expired object delete markers when no versions remain.

#### noncurrent_expiration_days

Expire noncurrent object versions after this many days (0 = unset).

#### prefix

Key prefix this rule applies to; empty applies to all objects in the bucket.

```js
// Settings for one page of `list_objects`.
+ class ListOptions {
    // The `next_token` of the previous page, to read the page after it.
    + continuation_token: String
    // Groups keys that contain this after the prefix into `ListPage.prefixes`, like directories, usually `/`. Empty lists every key.
    + delimiter: String
    // The most keys in one page; the server sends at most 1000.
    + max_keys: uint
    // Only keys that start with this.
    + prefix: String
    // Only keys that sort after this one.
    + start_after: String
}
```

### ListOptions

Settings for one page of `list_objects`.

#### continuation_token

The `next_token` of the previous page, to read the page after it.

#### delimiter

Groups keys that contain this after the prefix into `ListPage.prefixes`, like
directories, usually `/`. Empty lists every key.

#### max_keys

The most keys in one page; the server sends at most 1000.

#### prefix

Only keys that start with this.

#### start_after

Only keys that sort after this one.

```js
// One page of keys from `list_objects`, or all of them from `list_all`.
+ class ListPage {
    + next_token: String
    + objects: Array[ObjectInfo]
    // The groups of keys `delimiter` made, each ending in the delimiter, like `photos/`.
    + prefixes: Array[String]
    // Whether more pages follow; pass `next_token` as `continuation_token` to read the next one.
    + truncated: bool
}
```

### ListPage

One page of keys from `list_objects`, or all of them from `list_all`.

#### prefixes

The groups of keys `delimiter` made, each ending in the delimiter, like `photos/`.

#### truncated

Whether more pages follow; pass `next_token` as `continuation_token` to read the next one.

```js
// Settings for `list_parts`.
+ class ListPartsOptions {
    + max_parts: uint
    + part_number_marker: uint
}
```

### ListPartsOptions

Settings for `list_parts`.

```js
// One page of uploaded parts from `list_parts`.
+ class ListPartsPage {
    + next_part_number_marker: uint
    + parts: Array[PartInfo]
    + storage_class: String
    + truncated: bool
}
```

### ListPartsPage

One page of uploaded parts from `list_parts`.

```js
// Settings for `list_multipart_uploads`.
+ class ListUploadsOptions {
    + delimiter: String
    + key_marker: String
    + max_uploads: uint
    + prefix: String
    + upload_id_marker: String
}
```

### ListUploadsOptions

Settings for `list_multipart_uploads`.

```js
// One page of in-progress multipart uploads from `list_multipart_uploads`.
+ class ListUploadsPage {
    + next_key_marker: String
    + next_upload_id_marker: String
    + prefixes: Array[String]
    + truncated: bool
    + uploads: Array[MultipartUploadInfo]
}
```

### ListUploadsPage

One page of in-progress multipart uploads from `list_multipart_uploads`.

```js
// Settings for `list_object_versions`.
+ class ListVersionsOptions {
    + delimiter: String
    + key_marker: String
    + max_keys: uint
    + prefix: String
    + version_id_marker: String
}
```

### ListVersionsOptions

Settings for `list_object_versions`.

```js
// One page of object versions and delete markers from `list_object_versions`.
+ class ListVersionsPage {
    + delete_markers: Array[DeleteMarker]
    + next_key_marker: String
    + next_version_id_marker: String
    + prefixes: Array[String]
    + truncated: bool
    + versions: Array[ObjectVersion]
}
```

### ListVersionsPage

One page of object versions and delete markers from `list_object_versions`.

```js
// An in-progress multipart upload returned by `list_multipart_uploads`.
+ class MultipartUploadInfo {
    + initiated: String
    + key: String
    + storage_class: String
    + upload_id: String
}
```

### MultipartUploadInfo

An in-progress multipart upload returned by `list_multipart_uploads`.

```js
// Push-based streaming uploader; implements `io.Writer` and `io.Closer`.
+ class MultipartWriter is Writer, Closer {
    // Total bytes accepted by `write()`.
    ~ bytes_written: uint
    // ETag of the uploaded object once `finish()` or `close()` succeeds.
    ~ etag: String
    // The underlying `s3.Error` if `write()` or `close()` threw an `io.IoError`.
    ~ last_error: ?(Error)

    // Cancels an unfinished upload and removes any uploaded parts from the server.
    + fn abort() void !Error
    // Implements `io.Closer`. Commits the upload via `finish()` when still open, or aborts if a previous write failed. Does nothing after `finish()` or `abort()`.
    + fn close() void !io:IoError
    // Commits the upload (flushing any remaining buffered bytes) and returns the object's ETag.
    + fn finish() String !Error
    // Appends `data` to the upload stream and returns `data.length`.
    + fn write(data: local &[u8]) uint !io:IoError
}
```

### MultipartWriter

Push-based streaming uploader; implements `io.Writer` and `io.Closer`.

Created by `Client.open_writer`. Writes up to `Config.part_size` bytes stay buffered and
go up in a single `PUT` if `finish()` is called early; larger streams automatically start
a multipart upload and send parts concurrently up to `Config.upload_concurrency`.

```valk
let w = client.open_writer("my-bucket", "out.bin") ! panic(E.message)
defer w.abort() _
w.write(chunk1) ! panic("write failed")
w.write(chunk2) ! panic("write failed")
let etag = w.finish() ! panic(E.message)
```

#### bytes_written

Total bytes accepted by `write()`.

#### etag

ETag of the uploaded object once `finish()` or `close()` succeeds.

#### last_error

The underlying `s3.Error` if `write()` or `close()` threw an `io.IoError`.

#### abort

Cancels an unfinished upload and removes any uploaded parts from the server.

Safe to call in `defer w.abort() _`: does nothing after `finish()` or an earlier `abort()`.

#### close

Implements `io.Closer`. Commits the upload via `finish()` when still open, or aborts if a
previous write failed. Does nothing after `finish()` or `abort()`.

#### finish

Commits the upload (flushing any remaining buffered bytes) and returns the object's ETag.

Aborts the multipart upload automatically if any part or completion fails.

#### write

Appends `data` to the upload stream and returns `data.length`.

Automatically initiates a multipart upload and flushes full parts once `Config.part_size`
bytes have accumulated. Stores the underlying `s3.Error` in `last_error` on failure.

```js
// A key (and optional version id) passed to `delete_object_versions`.
+ class ObjectIdentifier {
    + key: String
    + version_id: String
}
```

### ObjectIdentifier

A key (and optional version id) passed to `delete_object_versions`.

```js
// What is known about a stored object.
+ class ObjectInfo {
    // The `Cache-Control` header stored with the object.
    + cache_control: String
    // Base64 CRC-32 checksum (`x-amz-checksum-crc32`), when returned by the server.
    + checksum_crc32: String
    // Base64 CRC-32C checksum (`x-amz-checksum-crc32c`), when returned by the server.
    + checksum_crc32c: String
    // Base64 SHA-1 checksum (`x-amz-checksum-sha1`), when returned by the server.
    + checksum_sha1: String
    // Base64 SHA-256 checksum (`x-amz-checksum-sha256`), when returned by the server.
    + checksum_sha256: String
    // The `Content-Disposition` header stored with the object.
    + content_disposition: String
    // The `Content-Encoding` header stored with the object.
    + content_encoding: String
    + content_type: String
    // The entity tag, without quotes. For a single upload the hex MD5 of the content; for a multipart upload it ends in `-` and the number of parts.
    + etag: String
    + key: String
    // As the server wrote it: an HTTP date for `head_object`, ISO 8601 in a listing.
    + last_modified: String
    // The user metadata (`x-amz-meta-*` headers), by lowercase name without the prefix.
    + metadata: Map[String]
    // The size in bytes; for a ranged download, the size of the part that was sent.
    + size: uint
    // Server-side encryption algorithm (`x-amz-server-side-encryption`), e.g. `AES256` or `aws:kms`.
    + sse: String
    // KMS key id (`x-amz-server-side-encryption-aws-kms-key-id`), when encrypted with KMS.
    + sse_kms_key_id: String
    + storage_class: String
    // The total size of the object in bytes; for a ranged download (206), parsed from `Content-Range`, otherwise equal to `size`.
    + total_size: uint
    // The object version id (`x-amz-version-id`), when bucket versioning is enabled.
    + version_id: String
}
```

### ObjectInfo

What is known about a stored object.

`head_object` and the downloads fill in everything available from response headers; a listing
fills in `key`, `size`, `etag`, `last_modified` and `storage_class`.

#### cache_control

The `Cache-Control` header stored with the object.

#### checksum_crc32

Base64 CRC-32 checksum (`x-amz-checksum-crc32`), when returned by the server.

#### checksum_crc32c

Base64 CRC-32C checksum (`x-amz-checksum-crc32c`), when returned by the server.

#### checksum_sha1

Base64 SHA-1 checksum (`x-amz-checksum-sha1`), when returned by the server.

#### checksum_sha256

Base64 SHA-256 checksum (`x-amz-checksum-sha256`), when returned by the server.

#### content_disposition

The `Content-Disposition` header stored with the object.

#### content_encoding

The `Content-Encoding` header stored with the object.

#### etag

The entity tag, without quotes. For a single upload the hex MD5 of the content; for a
multipart upload it ends in `-` and the number of parts.

#### last_modified

As the server wrote it: an HTTP date for `head_object`, ISO 8601 in a listing.

#### metadata

The user metadata (`x-amz-meta-*` headers), by lowercase name without the prefix.

#### size

The size in bytes; for a ranged download, the size of the part that was sent.

#### sse

Server-side encryption algorithm (`x-amz-server-side-encryption`), e.g. `AES256` or `aws:kms`.

#### sse_kms_key_id

KMS key id (`x-amz-server-side-encryption-aws-kms-key-id`), when encrypted with KMS.

#### total_size

The total size of the object in bytes; for a ranged download (206), parsed from
`Content-Range`, otherwise equal to `size`.

#### version_id

The object version id (`x-amz-version-id`), when bucket versioning is enabled.

```js
// Walks the objects of a bucket page by page; made by `Client.objects` or `Client.objects_with`.
+ class ObjectIterator {
    // Returns the next object in key order, or `null` after the last one.
    + fn next() ?ObjectInfo !Error
}
```

### ObjectIterator

Walks the objects of a bucket page by page; made by `Client.objects` or `Client.objects_with`.

#### next

Returns the next object in key order, or `null` after the last one.

```js
// Pull-based reader over an S3 object; implements `io.Reader`, `io.Seeker` and `io.Closer`.
+ class ObjectReader is Reader, Seeker, Closer {
    // Whether `close` has been called.
    ~ closed: bool
    // Metadata of the object (fetched when the reader is opened).
    ~ info: ObjectInfo
    // The last `s3.Error` if `read` threw `io.IoError.read`.
    ~ last_error: ?(Error)
    // Total readable bytes in this reader's range.
    ~ length: uint
    // Byte offset from the start of the readable range.
    ~ position: uint

    // Releases the internal buffer and marks the reader closed.
    + fn close() void !io:IoError
    // Reads up to `out.length` bytes into `out` and returns the number of bytes read, or 0 at EOF.
    + fn read(out: local mut &[u8]) uint !io:IoError
    // Moves `position` within the reader's range (`0 ..= length`) and returns the new position.
    + fn seek(offset: int, from: SeekFrom (io.SeekFrom.start)) uint !io:IoError
}
```

### ObjectReader

Pull-based reader over an S3 object; implements `io.Reader`, `io.Seeker` and `io.Closer`.

Created by `Client.open_reader`. Fetches chunks on demand with `If-Match` pinned to the
object's ETag so concurrent overwrites fail instead of returning mixed bytes.

#### closed

Whether `close` has been called.

#### info

Metadata of the object (fetched when the reader is opened).

#### last_error

The last `s3.Error` if `read` threw `io.IoError.read`.

#### length

Total readable bytes in this reader's range.

#### position

Byte offset from the start of the readable range.

#### close

Releases the internal buffer and marks the reader closed.

#### read

Reads up to `out.length` bytes into `out` and returns the number of bytes read, or 0 at EOF.

On S3 or network failure, stores the underlying `s3.Error` in `last_error` and throws `.read`.

#### seek

Moves `position` within the reader's range (`0 ..= length`) and returns the new position.

```js
// One object version returned by `list_object_versions`.
+ class ObjectVersion {
    + etag: String
    + is_latest: bool
    + key: String
    + last_modified: String
    + size: uint
    + storage_class: String
    + version_id: String
}
```

### ObjectVersion

One object version returned by `list_object_versions`.

```js
// One uploaded part returned by `list_parts`.
+ class PartInfo {
    + etag: String
    + last_modified: String
    + part_number: uint
    + size: uint
}
```

### PartInfo

One uploaded part returned by `list_parts`.

```js
// A custom policy condition for `presign_post`.
+ union PostCondition {
    eq(String, String)
    starts_with(String, String)
    content_length_range(uint, uint)
}
```

### PostCondition

A custom policy condition for `presign_post`.

```js
// Settings for `presign_url`.
+ class PresignOptions {
    // Signs the `Content-MD5` header so the client using the URL must send matching content.
    + content_md5: String
    // Signs the `Content-Type` header so the client using the URL must send the same type.
    + content_type: String
    // How long the URL remains valid, from 1 to 604800 seconds (7 days).
    + expires_seconds: uint
    // Additional headers to require and sign (e.g. `x-amz-meta-owner`).
    + headers: Map[String]
    // Additional query parameters to include in the URL and signature.
    + query: Map[String]
    // Overrides the `Cache-Control` response header returned on download.
    + response_cache_control: String
    // Overrides the `Content-Disposition` response header returned on download.
    + response_content_disposition: String
    // Overrides the `Content-Type` response header returned on download.
    + response_content_type: String
    // Presigns access to a specific object version (`versionId`).
    + version_id: String
}
```

### PresignOptions

Settings for `presign_url`.

#### content_md5

Signs the `Content-MD5` header so the client using the URL must send matching content.

#### content_type

Signs the `Content-Type` header so the client using the URL must send the same type.

#### expires_seconds

How long the URL remains valid, from 1 to 604800 seconds (7 days).

#### headers

Additional headers to require and sign (e.g. `x-amz-meta-owner`).

#### query

Additional query parameters to include in the URL and signature.

#### response_cache_control

Overrides the `Cache-Control` response header returned on download.

#### response_content_disposition

Overrides the `Content-Disposition` response header returned on download.

#### response_content_type

Overrides the `Content-Type` response header returned on download.

#### version_id

Presigns access to a specific object version (`versionId`).

```js
// Settings for `presign_post` (browser direct multipart form uploads).
+ class PresignPostOptions {
    // Additional custom policy conditions (such as `starts_with` constraints).
    + conditions: Array[PostCondition]
    // Exact `Content-Type` required and added to `PresignedPost.fields`.
    + content_type: String
    // Prefix match `["starts-with", "$Content-Type", prefix]` (e.g. `"image/"`).
    + content_type_starts_with: String
    // How long the POST policy remains valid, from 1 to 604800 seconds (7 days).
    + expires_seconds: uint
    // Extra exact-match form fields (e.g. `acl`, `Cache-Control`, `success_action_status`) required in the policy and added to `fields`.
    + fields: Map[String]
    // When true, uses `["starts-with", "$key", key]` so the uploader may append a filename suffix.
    + key_starts_with: bool
    // Maximum allowed upload size in bytes; non-zero adds `["content-length-range", min, max]`.
    + max_content_length: uint
    // User metadata (`x-amz-meta-<name>`) required in the policy and added to `fields`.
    + metadata: Map[String]
    // Minimum allowed upload size in bytes when `max_content_length` is set.
    + min_content_length: uint
}
```

### PresignPostOptions

Settings for `presign_post` (browser direct multipart form uploads).

#### conditions

Additional custom policy conditions (such as `starts_with` constraints).

#### content_type

Exact `Content-Type` required and added to `PresignedPost.fields`.

#### content_type_starts_with

Prefix match `["starts-with", "$Content-Type", prefix]` (e.g. `"image/"`).

#### expires_seconds

How long the POST policy remains valid, from 1 to 604800 seconds (7 days).

#### fields

Extra exact-match form fields (e.g. `acl`, `Cache-Control`, `success_action_status`)
required in the policy and added to `fields`.

#### key_starts_with

When true, uses `["starts-with", "$key", key]` so the uploader may append a filename suffix.

#### max_content_length

Maximum allowed upload size in bytes; non-zero adds `["content-length-range", min, max]`.

#### metadata

User metadata (`x-amz-meta-<name>`) required in the policy and added to `fields`.

#### min_content_length

Minimum allowed upload size in bytes when `max_content_length` is set.

```js
// A presigned POST upload target and form fields for direct browser uploads.
+ class PresignedPost {
    // Form fields that must be submitted before the `file` field (`key`, `policy`, `x-amz-algorithm`, `x-amz-credential`, `x-amz-date`, `x-amz-signature`, etc.).
    + fields: Map[String]
    // The raw JSON policy document (before base64 encoding).
    + policy: String
    // The bucket URL to POST `multipart/form-data` to.
    + url: String
}
```

### PresignedPost

A presigned POST upload target and form fields for direct browser uploads.

#### fields

Form fields that must be submitted before the `file` field (`key`, `policy`,
`x-amz-algorithm`, `x-amz-credential`, `x-amz-date`, `x-amz-signature`, etc.).

#### policy

The raw JSON policy document (before base64 encoding).

#### url

The bucket URL to POST `multipart/form-data` to.

```js
// Settings for an upload or a copy.
+ class PutOptions {
    // The `Cache-Control` header stored with the object.
    + cache_control: String
    // Computes and sends an AWS S3 flexible checksum header on uploads.
    + checksum: ChecksumAlgorithm
    // The `Content-Disposition` header stored with the object.
    + content_disposition: String
    // The `Content-Encoding` header stored with the object.
    + content_encoding: String
    // Computes and sends `Content-MD5` on single-part uploads and multipart parts.
    + content_md5: bool
    // The `Content-Type` stored with the object. Empty lets `put_file` guess it from the file extension; the server stores `binary/octet-stream` or similar for the others.
    + content_type: String
    // Other headers to send, such as `x-amz-acl` or custom vendor headers.
    + headers: Map[String]
    // Conditional write: succeed only if the existing object's ETag matches (`If-Match`).
    + if_match: String
    // Conditional write: succeed only if no matching object exists (`If-None-Match`, e.g. `"*"`).
    + if_none_match: String
    // User metadata, sent as `x-amz-meta-<name>` headers. Names are stored in lowercase.
    + metadata: Map[String]
    // Server-side encryption mode (`AES256` or `aws:kms`).
    + sse: ServerSideEncryption
    // Optional raw 32-byte AES-256 customer-provided encryption key (SSE-C).
    + sse_customer_key: String
    // Optional KMS key ID or ARN (`x-amz-server-side-encryption-aws-kms-key-id`); implies `aws:kms`.
    + sse_kms_key_id: String
    // Storage class (`x-amz-storage-class`), e.g. `STANDARD_IA`, `GLACIER`, `INTELLIGENT_TIERING`.
    + storage_class: String
    // Object tags sent inline as `x-amz-tagging`.
    + tagging: Map[String]
}
```

### PutOptions

Settings for an upload or a copy.

#### cache_control

The `Cache-Control` header stored with the object.

#### checksum

Computes and sends an AWS S3 flexible checksum header on uploads.

#### content_disposition

The `Content-Disposition` header stored with the object.

#### content_encoding

The `Content-Encoding` header stored with the object.

#### content_md5

Computes and sends `Content-MD5` on single-part uploads and multipart parts.

#### content_type

The `Content-Type` stored with the object. Empty lets `put_file` guess it from the file
extension; the server stores `binary/octet-stream` or similar for the others.

#### headers

Other headers to send, such as `x-amz-acl` or custom vendor headers.

#### if_match

Conditional write: succeed only if the existing object's ETag matches (`If-Match`).

#### if_none_match

Conditional write: succeed only if no matching object exists (`If-None-Match`, e.g. `"*"`).

#### metadata

User metadata, sent as `x-amz-meta-<name>` headers. Names are stored in lowercase.

#### sse

Server-side encryption mode (`AES256` or `aws:kms`).

#### sse_customer_key

Optional raw 32-byte AES-256 customer-provided encryption key (SSE-C).

#### sse_kms_key_id

Optional KMS key ID or ARN (`x-amz-server-side-encryption-aws-kms-key-id`); implies `aws:kms`.

#### storage_class

Storage class (`x-amz-storage-class`), e.g. `STANDARD_IA`, `GLACIER`, `INTELLIGENT_TIERING`.

#### tagging

Object tags sent inline as `x-amz-tagging`.

```js
// Signs requests with AWS Signature Version 4, in an `Authorization` header, in the query string of a presigned URL, for presigned POST policies, or for `aws-chunked` streaming.
+ class Signer {
    + access_key: String
    + region: String
    + secret_key: String
    + service: String
    // The token of temporary credentials; sent as `x-amz-security-token` when set.
    + session_token: String

    // Returns the canonical request the signature is computed over; for comparing with what a server reports when it rejects a signature.
    + fn canonical_request(method: String, path: String, query: ?Map[String], headers: Map[String], payload_hash: String) String
    // Initializes an `aws-chunked` streaming SigV4 signer (`STREAMING-AWS4-HMAC-SHA256-PAYLOAD`).
    + fn chunk_signer(method: String, path: String, query: ?Map[String], headers: Map[String], decoded_length: uint, unix_seconds: uint) ChunkSigner
    // Returns the query string of a presigned URL, signature included, without the `?`.
    + fn presign(method: String, host: String, path: String, query: ?Map[String], expires_seconds: uint, unix_seconds: uint, headers: ?Map[String] (null)) String
    // Writes the query string of a presigned URL (without `?`) directly into `out` and returns the number of bytes written.
    + fn presign_into(method: String, host: String, path: String, query: ?Map[String], expires_seconds: uint, unix_seconds: uint, out: Writer, headers: ?Map[String] (null)) uint !io:IoError
    // Builds and signs a presigned POST policy (`PresignedPost`) for `bucket` and `key` at `unix_seconds`. Sets `fields` and `policy`; callers (such as `Client.presign_post`) set `url`.
    + fn presign_post(bucket: String, key: String, expires_seconds: uint, unix_seconds: uint, options: ?PresignPostOptions (null)) PresignedPost !Error
    // Returns the `Authorization` header value for a request.
    + fn sign(method: String, path: String, query: ?Map[String], headers: Map[String], payload_hash: String, unix_seconds: uint) String
    // Writes the `Authorization` header value for a request directly into `out` and returns the number of bytes written.
    + fn sign_into(method: String, path: String, query: ?Map[String], headers: Map[String], payload_hash: String, unix_seconds: uint, out: Writer) uint !io:IoError
    // Signs a base64-encoded POST policy document with AWS SigV4 and returns the lowercase hex signature.
    + fn sign_post_policy(policy_base64: local &[u8], unix_seconds: uint) String
}
```

### Signer

Signs requests with AWS Signature Version 4, in an `Authorization` header, in the query
string of a presigned URL, for presigned POST policies, or for `aws-chunked` streaming.

`Client` signs its own requests; a `Signer` is for requests sent another way.

```valk
let signer = s3.Signer { access_key: "AKIA...", secret_key: "...", region: "eu-west-1" }
let headers = Map[String]{ "host" => "my-bucket.s3.eu-west-1.amazonaws.com", "x-amz-content-sha256" => s3.EMPTY_SHA256 }
let auth = signer.sign("GET", "/photo.jpg", null, headers, s3.EMPTY_SHA256, time.unix_ms() / 1000)
```

#### session_token

The token of temporary credentials; sent as `x-amz-security-token` when set.

#### canonical_request

Returns the canonical request the signature is computed over; for comparing with what a
server reports when it rejects a signature.

#### chunk_signer

Initializes an `aws-chunked` streaming SigV4 signer (`STREAMING-AWS4-HMAC-SHA256-PAYLOAD`).

Adds `x-amz-content-sha256`, `x-amz-decoded-content-length`, `content-encoding` (set to
`aws-chunked` if not already present), `x-amz-date`, and `x-amz-security-token` (when set)
to `headers`, and returns a `ChunkSigner` whose `authorization` header is ready to send.

#### presign

Returns the query string of a presigned URL, signature included, without the `?`.

By default only `host` is signed, so whoever holds the URL may send any other header
with it. Pass `headers` to require specific headers (such as `content-type` or
`content-md5`) to match when the URL is used. `query` holds parameters of the request
itself, such as `response-content-type`.

#### presign_into

Writes the query string of a presigned URL (without `?`) directly into `out` and returns
the number of bytes written.

#### presign_post

Builds and signs a presigned POST policy (`PresignedPost`) for `bucket` and `key` at
`unix_seconds`. Sets `fields` and `policy`; callers (such as `Client.presign_post`) set
`url`.

#### sign

Returns the `Authorization` header value for a request.

`path` is the URI-encoded path as sent (see `uri_encode`), `query` the decoded query
parameters, and `headers` the headers to sign, with at least `host`. `x-amz-date`, and
`x-amz-security-token` when there is a session token, are added to `headers`, so send
all of them. `payload_hash` is the hex SHA-256 of the body (see `sha256_hex`),
`UNSIGNED_PAYLOAD`, or `STREAMING_PAYLOAD`.

#### sign_into

Writes the `Authorization` header value for a request directly into `out` and returns the
number of bytes written.

#### sign_post_policy

Signs a base64-encoded POST policy document with AWS SigV4 and returns the lowercase hex
signature.
