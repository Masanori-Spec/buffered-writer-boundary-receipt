# BufferedWriterBoundaryReceipt 1.0

[Download the distribution ZIP](./BufferedWriterBoundaryReceipt-v1.0.zip). Use the distribution ZIP rather than the repository source snapshot.

Offline migration rehearsal for Java BufferedWriter over a fixed synthetic in-memory Writer. Two call sequences can produce the same final characters but different downstream chunk boundaries. Array writes at or above the buffer size can bypass the buffer; String writes are chunked. A partial downstream write failure can leave a whole buffered chunk available for a later attempted flush, while a failure during direct array writing may leave no buffered remainder. Comparing only the eventual output hides the difference.

This tool locks explicit observations of the original/candidate sequence, evaluates allowed choices using an independent character-queue model and the real JVM, and exports the minimum supported repair with actual chunk trace, a separately replayed pending-buffer observation, modeled occurrence ledger and standalone JVM replay. The deliberately failing sink is only a synthetic memory object. It does not guarantee retry, delivery, atomicity, or behavior of actual I/O.

## Quick start

Linux, Python 3.12 and OpenJDK 21.0.13.1. Existing standard libraries only, no network, accounts or packages. New output paths only.

    python3 -B buffered_writer_boundary.py plan examples/01-same-final-text-different-downstream-write-chunks.json --out receipt.json --export replay
    python3 -B buffered_writer_boundary.py check examples/01-same-final-text-different-downstream-write-chunks.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir evidence

See walkthrough/receipt.json and walkthrough/replay. Capacity 4, first write String "XYZ" (3 buffered units). The old second call writes char array "abcde", length 5. The candidate uses String instead. Both yield "XYZabcde" after explicit flush, but downstream chunk lengths are old [3,5], candidate [4,4]. The contract freezes original second-stage chunks as well as flushed final characters. The minimum repair restores the array overload; the receipt preserves both actual callback streams and the selected trace.

## Contract

JSON format version=1, steps 1..8 (old and unique choices 1..5, index 0 candidate), fixtures 1..4 (each capacity integer 1..8), views 1..60 (id, fixture, stage, metric, target old/candidate/soft). At least one hard view. Stage 0 is initial state.

The generated source strings are fixed UTF-16 sequences, not user-provided text or encoded files:
- source IDs 0 ""; 1 "A"; 2 "BC"; 3 "XYZ"; 4 "abcde"; 5 "123456789"; 6 NUL/CR/LF; 7 high+low surrogate pair D83D DE00; 8 lone high D800 / Q / lone low DC00; 9 "abcdefgh"; 10 "abcdefghiJKL".
- array / string: args [source ID, offset, length]. Offset and length are each integers -3..14, intentionally allowing bounded invalid slices. The char[] overload checks range; the String overload's measured negative/zero length and out-of-range partial progress can differ. This is a synthetic API comparison, not arbitrary string parsing or a claim about all Writer classes.
- single: args [integer] from the fixed set -1,0,10,13,65..69,0x10041,0x1F600,0xD800,0xDC00,65535; low UTF-16 unit is the character.
- append: args [source ID], fixed text via Writer.append; newline: no args, actual platform LF (checked in native probe).
- flush/close/noop/restart: no args. restart creates a new synthetic sink and buffer with the same capacity, increments epoch and resets the ledger; no existing resource is touched.
- arm: args [fault ID]. 0 clears armed faults; 1 rejects next downstream write before accepting; 2 accepts first char then throws on next write; 3 rejects next downstream flush; 4 rejects next close; 5 rejects next write and close; 6 partially accepts next write then rejects close. Each fault is consumed by the corresponding synthetic method, not by scheduling or arbitrary external fault. A failed sink close leaves this synthetic sink's closed flag false.

All source data, sink faults, capacities and method names are bounded. No external destination, arbitrary Writer, threads, real file, charset encoder, persistence or other external resource. Fault cases deliberately allow observing known exceptions so they are in-scope when native agrees; ready means within this model's scope, not a successful write or automatic reason to retry.

## Ledger and actual observations

The native probe records every downstream write/flush/close triggered by a stage, requested UTF-16 units, accepted units and result; complete accepted sequence and explicit-flush checkpoint; primary/suppressed exception labels; wrapper/sink closed flags; remaining faults. The probe never reads private buffer fields. To check pending, it creates a separate fresh buffer/sink, replays the prefix through that stage, clears its synthetic faults and calls flush. It records newly emitted units and downstream calls. This does not mutate the original test instance; if the wrapper is closed, pending is null and the probe gets wrapper_closed. It is a version-specific replay observation, not a promise that any actual failing writer can safely be replayed.

Each hex unit is four lowercase digits; an unpaired surrogate is preserved as one unit, not replaced or decoded as an actual text file. Source-occurrence ledger entries are [stage, original UTF-16 offset, hex unit]. For a valid slice they represent requested units; for an invalid slice the ledger lists only physically existing source units within the requested interval, even if the call rejects before copying them. They are modeled identities, not identities observed in a Java char array (the real callback provides characters, not origin tags). Independently check the model against exact actual chunk contents, accepted/flushed contents and isolated pending evidence. duplicate_units and duplicated_count count repeated source occurrences accepted by the synthetic sink, not just equal characters; unrepresented_units/count are requested in-range occurrences absent from accepted and pending at this stage. An occurrence present in both accepted and pending after partial failure is not yet an extra accepted copy; it can become one when the pending chunk is dispatched. Unrepresented does not equate to proven loss from an external file.

Metrics include pending, pending_count, accepted, accepted_count, flushed, flushed_count, calls, write_chunks, chunk_lengths, accepted_chunks, accepted_lengths, write/flush/close_call_count, source occurrence arrays, duplicate/unrepresented counts, wrapper/sink flags, result/suppressed, stage state, final payload. See METRICS or examples. The exported final .final is accepted-memory UTF-16BE units with no BOM or text-encoder conversion (two bytes/unit), including characters already accepted during a known exception. "flushed" is only the last observed **successful explicit downstream flush** checkpoint in this synthetic sink; close releases characters to the sink but our synthetic close does not itself update that checkpoint. It does not represent disk durability or any real delivery guarantee.

## API versus version-specific results

Java BufferedWriter documents that an array request at least as large as the buffer flushes prior buffered data and writes directly. String/single and exception progress details are observed with the stated runtime. Single-character writes may leave a buffer full until the next write or explicit flush; a bulk String can dispatch at fill. After a buffered chunk partially fails, the same complete chunk can still be emitted by a later flush; direct array failure can leave only the accepted prefix, no pending. The remaining source occurrences are accounted for, but there is no general recommendation to retry.

The direct, pending, rejected/partially accepted, invalid slice and close cases have explicit synthetic observations. When a flush dispatch succeeds but the downstream flush fails, no pending units remain, yet the explicit-flush checkpoint is unchanged. On tested close, a failed buffer dispatch followed by a failed downstream close records the close failure as suppressed and leaves the wrapper closed; the sink may remain open under its deliberately configured failure behavior. After successful/failed close, further wrapper close is a no-op while flush/write fails. These are observations of the measured JDK and sink contract, not claims for every Writer or real-world failure.

Minimal independent reproduction:

    env LC_ALL=C LANG=C java -XX:ActiveProcessorCount=2 -Xmx128m tests/BoundaryRepro.java

It observes String chunks [4,4], array chunks [3,5] with equal final text, and after a synthetic one-unit partial failure followed by explicit flush String path "aabcd" versus direct array path "a". See verification/boundary-repro.json. Do not use this as a real retry recipe.

## Search and verification

Minimize changed operation sites, changed view values relative to candidate incl. soft, then choice-index vector, exhausting the first feasible edit depth. If --cap (default 10,000 candidate vectors) is exhausted before completion, HOLD; if the runtime is unsupported or any raw modeled/native observation differs unexpectedly, HOLD. No successful selected export for HOLD. Exit 0=match/repair or receipt check verified; 3=HOLD; 2=invalid input or I/O error. check reruns/compares the complete receipt, not an authenticated signature.

    python3 -B tests/oracle.py
    python3 -B tests/matrix.py
    python3 -B tests/release.py

Independent immutable queue/origin oracle: 250 contracts and 3,420 vectors, 4,220 real JVM profiles, 18,245 stages/pending probes, 1,105,285 scalar leaves matched. Cap 15 HOLD / 16 complete one-edit depth. Broad capacity × initial pending × slice length × fault sweep and seeded sequences: 8,300 profiles, 48,626 stages and isolated probe flushes, 10,525 downstream write chunks, 34,750 attempted and 27,791 accepted downstream units, 50,431 units emitted by isolated pending probes, zero mismatch. 828 failed writes retaining full chunks, 206 failed closes with closed wrapper, 72 suppressed exception observations, 1,182 cumulative duplicate-source occurrences across stage snapshots. These are synthetic-stage counts, not failure or duplication rates in actual applications. CLI 34 examples, 33 exports/1 HOLD, 7 independently launched exported programs, 2 standalone planner entry points, 34 same-source profiles/126 stages, 51 receipt and boundary checks, 170 rejected input checks. See verification/*.json and VALIDATION.md. SHA256SUMS verifies the packaged content.

## Distinct scope

Standard BufferedWriter supplies the underlying operations. The added workflow is bounded overload/capacity/chunk preservation and actual pending/failed-write conservation with independent minimum-edit and source-occurrence evidence. PrintWriterStateReceipt concerns autoFlush, suppressed errors/checkError and its own memory sink; DataWriteFrameReceipt concerns binary primitive widths and counters. This tool isolates the BufferedWriter's actual buffer capacity and array-vs-String dispatch split; no PrintWriter or data byte encoding, file, network or real service.

Primary API sources:
- [BufferedWriter](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/BufferedWriter.html)
- [Writer](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/Writer.html)

MIT; see LICENSE.
