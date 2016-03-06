## Install

Add Embla as a dependencie to your project's pubspec:

```yaml
# pubspec.yaml
dependencies:
  embla: any
```

Then run the `pub get` command.
Embla scripts can be run directly with `dart my_script.dart`.

## Basic Embla application

Here's an example of a super simple Embla app.

```dart
export 'package:embla/bootstrap.dart';
import 'package:embla/http.dart';

get embla => [
  new HttpBootstrapper(
    pipeline: pipe(() => 'Hello world!')
  )
];
```

This simply creates an Embla instance that will return a body of 'Hello world!' on the root URI.

## Development tools

To make development of Embla servers easier, the Embla package contains a helpful development server.
The development server automatically reloads your application when the code changes.

To enable use of the server run `pub global activate embla`, this adds the Embla server to your Pub Cache.

If you have issues starting the server, you may need to add the pub cache binary folder to your PATH.
On Windows, you will need to add `%AppData%\Pub\Cache\bin` to your User PATH environment variable.
On Linux or mac, you can do this by running `PATH=$PATH:~/.pub-cache/bin`.

You can then run `embla start` in your Dart project's root directory, and the development sever will start and be accessible via `http://localhost:1337`
