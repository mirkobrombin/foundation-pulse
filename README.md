# pulse

The PulseAudio native protocol for Foundation programs, without libpulse: a client that plays
16-bit samples to the session's sound server. It works with PulseAudio and with pipewire-pulse,
over a Unix socket from the `linux` package.

| Part | Names |
| --- | --- |
| Connecting | `Connect`, `ConnectTo`, `FromDescriptor`, `SessionSocket` |
| Playing | `Client.Play`, `Client.Write`, `Client.Stop`, `Spec` |
| Recording | `Client.Record`, `Client.TakeRecorded`, `Client.StopRecording`, `Recorded` |
| Events | `Client.Poll`, `Client.Descriptor`, `Event`, `EventKind` |
| Errors | `Error`, `Describe`, `Client.Problem` |

`Connect` finds the socket from `PULSE_SERVER` or `XDG_RUNTIME_DIR`, sends the cookie from
`PULSE_COOKIE` or `~/.config/pulse/cookie` (zeros when there is none) and names the application.
The client speaks protocol version 32 and refuses servers older than 13.

`Play` opens a stream on the sink `PULSE_SINK` names, or on the default one. The server asks for
samples with `Request` events, the first one right after `Play`; write no more than they add up
to, or the server drops the rest.

`Record` opens a stream on the source `PULSE_SOURCE` names, or on the default one; the samples it
brings wait for `TakeRecorded`.

`Poll` reads what the server sent without waiting; watch `Descriptor()` with a poller to call it
when something arrives. Samples are signed 16-bit little-endian, channels interleaved.

Opening a client makes writes to a closed socket fail with `Error.Closed` for the whole process,
instead of ending it with SIGPIPE.

## Use

```
dependency pulse ^0.1.0 registry foundation
```

```foundation
import pulse

fn playSilence() bool {
    const connected = pulse.Connect("example") else {
        return false
    }
    var client = connected
    const spec = pulse.Spec { Rate = 48000 Channels = 2 }
    const stream = client.Play(spec, "silence", 19200) else {
        return false
    }
    const polled = client.Poll() else {
        return false
    }
    var events = polled
    var asked u64 = 0
    while true {
        match events.Dequeue() {
            Some(event): match event.Kind {
                Request: {
                    asked += event.Bytes
                }
                _: {}
            }
            None: {
                break
            }
        }
    }
    discard asked
    client.Stop(stream) else {
        return false
    }
    true
}
```

## License

MIT or Apache-2.0, at your option.
