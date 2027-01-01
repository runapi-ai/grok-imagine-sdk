# Changelog

## [java/v0.3.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.3.1) - 2027-01-01

### Removed
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [java/v0.3.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.3.0) - 2026-12-21

### Removed
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [js/v0.4.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.4.0) - 2026-12-17

### Removed
- Remove `'spicy'` from the `GrokImagineMotionStyle` TypeScript union type (`'fun' | 'normal'`).
  Migration: Use `'fun'`, `'normal'`, or omit `motion_style`.
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.

## [go/v0.4.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.4.0) - 2026-12-17

### Removed
- Remove the retired enable_safety_checker option from request parameter types and comments.
  Migration: Omit enable_safety_checker from requests; the API silently ignores it for existing callers.


## [python/v0.6.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.6.0) - 2026-11-30

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [python/v0.5.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.5.0) - 2026-11-30

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [python/v0.4.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.4.0) - 2026-11-04

### Breaking
- Require Python 3.10 or newer.
  Migration: Upgrade the Python runtime to 3.10 or newer before installing or upgrading this package.


## [js/v0.3.2](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.3.2) - 2026-10-28

### Changed
- Update development test tooling to Vitest 3 with Vite 6.
- Update development test tooling to Vitest 4.1.11 with Vite 6.4.4.


## [js/v0.3.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.3.1), [go/v0.3.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.3.1) - 2026-10-22

### Changed
- Text-to-image tasks now return two images, so image-to-video index accepts 0 or 1.


## [js/v0.3.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.3.0), [ruby/v0.3.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.3.0), [go/v0.3.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.3.0), [python/v0.3.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.3.0), [java/v0.2.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.2.0) - 2026-09-30

### Changed
- Send request parameters to the service without local validation. Model ids and parameter values the service supports work without an SDK upgrade; static types and enum constants remain for completion.
  Migration: Invalid parameters now fail with the validation error built from the service's 400 response, including its status and message, instead of a validation error raised locally before the request. The error type is unchanged: `ValidationError` in JavaScript, Python, and Ruby, `ValidationException` in Java and PHP, and `ErrValidation` in Go.


## [js/v0.2.17](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.17), [go/v0.2.17](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.17) - 2026-09-28

### Added
- Return usage.cost as a float USD amount on completed async Task query and webhook envelopes.

### Removed
- Remove the public Task billing object from Task envelopes.
  Migration: Read usage.cost on completed Task envelopes. Create, processing, and failed envelopes omit usage.


## [js/v0.2.16](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.16), [ruby/v0.2.17](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.17), [go/v0.2.16](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.16), [python/v0.2.5](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.2.5), [java/v0.1.8](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.8) - 2026-09-04

### Breaking
- Remove source_task_id and mask_indices from the Image 2.0 direct edit request contract.
  Migration: Replace them with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add typed Image 2.0 text-to-image, segment-map, and segment-backed image editing support.
- Accept public image_url inputs for Image 2.0 segment-map requests.

### Changed
- Correct Image 2.0 edit requests to use one to five source_image_urls and an aspect_ratio.

### Deprecated
- Deprecate source_task_id for Image 2.0 segment-map requests.
  Replacement: Send image_url instead; source_task_id remains accepted for compatibility.


## [js/v0.2.15](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.15), [ruby/v0.2.16](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.16), [go/v0.2.15](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.15), [python/v0.2.4](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.2.4), [java/v0.1.7](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.7) - 2026-08-25

### Breaking
- Remove source_task_id and mask_indices from the Image 2.0 direct edit request contract.
  Migration: Replace them with one to five source_image_urls and an aspect_ratio; prompt is optional.

### Added
- Add typed Image 2.0 text-to-image, segment-map, and segment-backed image editing support.
- Accept public image_url inputs for Image 2.0 segment-map requests.

### Changed
- Correct Image 2.0 edit requests to use one to five source_image_urls and an aspect_ratio.

### Deprecated
- Deprecate source_task_id for Image 2.0 segment-map requests.
  Replacement: Send image_url instead; source_task_id remains accepted for compatibility.


## [js/v0.2.14](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.14), [ruby/v0.2.15](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.15), [go/v0.2.14](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.14), [python/v0.2.3](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.2.3), [java/v0.1.6](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.6) - 2026-08-21

### Added
- Add typed Image 2.0 text-to-image, segment-map, and segment-backed image editing support.


## [ruby/v0.2.14](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.14) - 2026-08-18

### Changed
- Allow Ruby clients to install the core SDK release that adds persistent Files and multipart Uploads alongside this model SDK.


## [js/v0.2.13](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.13), [ruby/v0.2.13](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.13), [go/v0.2.13](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.13), [python/v0.2.2](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.2.2) - 2026-08-07

### Changed
- Accept Preview 1080p output and enforce the documented reference image limits.


## [js/v0.2.12](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.12), [ruby/v0.2.12](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.12), [go/v0.2.12](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.12), [python/v0.2.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.2.1), [java/v0.1.5](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.5) - 2026-07-28

### Changed
- Describe supported request fields, validate existing model-specific requirements, and expose video results for upscale responses.


## [go/v0.2.11](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.11) - 2026-07-28

### Added
- Expose persisted billing facts on task responses.

## [js/v0.2.11](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.11) - 2026-07-28

### Added
- Type task billing facts on task responses.

## [ruby/v0.2.11](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.11) - 2026-07-28

### Added
- Expose live pricing through the shared core SDK.


## [python/v0.2.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.2.0) - 2026-07-24

### Added
- Expose shared Files, Account, and Pricing resources plus typed Task Billing Facts through the Provider Client.


## [js/v0.2.10](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.10), [ruby/v0.2.10](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.10), [go/v0.2.10](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.10), [python/v0.1.3](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.1.3), [java/v0.1.4](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.4) - 2026-07-20

### Breaking
- Replace Grok Imagine image-to-video `source_image_urls` with scalar `source_image_url`.
  Migration: Pass the source image as `source_image_url`; keep `reference_image_urls` only for optional Fast reference images.


## [js/v0.2.9](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.9), [ruby/v0.2.9](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.9), [go/v0.2.9](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.9), [python/v0.1.2](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.1.2), [java/v0.1.3](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.3) - 2026-07-17

### Changed
- Add typed Fast text-to-video and image-to-video requests across all SDK languages.
- Add Fast model constraints, reference images, 480p and 720p output, and duration support.

## [js/v0.2.8](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.8), [ruby/v0.2.8](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.8), [go/v0.2.8](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.8), [python/v0.1.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.1.1), [java/v0.1.2](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.2) - 2026-07-16

### Changed
- Add `grok-imagine-video-1.5-preview` to Grok Imagine text-to-video and image-to-video SDK contracts and typed request surfaces.
- Refresh Grok Imagine SDK public READMEs with canonical variant links.

## [js/v0.2.7](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.7), [ruby/v0.2.7](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.7), [go/v0.2.7](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.7) - 2026-07-02

### Fixed
- Request validation now derives allowed values (aspect ratios, output resolutions, formats) from the RunAPI request contract, so valid requests are no longer rejected client-side.
- Corrected field names and widened enum coverage for image generation endpoints.
- Documented reference image URL parameters where supported.

## [java/v0.1.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.1) - 2026-06-25

### Fixed
- Fixed Java retry handling for Retry-After response headers.
- Fixed Java contract validation for action-level conditional rules.
- Refreshed Java SDK metadata for v0.1.1.

## [java/v0.1.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/java%2Fv0.1.0) - 2026-06-24

### Added
- Publish `ai.runapi:runapi-grok-imagine` for Java SDK consumers.
- Include typed Java builders, synchronous client resources, sources, and Javadocs.

## [js/v0.2.6](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.6), [ruby/v0.2.6](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.6), [go/v0.2.6](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.6), [python/v0.1.0](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/python%2Fv0.1.0) - 2026-06-18

### Changed
- Per-method documentation for all resource methods

## [js/v0.2.5](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.5), [ruby/v0.2.5](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.5), [go/v0.2.5](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.5) - 2026-06-01

### Changed
- Align SDK with upstream Input Contract and public API vocabulary changes
- Update endpoint definitions and field constraints

## [js/v0.2.4](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/js%2Fv0.2.4), [ruby/v0.2.4](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/ruby%2Fv0.2.4), [go/v0.2.4](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/go%2Fv0.2.4) - 2026-05-22

### Changed
- Publish JavaScript, Ruby, and Go SDK artifacts for grok-imagine with per-language GitHub release tags.
- Refresh public README metadata.

## [v0.2.3](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/v0.2.3) - 2026-05-22

### Changed
- Publish grok-imagine-sdk v0.2.3 with refreshed README header, package metadata, and current SDK source.

## [v0.2.1](https://github.com/runapi-ai/grok-imagine-sdk/releases/tag/v0.2.1) - 2026-05-19

Initial release.
