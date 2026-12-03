
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// The SHA-256 of an empty body, as lowercase hex.
+ value EMPTY_SHA256 ("e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855")
// The payload hash of a request whose body is not signed.
+ value UNSIGNED_PAYLOAD ("UNSIGNED-PAYLOAD")
```

## Enums for 'main'

```js
// Additional integrity checksum sent with an upload (AWS S3 flexible checksums).
+ enum ChecksumAlgorithm { none, crc32, crc32c, sha256 }
// Whether a server-side copy keeps the source object's metadata or replaces it.
+ enum MetadataDirective { copy, replace }
```

## Functions for 'main'

```js
// Returns the time as `x-amz-date` writes it: `20130524T000000Z`.
+ fn amz_date(unix_seconds: uint) String
// Returns the query parameters encoded and sorted as a signature expects; also a valid query string to send.
+ fn canonical_query(query: Map[String]) String
// Returns the SHA-256 of `data` as lowercase hex, the form a payload hash takes in a signature.
+ fn sha256_hex(data: local &[u8]) String
// Returns `text` percent-encoded the way AWS signatures expect: everything but `A-Z a-z 0-9 - . _ ~` becomes `%XX`, and `/` too unless `keep_slash` is set, as for an object key in a path.
+ fn uri_encode(text: String, keep_slash: bool (false)) String
// Writes `data` percent-encoded as `uri_encode` does into the fixed slice `out` without allocating, and returns the number of bytes written. Throws `invalid` when `out` is too small.
+ fn uri_encode_in(data: local &[u8], out: local mut &[u8], keep_slash: bool (false)) uint !Error
// Writes `data` percent-encoded as `uri_encode` does into `out`, without allocating when `out` is a `ByteBuffer` with enough capacity, and returns the number of bytes written.
+ fn uri_encode_into(data: local &[u8], out: Writer, keep_slash: bool (false)) uint !io:IoError
```

## Classes for 'main'

```js
// A bucket returned by `list_buckets_info` or `head_bucket`.
+ class BucketInfo {
    + creation_date: String
    + name: String
    + region: String
}
```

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
    // Copies an object inside the service with full control over `CopyOptions`, including `metadata_directive` (`copy` or `replace`), `source_version_id`, and conditional headers.
    + fn copy_object_with(from_bucket: String, from_key: String, bucket: String, key: String, options: ?CopyOptions (null)) String !Error
    // Creates a bucket. In regions other than `us-east-1` and `auto`, sends a `LocationConstraint` for the client's region. Throws `response` with `s3_code` `BucketAlreadyOwnedByYou` or `BucketAlreadyExists` when the name is taken.
    + fn create_bucket(bucket: String) void !Error
    // Starts an explicit multipart upload for `key` and returns its `upload_id`.
    + fn create_multipart_upload(bucket: String, key: String, options: ?PutOptions (null)) String !Error
    // Deletes a bucket, which must be empty.
    + fn delete_bucket(bucket: String) void !Error
    // Deletes the object `key` (or a specific `version_id`). Deleting a key that does not exist is not an error.
    + fn delete_object(bucket: String, key: String, version_id: String ("")) void !Error
    // Removes all tags from the object `key` (or a specific `version_id`).
    + fn delete_object_tagging(bucket: String, key: String, version_id: String ("")) void !Error
    // Deletes many object keys or specific versions, up to 1000 per request, and returns any entries the server refused to delete.
    + fn delete_object_versions(bucket: String, objects: Array[ObjectIdentifier]) Array[DeleteFailure] !Error
    // Deletes many objects, up to 1000 per request, and returns the keys that could not be deleted. Keys that do not exist count as deleted.
    + fn delete_objects(bucket: String, keys: Array[String]) Array[DeleteFailure] !Error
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
    // Returns a URL that uploads the object `key` with a `PUT` request without credentials until it expires, at most 7 days (604800 seconds) from now.
    + fn presign_put(bucket: String, key: String, expires_seconds: uint (3600)) String
    // Returns a validated presigned URL for any HTTP `method` (such as `GET`, `PUT`, `HEAD`, `DELETE`), supporting custom query parameters (e.g. `response-content-disposition`) and signed headers (e.g. `content-type`, `content-md5`, `x-amz-meta-*`).
    + fn presign_url(method: String, bucket: String, key: String, options: ?PresignOptions (null)) String !Error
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
    // Replaces the credentials used to sign future requests without dropping the client's connection pool. Pass empty strings for all three to send requests unsigned.
    + fn set_credentials(access_key: String, secret_key: String, session_token: String ("")) void !Error
    // Uploads one part (`part_number` in `1 ..= 10000`) of an explicit multipart upload and returns the `CompletedPart` to pass to `complete_multipart_upload`.
    + fn upload_part(bucket: String, key: String, upload_id: String, part_number: uint, data: local &[u8], options: ?PutOptions (null)) CompletedPart !Error
    // Copies a byte range (or whole object) from `from_bucket`/`from_key` into one part (`part_number` in `1 ..= 10000`) of an in-progress multipart upload (`UploadPartCopy`).
    + fn upload_part_copy(from_bucket: String, from_key: String, bucket: String, key: String, upload_id: String, part_number: uint, options: ?CopyPartOptions (null)) CompletedPart !Error
}
```

```js
// One uploaded part passed to `complete_multipart_upload`.
+ class CompletedPart {
    // Optional base64 CRC-32 checksum of the part (when using `ChecksumAlgorithm.crc32`).
    + checksum_crc32: String
    // Optional base64 CRC-32C checksum of the part (when using `ChecksumAlgorithm.crc32c`).
    + checksum_crc32c: String
    // Optional base64 SHA-256 checksum of the part (when using `ChecksumAlgorithm.sha256`).
    + checksum_sha256: String
    // ETag returned by `upload_part` or `upload_part_copy`.
    + etag: String
    // 1-based part number (1..=10000).
    + part_number: uint
}
```

```js
// The settings of a `Client`.
+ class Config {
    // The access key id; empty sends requests unsigned.
    + access_key: String
    // A PEM file with the certificate authority to check the server against, for a self-signed certificate.
    + ca_file: ?String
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

```js
// Settings for `copy_object_with` and `copy_object_multipart`.
+ class CopyOptions {
    // The `Content-Type` of the destination when `metadata_directive` is `replace`.
    + content_type: String
    // Extra headers such as `x-amz-storage-class`, `x-amz-acl`, `Cache-Control`.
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
    // Specific version id of the source object to copy.
    + source_version_id: String
}
```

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
    // Specific version id of the source object to copy.
    + source_version_id: String
}
```

```js
// A key that `delete_objects` or `delete_object_versions` could not delete, with the server's error code and message.
+ class DeleteFailure {
    + code: String
    + key: String
    + message: String
    + version_id: String
}
```

```js
// A delete marker returned by `list_object_versions`.
+ class DeleteMarker {
    + is_latest: bool
    + key: String
    + last_modified: String
    + version_id: String
}
```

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

```js
// Settings for a download or `head_object`.
+ class GetOptions {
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
    // Specific object version id to read (`versionId`).
    + version_id: String
}
```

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

```js
// Settings for `list_parts`.
+ class ListPartsOptions {
    + max_parts: uint
    + part_number_marker: uint
}
```

```js
// One page of uploaded parts from `list_parts`.
+ class ListPartsPage {
    + next_part_number_marker: uint
    + parts: Array[PartInfo]
    + storage_class: String
    + truncated: bool
}
```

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

```js
// An in-progress multipart upload returned by `list_multipart_uploads`.
+ class MultipartUploadInfo {
    + initiated: String
    + key: String
    + storage_class: String
    + upload_id: String
}
```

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

```js
// A key (and optional version id) passed to `delete_object_versions`.
+ class ObjectIdentifier {
    + key: String
    + version_id: String
}
```

```js
// What is known about a stored object.
+ class ObjectInfo {
    // The `Cache-Control` header stored with the object.
    + cache_control: String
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
    + storage_class: String
    // The total size of the object in bytes; for a ranged download (206), parsed from `Content-Range`, otherwise equal to `size`.
    + total_size: uint
    // The object version id (`x-amz-version-id`), when bucket versioning is enabled.
    + version_id: String
}
```

```js
// Walks the objects of a bucket page by page; made by `Client.objects` or `Client.objects_with`.
+ class ObjectIterator {
    // Returns the next object in key order, or `null` after the last one.
    + fn next() ?ObjectInfo !Error
}
```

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

```js
// One uploaded part returned by `list_parts`.
+ class PartInfo {
    + etag: String
    + last_modified: String
    + part_number: uint
    + size: uint
}
```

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

```js
// Settings for an upload or a copy.
+ class PutOptions {
    // Computes and sends an AWS S3 flexible checksum header on uploads.
    + checksum: ChecksumAlgorithm
    // Computes and sends `Content-MD5` on single-part uploads and multipart parts.
    + content_md5: bool
    // The `Content-Type` stored with the object. Empty lets `put_file` guess it from the file extension; the server stores `binary/octet-stream` or similar for the others.
    + content_type: String
    // Other headers to send, such as `Cache-Control`, `Content-Disposition`, `x-amz-acl` or `x-amz-storage-class`.
    + headers: Map[String]
    // Conditional write: succeed only if the existing object's ETag matches (`If-Match`).
    + if_match: String
    // Conditional write: succeed only if no matching object exists (`If-None-Match`, e.g. `"*"`).
    + if_none_match: String
    // User metadata, sent as `x-amz-meta-<name>` headers. Names are stored in lowercase.
    + metadata: Map[String]
}
```

```js
// Signs requests with AWS Signature Version 4, in an `Authorization` header or in the query string of a presigned URL.
+ class Signer {
    + access_key: String
    + region: String
    + secret_key: String
    + service: String
    // The token of temporary credentials; sent as `x-amz-security-token` when set.
    + session_token: String

    // Returns the canonical request the signature is computed over; for comparing with what a server reports when it rejects a signature.
    + fn canonical_request(method: String, path: String, query: ?Map[String], headers: Map[String], payload_hash: String) String
    // Returns the query string of a presigned URL, signature included, without the `?`.
    + fn presign(method: String, host: String, path: String, query: ?Map[String], expires_seconds: uint, unix_seconds: uint, headers: ?Map[String] (null)) String
    // Returns the `Authorization` header value for a request.
    + fn sign(method: String, path: String, query: ?Map[String], headers: Map[String], payload_hash: String, unix_seconds: uint) String
}
```
