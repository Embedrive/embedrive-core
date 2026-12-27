# Embedrive Core

[![CI](https://github.com/Embedrive/embedrive-core/actions/workflows/ci.yml/badge.svg)](https://github.com/Embedrive/embedrive-core/actions/workflows/ci.yml)

**A simple, extensible .NET library for managing files and folders, starting with local disk storage.**

> ⚠️ **Status: early development.** The API below is the planned design and may change before `v0.1.0`.

---

## Why Embedrive?

Almost every application ends up needing file handling: profile pictures, invoices, attachments, exports, user documents. And almost every team rebuilds it from scratch, one more time:

- writing upload and download endpoints,
- making sure a user can't escape their folder with tricks like `../../etc/passwd`,
- streaming large files without loading them into memory,
- organizing files into folders,
- and later rewriting everything when they move from local disk to the cloud.

It's boring, it's easy to get subtly wrong, and it isn't what your product is actually about.

**Embedrive is the "embeddable drive" for your software.** Think of it as a self-hosted Google Drive built *for developers*: a building block you plug into your own app, not a finished product for end users.

The full Embedrive project is made of three parts:

| Part | Repo | What it does |
|---|---|---|
| **Core library** | `embedrive-core` (this repo) | File and folder operations behind one clean interface. Use it directly as a NuGet package. |
| **API microservice** | `embedrive-api` *(planned)* | An ASP.NET Core service on top of the core: REST API, authentication (API keys, signed URLs, optional JWT), per-user spaces, permissions and events (RabbitMQ). |
| **Web UI** | `embedrive-ui` *(planned)* | A ready-made Angular file manager that talks to the API. |

The goal: `docker compose up` gives you a working file manager, and `dotnet add package Embedrive.Core` gives you the engine behind it.

## What this library is (and isn't)

**Embedrive Core does:**
- ✅ Upload, download, delete, move, rename and copy files
- ✅ Create, list and delete folders
- ✅ Safe paths: every operation is confined to a root folder, so path traversal is blocked
- ✅ Streaming, async-first APIs with cancellation support
- ✅ A storage abstraction (`IFileStorage`), so new providers can be added without changing your code
- ✅ Scoped views (for example, one sub-folder per user) as a building block for multi-user apps

**Embedrive Core deliberately does *not* do:**
- ❌ Authentication, users or permissions. That's the application's job (see `embedrive-api`).
- ❌ Quotas or billing rules. Also the application's job.
- ❌ HTTP endpoints. The core is a plain library with no web dependency.

Keeping the core small keeps it easy to test, easy to trust and easy to embed anywhere.

## Planned usage

```csharp
// Program.cs
builder.Services.AddEmbedrive(options =>
{
    options.UseLocalDisk("/var/data/embedrive");
});
```

```csharp
public class DocumentsService(IFileStorage storage)
{
    public async Task SaveAsync(string userId, string fileName, Stream content, CancellationToken ct)
    {
        // Each user gets their own isolated space
        var userSpace = storage.ForRoot($"users/{userId}");

        await userSpace.CreateFolderAsync("documents", ct);
        await userSpace.UploadAsync($"documents/{fileName}", content, overwrite: false, ct);
    }

    public Task<Stream> OpenAsync(string userId, string path, CancellationToken ct)
        => storage.ForRoot($"users/{userId}").OpenReadAsync(path, ct);
}
```

## Storage providers

| Provider | Status |
|---|---|
| Local disk | 🚧 In progress (v0.1) |
| Amazon S3 and S3-compatible servers | 🗓️ Planned (tested locally, no cloud account needed) |
| Azure Blob Storage | 🗓️ Planned (tested locally with Azurite) |

## Roadmap

See [ROADMAP.md](ROADMAP.md) for the milestones and planned work. Progress is tracked in GitHub Issues and Milestones.

## Getting started (development)

Requirements: [.NET SDK 10](https://dotnet.microsoft.com/download) or later.

```bash
git clone https://github.com/Embedrive/embedrive-core.git
cd embedrive-core
dotnet build
dotnet test
```

## Contributing

Contributions, ideas and bug reports are welcome. Open an issue to discuss a change before sending a large pull request. Issues labelled `good first issue` are a good place to start.

## License

[MIT](LICENSE)
