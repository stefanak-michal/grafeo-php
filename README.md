# Grafeo PHP FFI Wrapper

A lightweight PHP wrapper using FFI (Foreign Function Interface) to integrate the [Grafeo C API](https://grafeo.dev/api/c/?h=ffi) graph database into PHP applications.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/Z8Z5ABMLW)

## Getting the Shared Library

Prebuilt shared libraries (`.so`, `.dylib`, `.dll`) with all features enabled are attached to official [Grafeo releases](https://github.com/GrafeoDB/grafeo/releases) (from `v0.6.0` onwards).

Download the `-all` archive matching your platform and matching release version, then extract the shared library:

- **Linux (x86_64 / aarch64):** `grafeo-c-<version>-<arch>-unknown-linux-gnu-all.tar.gz` -> `libgrafeo_c.so`
- **macOS (x86_64 / aarch64):** `grafeo-c-<version>-<arch>-apple-darwin-all.tar.gz` -> `libgrafeo_c.dylib`
- **Windows (x86_64):** `grafeo-c-<version>-x86_64-pc-windows-msvc-all.zip` -> `grafeo_c.dll`

### Building from Source via Docker (Optional)

If you need to compile the shared library yourself without installing Rust natively, clone the [Grafeo repository](https://github.com/GrafeoDB/grafeo), switch to the matching release tag, and run:

#### For Windows (PowerShell):
```powershell
docker run --rm -v "$(Get-Location):/usr/src/myapp" -w /usr/src/myapp rust:latest bash -c "apt-get update && apt-get install -y gcc-mingw-w64-x86-64 && rustup target add x86_64-pc-windows-gnu && cargo build --release --target x86_64-pc-windows-gnu -p grafeo-c --features lpg,rdf,analytics,ai"
```

*Output DLL location:* `target/x86_64-pc-windows-gnu/release/grafeo_c.dll`

#### For Linux / macOS:

```bash
docker run --rm -v "$PWD":/usr/src/myapp -w /usr/src/myapp rust:latest cargo build --release -p grafeo-c --features lpg,rdf,analytics,ai
```

*Output location:* `target/release/`

## Important Usage Notes

### 1. In-Memory Databases (`openMemory()`)

* **Lifespan:** An in-memory database exists entirely within the scope of a single PHP process execution.
* Once the script finishes or the process exits, **all data is completely lost**.

### 2. File-Based Persistence & Concurrency Warnings

* Grafeo is an embedded database. When opening a persistent file (`grafeo_open('/path/to/db')`), the underlying storage engine enforces an exclusive file lock to protect data integrity.
* **Concurrency Issue:** Parallel PHP requests (such as multi-process web servers like PHP-FPM) trying to read or write to the *same* database file simultaneously will trigger a file-lock conflict / exception (`database file is locked by another process`).

## Installation

You can install this library via Composer:

```bash
composer require stefanak-michal/grafeo-php
```

## Quick Start

```php
<?php

require_once __DIR__ . '/vendor/autoload.php';

use Grafeo\Grafeo;

$grafeo = new Grafeo(__DIR__ . '/grafeo_c.dll');
echo "Version: " . $grafeo->version() . "\n";

// Open in-memory DB
$grafeo->openMemory();

// Create nodes & edges using PHP arrays
$aliceId = $grafeo->createNode(['Person'], ['name' => 'Alice', 'age' => 30]);
$bobId = $grafeo->createNode(['Person'], ['name' => 'Bob', 'age' => 25]);
$grafeo->createEdge($aliceId, $bobId, 'KNOWS', ['since' => 2024]);

// Query database using GQL (default)
$result = $grafeo->execute('MATCH (p:Person) RETURN p.name, p.age');
if ($result) {
    foreach ($result->fetch() as $row) {
        echo "{$row['p.name']} ({$row['p.age']})\n";
    }
}

$grafeo->close();
```
