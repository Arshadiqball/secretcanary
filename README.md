# secretcanary

**If a trace matches a secret marker, the write to disk is refused.**

Refuses to write a trace that contains a known secret marker. A clean trace is written as-is.

Python 3.11 or newer. The standard library is the whole dependency list. No API keys.

## Test

```bash
python test_secretcanary.py
```

## API

`scan`, `write_trace`

## License

MIT
