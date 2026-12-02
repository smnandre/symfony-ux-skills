# UX Upload Reference

## Contents

- [Configuration](#configuration)
- [Routes](#routes)
- [UploadedFile](#uploadedfile)
- [Server Events](#server-events)
- [Browser](#browser)
- [Form Theme](#form-theme)
- [Storage Backends](#storage-backends)
- [Testing](#testing)

## Configuration

```yaml
# config/packages/ux_upload.yaml (defaults)
ux_upload:
    storage: local                  # local | flysystem
    deployment: single_node         # single_node | distributed
    shared_lock: false              # assert that every node shares one Symfony Lock store
    flysystem_service: null         # required service ID for storage: flysystem
    temp_dir: '%kernel.project_dir%/var/uploads/tmp'
    completed_prefix: '.tmp/completed'
    completed_ttl: 86400            # from the start of assembly, minimum 60 s
    chunk_size: 5M                  # direct-upload threshold and chunk size, 64 KiB to 64 MiB
    parallel_chunks: 3              # 1 to 10
    signature_expiry: 3600          # signed upload URL lifetime
    form_token_ttl: 86400           # capped by the completed expiration
    max_pending_per_owner: 1000
    compression: false
    integrity_algorithm: sha256     # sha256 | sha384 | sha512
    max_size: 100M                  # 0 disables the limit
    allowed_types: []               # empty accepts every type
    allow_anonymous: false
    rate_limiter: null              # Framework rate limiter service ID, applied on initialization
    local_storage:
        directory: '%kernel.project_dir%/var/uploads'
    uploaders: {}
```

Keep `temp_dir` and `local_storage.directory` outside `public/`. Keep `APP_SECRET` stable across nodes and deployments: rotating it invalidates every transfer and form token.

### Distributed

```yaml
ux_upload:
    deployment: distributed
    storage: flysystem
    flysystem_service: uploads.storage
    shared_lock: true               # plus framework.lock on a store shared by all nodes
```

Local storage is rejected in distributed mode.

---

## Routes

With the `/_ux/upload` prefix:

| Request | Purpose |
|---------|---------|
| `POST /_ux/upload` | Direct upload (files up to `chunk_size`) |
| `POST /_ux/upload/init` | Start a chunked session (route `ux_upload_init`) |
| `PUT` signed chunk URLs | Chunks |
| `POST` completion | Assemble and validate |
| `POST /_ux/upload/resume` | Exchange a resume token for a fresh URL |
| `DELETE /_ux/upload/remove` | Delete a completed temporary file (route `ux_upload_remove`) |

---

## UploadedFile

`Symfony\UX\Upload\Upload\UploadedFile` extends `Symfony\Component\HttpFoundation\File\UploadedFile`.

| Method | Reads storage? |
|--------|----------------|
| `getId()`, `getUploaderName()`, `getClientOriginalName()`, `getMimeType()`, `getClientMimeType()`, `getSize()` | No (signed metadata) |
| `getCreatedAt()`, `getExpiresAt()`, `isExpired()`, `getChecksum()`, `getChecksumAlgorithm()` | No |
| `getOwnerId()`, `getTenantId()`, `getFieldName()`, `getStoragePath()` | No (never persist the path) |
| `openStream()` | Yes, streamed (close it) |
| `move($directory, $name)` | Yes, streamed to the target |
| `getPathname()`, `getRealPath()`, `getContent()`, `openFile()`, string cast | Yes, full local copy on first call |
| `delete()` | Deletes the temporary object |

`getMimeType()` and `getClientMimeType()` both return the type detected on the server. `getChecksum()` returns `null` for files above 64 MiB, or when the browser lacks Web Crypto.

---

## Server Events

Order: `UploadStartedEvent`, then `UploadProgressEvent` per stored chunk, then `UploadAssembledEvent`; `UploadFailedEvent` on an unrecoverable error. Namespace `Symfony\UX\Upload\Event\`.

| Event | Exposes |
|-------|---------|
| `UploadStartedEvent` | `getUploadId()`, `getFilename()`, `getFileSize()`, `getMimeType()`, `getTotalChunks()`, `getUploadUrl()`, `getChunkSize()`, `isCompressionEnabled()`, `getParallelChunks()` |
| `UploadProgressEvent` | `getUploadId()`, `getChunkIndex()`, `getTotalChunks()`, `getStoredChunks()`, `getChunkIndices()`, `getPercentComplete()` (keep listeners fast) |
| `UploadAssembledEvent` | `getUpload()`, `setUpload()`, `getMetadata()`; runs before the token is issued |
| `UploadFailedEvent` | `getUploadId()`, `getError()` |

### Content Inspection

```php
use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
use Symfony\UX\Upload\Event\UploadAssembledEvent;
use Symfony\UX\Upload\Exception\ValidationException;

#[AsEventListener(event: UploadAssembledEvent::class, priority: 200)]
final class InspectUpload
{
    public function __invoke(UploadAssembledEvent $event): void
    {
        $stream = $event->getUpload()->openStream();
        try {
            // throw new ValidationException(...) to reject these bytes permanently
        } finally {
            fclose($stream);
        }
    }
}
```

The built-in MIME validation listener runs at priority 255; use a lower priority to see the detected type. `ValidationException` deletes the assembled file and aborts the session; any other exception is transient (chunks are kept for a completion retry). Never create domain records here: the form may still fail.

---

## Browser

### DOM Events

Prefix `symfony--ux-upload--upload:`: `add`, `start`, `init` (`uploadId`, `fileId`, `resumable`), `progress` (`fileId`, `percent`, `speed`), `chunk`, `complete` (`fileId`, `result.token`), `error`, `cancel`, `pause`, `resume`, `retry`, `remove`, `validation-error`.

```javascript
document.addEventListener('symfony--ux-upload--upload:complete', (event) => {
    const { fileId, result } = event.detail;
});
```

While a file uploads, the native input is marked invalid (`setCustomValidity()`), so the browser blocks submission with the `ux_upload.upload_in_progress` message (unless the form has `novalidate`). During submission the form gets `aria-busy="true"` and extra submits are ignored.

### Standalone Uploader

```javascript
import { Uploader, extractFilesFromClipboard } from '@symfony/ux-upload';

const uploader = new Uploader({
    initUrl,                      // required
    directUrl,                    // enables the one-request path
    directUploadThreshold: chunkSize,
    uploader: 'documents',
    csrfToken,
    policyToken,
    credentials: 'same-origin',
    events: {
        onInit(uploadId, file, resumable) {},
        onProgress(uploadId, percent) {},
        onComplete(uploadId, result) {},
    },
});

await uploader.upload(file);
```

Other options: `removeUrl`, `integrityAlgorithm`, `compression`, `headers`, `fetch`, `xhr`. Methods: `cancel(uploadId)`, `suspend(uploadId)`, `pause(uploadId)`, `resume(uploadId)`, `cancelFile(file)`, `remove(token)`. A custom `fetch` without `xhr` loses direct-upload progress.

Resume data in IndexedDB holds a signed token and a file fingerprint, while the file bytes stay on disk.

---

## Form Theme

`@UXUpload/form_theme.html.twig` is enabled automatically. Blocks: `ux_upload_row`, `ux_upload_widget`, `ux_upload_picker`, `ux_upload_item`, `ux_upload_visual`, `ux_upload_progress`, `ux_upload_actions`, `ux_upload_summary`, `ux_upload_client_errors`, `ux_upload_start`.

```twig
{# templates/form/upload_theme.html.twig #}
{% use '@UXUpload/form_theme.html.twig' %}

{% block ux_upload_actions %}
    <div class="document-upload__actions">{{ parent() }}</div>
{% endblock %}
```

Never `{% extends %}`: write `{% use %}`. `widget`, `picker` and `item` carry required hooks; visual, progress, actions, summary and client errors may be empty. Item hooks to keep: `data-ux-upload-item`, `-name`, `-size`, `-status`, `-progress`, `-progress-bar`, `-percent`, `-preview`, `-file-icon`, `-action`.

CSS custom properties: `--ux-upload-accent`, `--ux-upload-accent-strong`, `--ux-upload-bg`, `--ux-upload-bg-muted`, `--ux-upload-text`, `--ux-upload-muted`, `--ux-upload-border`, `--ux-upload-danger`, `--ux-upload-radius`, `--ux-upload-gap` (dark defaults included).

---

## Storage Backends

- `local`: pending sessions in `temp_dir/{uploadId}/`, completed files in `{local_storage.directory}/{completed_prefix}/{expiresAt}-{uploadId}.{ext}`.
- `flysystem`: any `FilesystemOperator` (S3, Azure, GCS) by explicit service ID; no browser-to-cloud presigned uploads; assembly uses a disk-backed stream.
- Custom: extend `Symfony\UX\Upload\Storage\AbstractStorage` (implements `StorageInterface`; add `PrunableStorageInterface` for cleanup). `InMemoryStorage` is the reference implementation and a test double.

Copy final files outside `completed_prefix`: cleanup owns that prefix.

---

## Testing

```php
use Symfony\UX\Upload\Test\UploadedFileFactory;

$upload = new UploadedFileFactory(originalName: 'contract.txt', mimeType: 'text/plain', size: 4)
    ->create(content: 'data');      // non-expired UploadedFile backed by InMemoryStorage
```

- Functional tests (`WebTestCase`, no JavaScript) submit the file itself: `$form['document[document]']->upload($path)`. Use an authenticated user or a test resolver.
- `Symfony\UX\Upload\Test\TestUploadContextResolver` resolves a fixed context (`user-1` by default, or `ownerId:` / `tenantId:`) for token and replay tests.
- Live Components: call `applyUpload()`, assert the getter returns `UploadedFile`, call `clearUpload()`, assert the temporary object is gone.
