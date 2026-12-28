# Zignals

Zignals delivers events to background handlers inside a .NET application.
For example, an inventory service can publish an item update and continue
working while a handler logs the change. The library runs one worker per
router and depends only on the .NET runtime.

The project and C# namespace are both `Execute.Library.Signals`. The library
targets .NET 8.

[Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)

## Run the example

From the repository root, use the .NET 8 SDK to build and run the
[sandbox](Execute.Library.Signals.Sandbox/).

```sh
dotnet run --project Execute.Library.Signals.Sandbox
```

The sandbox sends three signals. The first and third watchers print their
matching records. The second watcher listens for a type the program never
emits.

## Send a signal

Reference [Execute.Library.Signals.csproj](Execute.Library.Signals/Execute.Library.Signals.csproj)
from a console application. This complete `Program.cs` registers a watcher,
sends an inventory event and prints `Added WIDGET`.

```csharp
using System;
using Execute.Library.Signals;

var router = new signal_router(new signal_router_configuration());
var inventory = new InventoryWatcher();
router.watch(inventory.uuid, inventory);

try {
    var item = signals_tk.new_signal(signal_priority.high, "ItemAdded", "warehouse");
    item.pack("sku", "WIDGET");
    router.emit(item);
} finally {
    router.kill();
}

public sealed class InventoryWatcher : signal_watcher {
    public string uuid => "inventory";

    public void receive(signal_record item) {
        if (zignals_match.@is(item).of_type("ItemAdded")) {
            Console.WriteLine($"Added {item.unpack("sku")}");
        }
    }
}
```

For automatic registration, add `[signal_watcher_attribute]` to a watcher
in the entry assembly and give it a public parameterless constructor. The
router creates it and registers it under its `uuid`. Manual registration
works for instances that need dependencies from your application.

## Delivery and filtering

- **Queue order.** `emit` queues a record and returns. One worker processes
  records in FIFO order. Priority is metadata that handlers can inspect.
- **Matching.** Each watcher receives the same record and chooses what to
  handle. By default, `new_signal` stores `ItemAdded` as `SIGItemAdded`.
  `of_type("ItemAdded")` applies the same prefix. For an exact comparison,
  `signals_tk.is_typeof` takes the stored string.
- **Payloads.** A record carries a timestamp, origin, priority, type and
  string-keyed values. `pack` replaces a value at an existing key. `unpack`
  returns `null` for a missing key. Finish editing the record before emission.
- **Failures.** An exception from a watcher stops delivery of that record to
  subsequent watchers. The worker reports the error to standard error and
  continues with the next record. There is no persistence or automatic retry.
- **Shutdown.** Stop producers before calling `kill()` to drain the queue
  and join the worker. Keep watcher callbacks short and ensure shared state
  is safe to access from the worker thread.

## Build and test

```sh
dotnet build Execute.Library.Signals.sln
dotnet test Execute.Library.Signals.sln --no-build
```

The [test suite](Execute.Library.Signals.Tests/) covers registration,
matching, payload handling and delivery. [VERSION](VERSION) tracks the rolling
release number used by the [version script](scripts/bump-version.sh).

## Project information

[Contributing](CONTRIBUTING.md) · [Contributors](CONTRIBUTORS.md) ·
[Security](SECURITY.md)

For enterprise licensing and support, contact
[Execute Software](mailto:admin@executesoftware.com).
Zignals is distributed under the [MIT License](LICENSE).

## Source package

[Package Zignals with Djinn](docs/djinn.md).
