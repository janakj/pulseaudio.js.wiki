# Volume Conversion Functions

In PulseAudio volumes are represented with integer values. The value 0 represents silence. The value 65536 represents a "normal" maximum value. For hardware sinks/sources, this usually refers to the maximum hardware volume. For software (virtual) objects, the value 65536 indicates no volume adjustment (software amplification). Values above 65536 indicate that some level of software amplification is desired. The PulseAudio volume value is opaque. It is designed to make 32768 feel roughly half as loud as 65536. The mapping to hardware volumes is complex and internal to PulseAudio. All Pulseaudio.js volume control methods expect PulseAudio volume values.  

See the PulseAudio wiki for more information:
- https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/Developer/Clients/WritingVolumeControlUIs/
- https://www.freedesktop.org/wiki/Software/PulseAudio/Documentation/User/PulseAudioStoleMyVolumes/

The Pulseaudio.js library provides convenience functions to convert PulseAudio volumes to and from percentage (%) and decibel (dB) values.
```javascript
import { percentToVolume, volumeToPercent, dBToVolume, volumeTodB } from '@janakj/pulseaudio.js';
```
- **`percentToVolume`**: converts a percentage (%) volume to a PulseAudio volume (e.g., `percentToVolume(100)` returns 65536)
- **`volumeToPercent`**: converts a PulseAudio volume to a percentage (%) volume
- **`dBToVolume`**: converts a decibel (dB) volume to a PulseAudio volume (e.g., `dBToVolume(0)` returns 65536) 
- **`volumeTodB`**: converts a PulseAudio volume to a decibel (dB) volume

Additionally, the library provides two functions to convert between percentage and decibel volumes.
```javascript
import { percentTodB, dBToPercent } from '@janakj/pulseaudio.js';
```
- **`percentTodB`**: converts a percentage (%) volume to a decibel (dB) volume
- **`dBToPercent`**: converts a decibel (dB) volume to a percentage (%) volume

# Sink Volume Control

## setSinkVolume

Use the method `setSinkVolume` to control the volume of a particular sink (output). Pass the desired volume to the method in the first argument. The optional second argument can be used to select the sink by its name or index (number). Omit the second argument to configure the default sink.
```javascript
await pa.setSinkVolume(percentToVolume(50));
```

```javascript
await pa.setSinkVolume([percentToVolume(50), percentToVolume(25)]);
```

## setSinkMute

# Source Volume Control

## setSourceVolume

## setSourceMute

The methods can be used to control the mute state and volume of individual sinks: `setSinkVolume`, `setSinkMute`

The client library provides the following family of methods to control sink volume: `setSinkVolume`, `setSinkMute`

```javascript

```

```javascript
setSourceVolume
setSourceMute
setSourceOutputVolume
setSourceOutputMute

setSinkVolume
setSinkMute
setSinkInputVolume
setSinkInputMute
```