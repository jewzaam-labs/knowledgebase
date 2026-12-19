# faster-whisper 1.2.1 Fails With `av` 19: `open() got an unexpected keyword argument 'metadata_errors'`

Observed on Windows with CPython 3.14 and a pip-installed
[local-transcribe](https://github.com/jewzaam-labs/local-transcribe) (which depends on `faster-whisper`).

## Symptom

Every transcription, from a WAV file as well as from a recording, fails with:

```text
TypeError: open() got an unexpected keyword argument 'metadata_errors'
```

`pip check` reports no broken requirements.

## Cause

`faster-whisper` 1.2.1 decodes audio with
`av.open(input_file, mode="r", metadata_errors="ignore")` in `faster_whisper/audio.py`.
Its metadata declares only `av>=11`, with no upper bound. PyAV 19 no longer accepts the
`metadata_errors` keyword, so a fresh or upgraded install that resolves `av` to 19.x breaks.

Checked by calling `av.open(<wav>, mode="r", metadata_errors="ignore")` in isolated virtual
environments:

| `av` version | `metadata_errors` accepted |
| ------------ | -------------------------- |
| 16.1.0       | yes                        |
| 17.1.0       | yes                        |
| 18.1.1       | yes                        |
| 19.1.0       | no (TypeError)             |

Versions 19.0.2 and 18.0.0 were not tested.

## Fix

Cap `av` below 19 in whatever installs `faster-whisper`:

```text
pip install "av==18.1.1"        # an existing install
av>=10.0.0,<19                  # a dependency declaration
```

Revisit the cap when a `faster-whisper` release stops passing `metadata_errors`.
