# Embedrive Core: Roadmap

The goal is to ship **`Embedrive.Core` v0.1.0 on NuGet**, with a local disk provider. Milestones are done in order; there are no fixed dates.

Each milestone below maps to a GitHub Milestone, and each item to a GitHub Issue.
Labels used: `type:feature`, `type:chore`, `type:docs`, `type:test`, `area:core`, `area:local-disk`, `area:ci`, `good first issue`.

---

## Milestone 1: Foundation

Set up the project and define the core contracts.

1. **Set up shared build settings**
   Add `Directory.Build.props` with nullable reference types enabled, warnings as errors, latest C# language version and shared package metadata.
   Labels: `type:chore`, `area:core`

2. **Add CI with GitHub Actions**
   Build and run tests on every push and pull request (Linux and Windows).
   Labels: `type:chore`, `area:ci`, `good first issue`

3. **Define the `IFileStorage` interface**
   Async methods for: upload (stream), open read, delete file, create folder, delete folder (recursive flag), list folder, move, copy, exists, get info. All take a `CancellationToken`.
   Labels: `type:feature`, `area:core`

4. **Define the models**
   `StorageEntry` (name, path, is folder, size, created/modified dates, content type) and listing results.
   Labels: `type:feature`, `area:core`

5. **Safe path handling (`StoragePath`)**
   Normalize separators, reject `..`, absolute paths, invalid characters and empty segments. Guarantee every resolved path stays inside the root. Full unit test coverage, including traversal attack cases.
   Labels: `type:feature`, `area:core`, `type:test`

6. **Error model**
   Clear exceptions: `StorageNotFoundException`, `StorageAlreadyExistsException`, `InvalidStoragePathException`.
   Labels: `type:feature`, `area:core`

## Milestone 2: Local disk provider

Implement `IFileStorage` on the local file system.

7. **Upload files (`LocalDiskStorage`)**
   Stream to disk without buffering the whole file, with an `overwrite` option. Write to a temporary file first and rename it at the end, so a failed upload never leaves a half-written file.
   Labels: `type:feature`, `area:local-disk`

8. **Download files**
   `OpenReadAsync` returns a readable stream.
   Labels: `type:feature`, `area:local-disk`

9. **Delete files and folders**
   Recursive deletion of folders must be explicit.
   Labels: `type:feature`, `area:local-disk`

10. **Create and list folders**
    Listing returns files and sub-folders with their metadata.
    Labels: `type:feature`, `area:local-disk`

11. **Move, rename and copy**
    For both files and folders, with an `overwrite` option.
    Labels: `type:feature`, `area:local-disk`

12. **Exists and metadata**
    Size, created/modified dates, content type.
    Labels: `type:feature`, `area:local-disk`

13. **Integration tests for the local disk provider**
    Use temporary directories. Cover every operation and its error cases.
    Labels: `type:test`, `area:local-disk`

## Milestone 3: Extensibility and developer experience

Make the library pleasant to use and ready for other providers.

14. **Dependency injection registration**
    `services.AddEmbedrive(o => o.UseLocalDisk(rootPath))`, with options validation at startup.
    Labels: `type:feature`, `area:core`

15. **Scoped storage (`ForRoot`)**
    `storage.ForRoot("users/42")` returns an `IFileStorage` confined to that sub-folder. This is the building block for per-user spaces. It contains no permission logic.
    Labels: `type:feature`, `area:core`

16. **Optional file validation**
    An `IFileValidator` hook plus a built-in validator for maximum size and allowed extensions. Off by default.
    Labels: `type:feature`, `area:core`

17. **Content type detection**
    Detect the MIME type from the file extension.
    Labels: `type:feature`, `area:core`, `good first issue`

18. **Large files and cancellation tests**
    Verify that multi-GB uploads stream with flat memory use, and that cancelling stops cleanly without leaving partial files.
    Labels: `type:test`, `area:local-disk`

19. **Shared provider test suite**
    Abstract test class that any future provider (S3, Azure) can reuse to prove it behaves the same way.
    Labels: `type:test`, `area:core`

## Milestone 4: v0.1.0 release

Polish, document and publish.

20. **XML documentation for the public API**
    Labels: `type:docs`, `area:core`

21. **Sample console app**
    `samples/Embedrive.Samples.Console` showing the main operations.
    Labels: `type:docs`, `good first issue`

22. **NuGet packaging**
    Package ID `Embedrive.Core`, icon, README in the package, SourceLink, symbols package.
    Labels: `type:chore`, `area:ci`

23. **Release workflow**
    Publish to NuGet automatically when a `v*` tag is pushed.
    Labels: `type:chore`, `area:ci`

24. **Community files**
    `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, issue templates (bug report, feature request) and a pull request template.
    Labels: `type:docs`, `good first issue`

25. **Release v0.1.0**
    Changelog, Git tag, GitHub release notes, NuGet publish.
    Labels: `type:chore`

---

## After v0.1.0

- **Providers:** Amazon S3 (and S3-compatible servers), Azure Blob Storage. Both are developed and tested for free against local emulators, with no cloud account needed:
  - **S3:** a self-hosted S3-compatible server in Docker, such as SeaweedFS or RustFS. (MinIO is no longer maintained, so it is not used.)
  - **Azure Blob:** Azurite, Microsoft's free open-source Azure Storage emulator.
- **`embedrive-api`:** ASP.NET Core microservice with REST endpoints, API keys with scopes, signed URLs, optional JWT validation (Keycloak, Auth0), per-user permissions, quotas, RabbitMQ events (Kafka later)
- **`embedrive-ui`:** Angular file manager with runtime `config.json` and optional OIDC login
- **One-command demo:** `docker compose up` with the API, UI, an S3-compatible server, RabbitMQ and an optional Keycloak profile
- **Later features:** thumbnails, search, recycle bin, versioning, activity log
