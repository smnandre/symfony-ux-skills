# UX Image Providers

## Contents

- [Parameter Mapping](#parameter-mapping)
- [Formats and Negotiation](#formats-and-negotiation)
- [Cloudflare](#cloudflare)
- [Cloudinary](#cloudinary)
- [Imagor](#imagor)
- [imgix](#imgix)
- [IPX](#ipx)
- [KeyCDN](#keycdn)
- [Custom Provider](#custom-provider)

## Parameter Mapping

| `ImageTransformation` | Cloudflare | Cloudinary | imgix | IPX | KeyCDN |
|-----------------------|------------|------------|-------|-----|--------|
| `width` | `width` | `w` | `w` | `w` (or `s_WxH` with height) | `width` |
| `height` | `height` | `h` | `h` | `h` | `height` |
| `format` | `format` | `f` | `fm` | `f` | `format` |
| auto format | `format=auto` | `f_auto` | `auto=format` | `f_auto` | none |
| `quality` | `quality` | `q` | `q` | `q` | `quality` |
| `fit: cover` | `fit=cover` | `c_fill` | `fit=crop` | `fit_cover` | `fit=cover` |
| `fit: contain` | `fit=contain` | `c_fit` | `fit=clip` | `fit_inside` | `fit=contain` |

Imagor uses path segments instead (see below).

## Formats and Negotiation

| Provider | Formats | Negotiates? |
|----------|---------|-------------|
| Cloudflare | avif, webp, jpeg, png | Yes |
| Cloudinary | avif, webp, jpeg, png | Yes |
| imgix | avif, webp, jpeg, png | Yes |
| IPX | avif, webp, jpeg, png | Yes (sends `Vary: Accept`) |
| Imagor | avif, webp, jpeg, png | No (depends on server flags) |
| KeyCDN | webp, jpeg, png | No, and no AVIF |

For providers without format negotiation, use `ux_picture()`.

---

## Cloudflare

```bash
composer require symfony/ux-cloudflare-image
UX_IMAGE_DSN=cloudflare://cdn.example.com
```

The host is the domain proxied by your zone, serving the originals. Enable Image Transformations on the zone first; `/cdn-cgi/image/` URLs fail otherwise. Keep transformations restricted to the zone's own origin.

Operations: `gravity`, `dpr`, `rotate`, `trim`, `blur`, `brightness`, `contrast`, `gamma`, `saturation`, `sharpen`, `background`, `border`, `anim`, `metadata`, `onerror`, `compression`.

## Cloudinary

```bash
composer require symfony/ux-cloudinary-image
UX_IMAGE_DSN=cloudinary://my-cloud?origin=https://example.com
```

- With `origin`: fetch delivery, every `src` is appended to `origin`. Clear "Fetched URL" in the account's Restricted media types (Cloudinary ticks it after 7 days without fetch), and restrict the allowed fetch domains to your origin.
- Without `origin`: upload delivery, `src` is a public ID (no leading slash); use an auto-upload mapping to keep your paths.

Signed URLs (Strict transformations):

```bash
# .env.prod
CLOUDINARY_API_SECRET="<override me>"
UX_IMAGE_DSN=cloudinary://my-cloud?origin=https://example.com&api_secret=${CLOUDINARY_API_SECRET}
# .env.prod.local
CLOUDINARY_API_SECRET=the-api-secret
```

The API secret also grants full API access: keep it out of committed files.

Operations (Cloudinary short names): `a`, `b`, `bo`, `co`, `d`, `dpr`, `e`, `fl`, `g`, `o`, `r`, `t`, `x`, `y`, `z`. Values exclude `/` and `,`, and may contain `:` (`{e: 'sharpen:100'}`).

## Imagor

```bash
composer require symfony/ux-imagor-image
UX_IMAGE_DSN=imagor://images.example.com?origin=https%3A%2F%2Fexample.com&sign_key=your-secret
```

`origin` is the source base URL (without it, `src` is a loader key). Ports and a reverse-proxy path prefix are kept; `secure=false` for local HTTP. `sign_key` must match `IMAGOR_SECRET` (`signer=sha1`, `sign_truncate=0` by default; `sha256`, `sha512` supported). Without a key, URLs use `unsafe` and require unsafe mode: keep `IMAGOR_UNSAFE` off in production. URL-encode DSN values.

Dimensions become `WIDTHxHEIGHT` (`0` when unspecified); cover is a centered crop, contain is `fit-in` capped at the original size.

Operations: `background_color`, `blur`, `brightness`, `contrast`, `crop`, `dpi`, `fill`, `focal`, `grayscale`, `hue`, `no_upscale`, `page`, `rgb`, `rotate`, `round_corner`, `saturation`, `sharpen`, `strip_exif`, `strip_metadata`. `grayscale`, `no_upscale`, `strip_exif`, `strip_metadata` take booleans; others take numbers or strings (`crop: '10,20,200,150'`).

## imgix

```bash
composer require symfony/ux-imgix-image
UX_IMAGE_DSN=imgix://my-source.imgix.net
```

With a Web Folder source, `src` stays your path; with a storage source (S3), `src` is the object path. Secure URLs:

```bash
# .env.prod
IMGIX_SIGN_KEY="<override me>"
UX_IMAGE_DSN=imgix://my-source.imgix.net?sign_key=${IMGIX_SIGN_KEY}
```

Operations: `auto`, `bg`, `blur`, `border`, `bri`, `con`, `crop`, `dpr`, `exp`, `fill`, `fill-color`, `flip`, `fp-x`, `fp-y`, `fp-z`, `gam`, `high`, `invert`, `monochrome`, `orient`, `pad`, `rect`, `rot`, `sat`, `sepia`, `shad`, `sharp`, `trim`, `usm`, `vib`. An `auto` operation (`compress`) is joined to `auto=format`.

## IPX

```bash
composer require symfony/ux-ipx-image
UX_IMAGE_DSN=ipx://images.example.com             # HTTPS; port and path optional
```

Self-hosted (sharp), reads `/<modifiers>/<image path>`. No URL signing: restrict `IPX_ALLOWED_MODIFIERS` to what you use. It does not store variants, so cache it behind a reverse proxy or CDN (`IPX_FS_MAX_AGE` raises the default `max-age=60`).

```yaml
# compose.yaml
services:
    ipx:
        image: node:26-alpine
        command: npx --yes ipx@4 serve
        environment:
            IPX_FS_DIR: /srv/public
            IPX_ALLOWED_MODIFIERS: width,height,resize,fit,format,quality
        volumes:
            - ./public:/srv/public:ro
```

```yaml
# compose.override.yaml (dev): the Symfony CLI exposes IPX_HOST / IPX_PORT
services:
    ipx:
        ports: [3000]
```

```bash
# .env.dev
UX_IMAGE_DSN=ipx://${IPX_HOST}:${IPX_PORT}?secure=false
```

In production publish it on `127.0.0.1:3000:3000` behind the reverse proxy.

Operations: `animated`, `autoorient`, `background`, `blur`, `brightness`, `clahe`, `dilate`, `enlarge`, `erode`, `extend`, `extract`, `flatten`, `flip`, `flop`, `gamma`, `grayscale`, `hue`, `kernel`, `lightness`, `linear`, `median`, `modulate`, `negate`, `normalize`, `opacity`, `position`, `rotate`, `saturation`, `sharpen`, `threshold`, `tint`, `trim`, `unflatten`. Join arguments with `_` (`extract: '0_0_800_450'`), `true` for no-argument operations.

## KeyCDN

```bash
composer require symfony/ux-keycdn-image
UX_IMAGE_DSN=keycdn://myzone.kxcdn.com
```

Signed requests (Secure Token): add `secure_token=...` to the DSN, keeping the key in `.env.prod.local`.

Operations: `position`, `enlarge`, `trim`, `crop`, `bg`, `rotate`, `flip`, `flop`, `sharpen`, `blur`, `gamma`, `grayscale`, `progressive`, `lossless`, `metadata`.

---

## Custom Provider

Implement `Symfony\UX\Image\Provider\ProviderInterface`, and a factory implementing `ProviderFactoryInterface` (extend `AbstractProviderFactory` for scheme matching). Declare DSN options in `configureOptions()` (OptionsResolver) and read them with `resolveOptions()`. Register the factory:

```yaml
# config/services.yaml
services:
    App\Image\MyCdnProviderFactory:
        tags:
            - { name: 'ux_image.provider_factory', provider: 'mycdn' }
```

`provider` is both the DSN scheme and the `operations` key; it is what validates the `operations` keys.
