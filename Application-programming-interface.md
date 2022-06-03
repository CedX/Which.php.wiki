This package provides the `which(string $command)` function, allowing to locate a command in the system path.

This function takes the name of the command to locate, and returns a `ResultSet` with the three following methods :

- `all()` : get all instances of the searched command.
- `first()` : get the first instance of the searched command.
- `stream()` : get a stream of instances of the searched command.

### **all(bool $throwIfNotFound = false)**: array
The `ResultSet->all()` method returns the absolute paths of all instances of an executable found in the system path.
If the executable could not be located, it returns an empty array, or throws an `UnderflowException` if the `$throwIfNotFound` parameter is set to `true`.

```php
use function Which\which;

try {
  $paths = which("foobar")->all(throwIfNotFound: true);
  echo 'The "foobar" command is available at these locations:', PHP_EOL;
  for ($paths as $path) echo "- $path", PHP_EOL;
}
catch (UnderflowException $e) {
  echo $e->getMessage();
}
```

### **first(bool $throwIfNotFound = false)**: string
The `ResultSet.first()` method returns a `Promise` that resolves with the absolute path of the first instance of an executable found in the system path.
If the executable could not be located, the promise rejects with a `NotFound` error.

```php
import Which;
using tink.CoreApi;

function main() which("foobar").first().handle(outcome -> switch outcome {
  case Success(path): Sys.println('The "foobar" command is located at: $path');
  case Failure(error): Sys.println(error.message);
});
```

### **stream()**: RealStream&lt;String&gt;
The `ResultSet.stream()` method returns a `RealStream` that yields the absolute path of the instances of an executable found in the system path.

```php
import Which;
import tink.streams.Stream.Handled;
using tink.CoreApi;

function main() which("foobar").stream().forEach(path -> {
  Sys.println('The "foobar" command is located at: $path');
  Handled.Resume;
});
```

## Options
The behavior of the `which(string $command, array $paths = [], array $extensions = [])` function can be customized using the following options.

### string[] **extensions**
An array of strings specifying the list of executable file extensions.
On Windows, defaults to the list of extensions provided by the `PATHEXT` environment variable.

```php
which("foobar", extensions: [".foo", ".exe", ".cmd"]);
```

> The `extensions` option is only meaningful on the Windows platform, where the executability of a file is determined from its extension.

### string[] **paths**
An array of strings specifying the system paths from which the given command will be searched.
Defaults to the list of directories provided by the `PATH` environment variable.

```php
which("foobar", paths: ["/usr/local/bin", "/usr/bin"]);
```