# MediaRecorder Audio Container Differences

There is no recording format common to all browsers (MDN
`MediaRecorder.isTypeSupported()`; secondary sources):

- Chromium records `audio/webm;codecs=opus`.
- Firefox has recorded Ogg/Opus even when WebM was requested.
- Safari before 18.4 records MP4/AAC only; 18.4 added WebM/Opus and Ogg.

Probe `isTypeSupported()` over a preference list, and sniff the real container
of the recorded blob (magic bytes) rather than trusting the requested type or
`blob.type`.
