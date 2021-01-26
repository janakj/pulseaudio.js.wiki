To initialize the client, import the class `PulseAudio`, create a new instance, and invoke the method `connect` to connect to the PulseAudio server:
```javascript
import { PulseAudio } from '@janakj/pulseaudio.js';

const pa = new PulseAudio("Test client for @janakj/pulseaudio.js");
await pa.connect();
```
The string argument passed to the constructor is a human-friendly name identifying the client. The client will connect to the PulseAudio server via the server's native UNIX domain socket interface (`/run/user/<uid>/pulse/native` by default). The client will attempt to load a PulseAudio authentication cookie from `~/.config/pulse/cookie` and if found, it will use the cookie to authenticate to the PulseAudio server.

The client library uses the [debug](https://www.npmjs.com/package/debug) package for debugging messages. To see the messages, enable the `pa:*` namespaces by setting the environment variable `DEBUG` before starting NodeJS:

```bash
DEBUG="pa:*" node index.js

pa:client Connecting to PulseAudio via '/run/user/1000/pulse/native' +0ms
pa:client Trying to load PulseAudio authentication cookie from '/home/janakj/.config/pulse/cookie' +3ms
pa:client Connected to pulseaudio 13.99.2 with protocol 34 +6ms
```

When the client is no longer needed, call the method `disconnect` to disconnect from the PulseAudio server:
```javascript
await pa.disconnect();
```
Note that the method `disconnect` does not release resources created by the client on the PulseAudio server, e.g., sample cache files or virtual source/sinks. If you with to release such resources, you need to do that manually before calling `disconnect`.