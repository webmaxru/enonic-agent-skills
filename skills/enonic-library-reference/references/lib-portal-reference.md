# lib-portal API Reference

> Source: https://developer.enonic.com/docs/xp/7.x/api/lib-portal

**Import:** `import portalLib from '/lib/xp/portal';`
**Gradle:** `include "com.enonic.xp:lib-portal:${xpVersion}"`

## Functions

### assetUrl

Generates URL to a static file. *(Deprecated in XP 7.15.0 — use lib-asset or lib-static instead)*

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| path | string | yes | Path to the asset |
| application | string | no | Other application to reference; defaults to current |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### attachmentUrl

Generates URL to an attachment. Looks up by `name` if given (error if not found), otherwise by `label` (first match; error if none). If both are empty, works only for binary content with an attachment.

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | no | Id of the content with the attachment |
| path | string | no | Path to the content with the attachment |
| name | string | no | Unique attachment name |
| label | string | no | Attachment label (default `source`) |
| download | boolean | no | Set the disposition header to attachment (default `false`) |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### componentUrl

Generates URL to a page component.

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | no | Id of the page |
| path | string | no | Path of the page |
| component | string | no | Path of the component; defaults to the current path |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### getComponent

Returns the current component in the execution context. Call from a layout or part controller.

**Returns:** `object` — Component as JSON with `path`, `type`, `descriptor`, `config`, `regions`.

### getContent

Returns the current content in the execution context. Call from a page, layout, or part controller.

**Returns:** `object` — Content as JSON.

### getIdProviderKey

Returns the key of the ID provider in the current execution context.

**Returns:** `string` — ID provider key.

### getMultipartForm

Returns a JSON containing multipart items. Returns `undefined` if not a multipart request.

**Returns:** `object` — Multipart form items.

### getMultipartItem

Returns a named multipart item. Returns `undefined` if not found.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| name | string | yes | Name of multipart item |
| index | number | no | Zero-based index for same-name items |

**Returns:** `object` — `{ name, fileName, contentType, size }`.

### getMultipartStream

Returns a data stream for a named multipart item.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| name | string | yes | Name of multipart item |
| index | number | no | Zero-based index for same-name items |

**Returns:** `stream`

### getMultipartText

Returns the multipart item data as text.

**Parameters:**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| name | string | yes | Name of multipart item |
| index | number | no | Zero-based index for same-name items |

**Returns:** `string`

### getSite

Returns the parent site of a content (call from page/layout/part controller).

**Returns:** `object` — Site as JSON.

### getSiteConfig

Returns configuration of the parent site for the current application.

**Returns:** `object` — Site configuration as JSON.

### idProviderUrl

Generates URL to an ID provider.

**Parameters (object, optional):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| idProvider | string | no | ID provider key; defaults to the one in the current execution context |
| contextPath | string | no | `vhost` (default, uses vhost target path) or `relative` to the current path |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### imagePlaceholder

Generates URL of an image placeholder with specified size.

**Parameters:** `{ width: number, height: number }` — Input parameters.
**Returns:** `string` — Placeholder image URL (base64 data URI).

### imageUrl

Generates URL to an image.

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | yes | Id of the image content |
| path | string | no | Path to the image; not used if `id` is set |
| scale | string | yes | `width(px)`, `height(px)`, `block(width,height)`, or `square(px)` |
| quality | number | no | JPEG quality 0–100 (default `85`) |
| background | string | no | Background color |
| format | string | no | Image format |
| filter | string | no | Filters, e.g. `blur(3)`, `grayscale()`, `rounded(5)` |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### loginUrl

Generates URL to the login endpoint of an ID provider.

**Parameters (object, optional):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| idProvider | string | no | ID provider key; defaults to the one in the current execution context |
| redirect | string | no | URL to redirect to afterwards |
| contextPath | string | no | `vhost` (default, uses vhost target path) or `relative` to the current path |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### logoutUrl

Generates URL to the logout endpoint of the current ID provider.

**Parameters (object, optional):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| redirect | string | no | URL to redirect to afterwards |
| contextPath | string | no | `vhost` (default, uses vhost target path) or `relative` to the current path |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### pageUrl

Generates URL to a content page.

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| id | string | no | Content id; if set, `path` is not used |
| path | string | no | Content path; relative paths resolve against the current context |
| type | string | no | `server` (server-relative, default) or `absolute` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### processHtml

Resolves internal links to images and content items in HTML text, replacing them with correct URLs. Also processes embedded macros.

**Parameters:** `{ value: string, type?: 'server' | 'absolute', imageWidths?: number[], imageSizes?: string }` — Input parameters.

- `imageWidths` *(XP 7.7.0+)*: Comma-separated list of image widths. Adds `srcset` attribute to `<img>` tags.
- `imageSizes` *(XP 7.8.0+)*: Specifies image width depending on browser dimensions. Format: `(media-condition) width`, comma-separated for multiple sizes.

**Returns:** `string` — Processed HTML.

### sanitizeHtml

Sanitizes an HTML string by stripping potentially unsafe tags and attributes. Use to protect against XSS.

**Parameters:**

| Name | Type | Description |
|------|------|-------------|
| html | string | HTML string to sanitize |

**Returns:** `string` — Sanitized HTML.

### serviceUrl

Generates URL to a service.

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| service | string | yes | Service name |
| application | string | no | Other application to reference; defaults to current |
| type | string | no | `server` (server-relative, default), `absolute`, or `websocket` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.

### url

Generates URL to a resource.

**Parameters (object):**

| Name | Type | Required | Description |
|------|------|----------|-------------|
| path | string | yes | Path of the resource |
| type | string | no | `server` (server-relative, default), `absolute`, or `websocket` |
| params | object | no | Custom parameters appended to the URL |

**Returns:** `string` — Generated URL.
