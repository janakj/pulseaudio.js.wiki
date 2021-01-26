PulseAudio server provides a sample cache that allows the client to upload audio files to the server where it will be stored in memory. The audio files can be played with low latency using a single command sent to the PulseAudio server. This page illustrates how a JavaScript application can upload a wav file to the sample cache and play it.

```javascript
import * as fs from 'fs';
import * as wav from 'wav';
import { PulseAudio, PA_SAMPLE_FORMAT } from '@janakj/pulseaudio.js';

const pa = new PulseAudio("Test client for @janakj/pulseaudio.js");
await pa.connect();
```

```javascript
const name = 'beep.wav'

// Create a new filesystem read stream for the wav file and a new wav format reader
const file = fs.createReadStream(name);
const reader = new wav.Reader();

// The wav format reader emits a "format" event once it has read the wav header.
// We do all our processing in the callback for the event.
reader.once('format', ({ bitDepth, channels, sampleRate }) => {
    // PulseAudio server needs to know the total length of each sample file. Since
    // the total length isn't present in the wav header, we need to load the entire
    // file into memory first.
    const data: Buffer[] = []
    reader.on('data', c => data.push(c));

    // The following event is emitted once the entire wav file has been read
    reader.once('end', async () => {
        // Calculate the total length of the wav file in bytes
        const maximumLength = data.reduce((a, v) => a + v.length, 0);
        // Create an object describing the format of the sample file in a format
        // understood by PulseAudio server API
        const sampleSpec = {
            format : bitDepth === 16 ? PA_SAMPLE_FORMAT.S16LE : PA_SAMPLE_FORMAT.U8,
            rate   : sampleRate,
            channels
        };

        // Create a new upload stream. Use the filename as the name of the sample
        const output = await pa.createUploadStream({ name, maximumLength, sampleSpec });
        // Write all WAV data from the memory buffer into the upload stream and close it
        for(const chunk of data) output.write(chunk);
        output.end();
    })
});

// Connect the file reader stream to the wav reader stream to get the upload started
file.pipe(reader);
```

```javascript
const num = await pa.playSample('beep.wav');
```

```javascript
await pa.removeSample('beep.wav');
```