```javascript
import { PulseAudio } from '@janakj/pulseaudio.js';

const pa = new PulseAudio("Test client for @janakj/pulseaudio.js");
await pa.connect();
```

Use the method `getServerInfo` to obtain information about the PulseAudio servers:
```javascript
console.log(await pa.getServerInfo());
```
```javascript
{
  name: 'pulseaudio',
  version: '13.99.2',
  username: 'janakj',
  hostname: 'ubuntu',
  sampleSpec: { format: 3, channels: 2, rate: 44100 },
  defaultSink: 'alsa_output.pci-0000_00_05.0.analog-stereo',
  defaultSource: 'alsa_input.pci-0000_00_05.0.analog-stereo',
  cookie: 3762914620,
  defaultChannelMap: [ 1, 2 ]
}
```

The methods `getAllSources` can be used to obtain an array of all inputs (sources) currently defined on the PulseAudio server:
```javascript
console.log(await pa.getAllSources());
```
```javascript
[
  {
    index: 0,
    name: 'alsa_output.pci-0000_00_05.0.analog-stereo.monitor',
    description: 'Monitor of Built-in Audio Analog Stereo',
    sampleSpec: { format: 3, channels: 2, rate: 48000 },
    channelMap: [ 1, 2 ],
    module: 7,
    volume: { current: [Array], base: 65536, steps: 65537 },
    mute: false,
    monitor: { index: 0, name: 'alsa_output.pci-0000_00_05.0.analog-stereo' },
    latency: { current: 5476377146921058304n, requested: 5476377146921058304n },
    driver: 'module-alsa-card.c',
    flags: 34,
    properties: {
      device: [Object],
      alsa: [Object],
      sysfs: [Object],
      'module-udev-detect': [Object]
    },
    state: 2,
    card: 0,
    ports: [],
    activePort: null,
    formats: [ [Object] ]
  },
  {
    index: 1,
    name: 'alsa_input.pci-0000_00_05.0.analog-stereo',
    description: 'Built-in Audio Analog Stereo',
    sampleSpec: { format: 3, channels: 2, rate: 44100 },
    channelMap: [ 1, 2 ],
    module: 7,
    volume: { current: [Array], base: 27636, steps: 65537 },
    mute: false,
    monitor: { index: 4294967295, name: null },
    latency: { current: 5476377146921058304n, requested: 5476377146921058304n },
    driver: 'module-alsa-card.c',
    flags: 55,
    properties: {
      alsa: [Object],
      device: [Object],
      sysfs: [Object],
      'module-udev-detect': [Object]
    },
    state: 2,
    card: 0,
    ports: [ [Object], [Object], [Object], [Object], [Object] ],
    activePort: 'analog-input-mic;input-microphone-1',
    formats: [ [Object] ]
  }
]
```

Similarly, use the method `getAllSinks()` to obtain an array of all outputs (sinks) defined on the PulseAudio server:
```javascript
console.log(await pa.getAllSinks());
```
```javascript
[
  {
    index: 0,
    name: 'alsa_output.pci-0000_00_05.0.analog-stereo',
    description: 'Built-in Audio Analog Stereo',
    sampleSpec: { format: 3, channels: 2, rate: 48000 },
    channelMap: [ 1, 2 ],
    module: 7,
    volume: { current: [Array], base: 65536, steps: 65537 },
    mute: false,
    monitor: {
      index: 0,
      name: 'alsa_output.pci-0000_00_05.0.analog-stereo.monitor'
    },
    latency: { current: 5476377146921058304n, requested: 5476377146921058304n },
    driver: 'module-alsa-card.c',
    flags: 55,
    properties: {
      alsa: [Object],
      device: [Object],
      sysfs: [Object],
      'module-udev-detect': [Object]
    },
    state: 2,
    card: 0,
    ports: [ [Object], [Object] ],
    activePort: 'analog-output;output-amplifier-on',
    formats: [ [Object] ]
  }
]
```
