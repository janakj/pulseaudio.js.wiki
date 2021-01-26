```javascript
import * as fs from 'fs';
import * as wav from 'wav';
import { PulseAudio, PA_SAMPLE_FORMAT } from '@janakj/pulseaudio.js';

const pa = new PulseAudio("Test client for @janakj/pulseaudio.js");
await pa.connect();
```

```javascript
const name = 'beep.wav'
const file = fs.createReadStream(name);
const reader = new wav.Reader();

// the "format" event gets emitted at the end of the WAVE header
reader.once('format', ({ bitDepth, channels, sampleRate }) => {
    const data: Buffer[] = []
    reader.on('data', c => data.push(c));

    reader.once('end', async () => {
        const maximumLength = data.reduce((a, v) => a + v.length, 0);
        const sampleSpec = {
            format : bitDepth === 16 ? PA_SAMPLE_FORMAT.S16LE : PA_SAMPLE_FORMAT.U8,
            rate   : sampleRate,
            channels
        };

        const output = await pa.createUploadStream({ name, maximumLength, sampleSpec });
        for(const chunk of data) output.write(chunk);
        output.end();
    })
});

file.pipe(reader);
```

```javascript
const num = await pa.playSample('beep.wav');
```

```javascript
await pa.removeSample('beep.wav');
```