```javascript
import { PulseAudio } from '@janakj/pulseaudio.js';

const pa = new PulseAudio("Test client for @janakj/pulseaudio.js");
await pa.connect();
```

```javascript
const mod = await pa.loadModule('module-null-sink', {
    sink_name       : "my_sink",
    sink_properties : {
        unloadModule : true,
    }
});
```

```javascript    
await pa.unloadModule(mod);
```