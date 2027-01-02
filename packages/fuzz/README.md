# @mecp/fuzz

Checks your MECP decoder or encoder against [`@mecp/mecp`](../mecp).
This package generates randomized fuzzed messages derived from the official test suite.
It stops at the first disagreement and shrinks it to the smallest input that still disagrees.

`@mecp/mecp` is non-normative, so a disagreement shows where you differ from it. Disagreements might indicate bugs in the spec, the npm package, or the encoder/decoder in question. Please report reference and npm package bugs at [mecp-org/MECP](https://github.com/mecp-org/MECP/issues).

## Run it

```bash
npx @mecp/fuzz@X.Y.Z --decode "./build/adapter decode" --encode "./build/adapter encode"
```

Each command starts an adapter: a small program you write that passes mecp-fuzz's requests to your codec and its answers back. For every option:

```bash
npx @mecp/fuzz@X.Y.Z --help
```

## Write an adapter

An adapter reads one JSON request per line on stdin and writes one JSON reply per line on stdout. [`protocol.schema.json`](protocol.schema.json) defines the messages. This one, for `@mecp/mecp` itself, agrees with every case:

```js
import { createInterface } from 'node:readline';
import { decode, encode } from '@mecp/mecp';

const mode = process.argv[2];
for await (const line of createInterface({ input: process.stdin })) {
  const request = JSON.parse(line);
  let reply;
  if (mode === 'decode') {
    const decoded = decode(request.input);
    reply = decoded && { message: decoded.message, conventions: decoded.conventions };
  } else {
    // Requests have no null conventions, so the fields can be passed straight to encode().
    const result = encode({ ...request.message, ...request.conventions });
    reply = { text: result.ok ? result.text : null };
  }
  console.log(JSON.stringify(reply));
}
```

### Decode

The request is `{"input": "<message>"}`. Reply with `{"message": ..., "conventions": ...}`, or `null` when the input is not an MECP message. `message` and `conventions` hold the values of a `tests.json` case's `message` and `expect`: see [Case shape](../../freetext/README.md#case-shape-schemaversion-3) in the conformance suite's README. A convention that is absent or `null` did not decode.

### Encode

The request is `{"message": ..., "conventions": ...}`, the same shape as a decode reply, except that it leaves out a convention rather than sending `null`. Reply with `{"text": "<message>"}`, your encoder's output. It must equal the reference's exactly, which is the §6.6 canonical form, so an encoder that doesn't emit canonical form, or that truncates long freetext (§6.1 allows it), will disagree on those cases.

Requests also carry values the reference refuses, to check that your encoder refuses them too: severity `-1` or `4`, malformed codes, a fractional or negative `pax`, coordinates out of range, freetext with a line break or U+FEFF. Reply `{"text": null}` when your encoder refuses.

If your API can't take a convention's value at all, such as `pax: 1.5` in an integer field, reply `{"unsupported": ["pax"]}`, listing every convention in the request your API can't take. mecp-fuzz then sends the same case again with those values written into the freetext as text (`1.5pax`), for your encoder and the reference alike. Severity and codes are part of every message, so they can't be unsupported: a severity or code your API can't hold is a refusal, `{"text": null}`.

### The process

mecp-fuzz starts each adapter once with the shell (`/bin/sh -c`, or `cmd.exe` on Windows) in the current directory, and sends it every case:

- Reply to requests in the order they arrive, and flush stdout after every reply: mecp-fuzz may wait for a reply before it sends more.
- Answer each request on its own; keep no state between them. Exit when stdin closes. Write logs to stderr.
- Lines end with `\n` only. Requests are ASCII: every other character is escaped as `\uXXXX`, so U+2028, U+2029 and U+0085 never appear raw. Replies may be any UTF-8. Inputs are valid Unicode, with no lone surrogates; invalid UTF-8 can't be sent, so §6.1's replacement of it with U+FFFD isn't tested.
- mecp-fuzz stops with status 2, printing the request and what came back, if the adapter exits early, writes a line that isn't JSON, replies with a shape the schema doesn't allow (including a key it doesn't list), or takes more than 10 seconds to reply.
