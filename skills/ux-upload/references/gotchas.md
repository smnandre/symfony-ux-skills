# UX Upload Gotchas & Debugging

## Installation

### Every Upload Is Refused for Visitors

The default policy needs an owner or tenant. An anonymous visitor needs more than a firewall to be identified. Log in, add a session `UploadContextResolverInterface`, or set `allow_anonymous: true` together with a `rate_limiter`.

### Routes Missing or Direct Upload 404

The bundle has no Flex recipe: import `@UXUploadBundle/config/routes.php` yourself and keep `trailing_slash_on_root: false` so `POST /_ux/upload` keeps a slash-free path.

```bash
php bin/console debug:router ux_upload_init
php bin/console debug:router ux_upload_remove
php bin/console debug:config ux_upload
```

### The Field Looks Unstyled

The stylesheet loads once you enable it in `assets/controllers.json`. Until then, your own form theme applies and the native input keeps working.

---

## Limits

### Direct Uploads Fail Without Falling Back to Chunks

Files up to `chunk_size` (5 MiB by default) go in one multipart POST. Only an explicit HTTP 413 switches to chunks. When PHP silently discards a too-large body, the client receives something other than a 413. Set `upload_max_filesize` at least to `chunk_size` and `post_max_size` above it, or lower `chunk_size`.

### Chunks Rejected by the Proxy

Proxy body limits and timeouts apply to every chunk. Allow one chunk plus protocol overhead, and a timeout for the slowest expected chunk.

### `InvalidOptionsException` on a Field Limit

A field can only narrow its uploader. A `max_size` above the uploader limit ("cannot exceed the ... uploader limit") or an `allowed_types` entry the uploader refuses ("is not allowed by the ... uploader policy") throws when the form is built. Raise the uploader instead.

### Not for Multi-Gigabyte Ingestion

There are no presigned browser-to-cloud uploads. Use the provider's native multipart flow for very large files.

---

## Form Values

### "The uploaded file reference is invalid or has expired."

Check `form_token_ttl` and `completed_ttl`, a stable `APP_SECRET`, the same owner/tenant as when uploading, the field's named uploader, and that field limits still accept the file.

### `openStream()` Fails After a Valid Submission

Token resolution trusts the signature and skips storage. The file may have been removed by cleanup, the widget's Remove action, a provider lifecycle rule, or your own `delete()`. Keep lifecycle rules longer than `completed_ttl`.

### Second Submission Fails After the First Succeeded

The first request called `delete()`. Remove that call: persist idempotently on `getId()` and let cleanup expire the file.

### `$request->files` Is Empty

With JavaScript, the bytes were already uploaded; read `$form->get('field')->getData()`.

### Slow Submissions With Remote Storage

`File` and `Image` constraints, `getPathname()`, `getContent()` and the dev profiler download the whole file. Prefer metadata getters, `openStream()` or `move()`, and the uploader's `allowed_types` and `max_size` over `File` constraints.

---

## Live Components

- The target property must be a nullable string `#[LiveProp]` with `#[UploadTarget]`; otherwise `applyUpload()` ignores it.
- Invalid, expired, cross-owner, cross-tenant or cross-uploader tokens are ignored silently.
- Do not wrap the field in `data-live-ignore`: the re-rendered field restores or clears the upload UI.
- `clearUpload()` leaves application-owned files alone and deletes only the temporary file.

---

## Production

- Schedule `ux:upload:cleanup --age=24h` (`--age` only covers interrupted pending sessions; completed files expire by the timestamp in their name).
- Share `APP_SECRET`, temporary storage (Flysystem) and the Lock store across nodes; set `deployment: distributed` and `shared_lock: true`.
- Keep temporary directories out of `public/`; never serve a temporary path directly.
- Never log signed URLs or tokens: they are bearer credentials.
- Capacity estimate: active files x `parallel_chunks` x `chunk_size`, plus overhead.
- Cleanup has no batching; for huge remote prefixes add a paginated worker or a provider lifecycle rule longer than `completed_ttl`.

---

## Debugging

```bash
php bin/console debug:container 'Symfony\UX\Upload\Storage\StorageInterface'
php bin/console debug:container uploads.storage      # your flysystem_service
php bin/console ux:upload:cleanup --age=24h -vv
```

In the browser Network panel, follow initialization, chunk `PUT`s, the completion `POST`, resume requests and the remove `DELETE`. A failing remove usually means a missing completed token, missing cookies or authorization headers, an invalid CSRF header, a different upload context, or a proxy/CORS rule blocking `DELETE`.
