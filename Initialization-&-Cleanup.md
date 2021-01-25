To initialize the client, import the class `PulseAudio`, create a new instance, and invoke the method `connect` to connect to the PulseAudio server:
```javascript
import { PulseAudio } from '@janakj/pulseaudio.js';

const pa = new PulseAudio("Test client for @janakj/pulseaudio.js");
await pa.connect();
```
The string argument passed to the constructor is a human-friendly name identifying the client. The client will connect to the PulseAudio server via the server's native UNIX domain socket interface (`/run/user/<uid>/pulse/native` by default). The client will attempt to load a PulseAudio authentication cookie from `~/.config/pulse/cookie` and if found, it will use the cookie to authenticate to the PulseAudio server.

When the client is no longer needed, call the method `disconnect` to disconnect from the PulseAudio server:
```javascript
await pa.disconnect();
```
Note that the method `disconnect` does not release resources created by the client on the PulseAudio server, e.g., sample cache files or virtual source/sinks. If you with to release such resources, you need to do that manually before calling `disconnect`.