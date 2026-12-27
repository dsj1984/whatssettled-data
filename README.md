# What's Settled: data

The public record behind [What's Settled](https://github.com/dsj1984/whatssettled),
a registry of problems, claims and their verification status.
It is updated four times a day. Explanations are written every day and
every week, when one is due. All jobs and their times are in
[Scheduled jobs](https://github.com/dsj1984/whatssettled/blob/main/docs/scheduled-jobs.md).

## Layout

| Path | Contents |
| --- | --- |
| `records/<table>/*.ndjson` | The history. Facts are added and never rewritten |
| `ids/*.ndjson` | Every ID issued, in order. IDs are never reused |
| `derived/<table>/*.ndjson` | Statuses, disagreements and changes, rebuilt on every run |
| `state/*.json` | What the pipeline remembers between runs. Not data |

Each line is one JSON record, and files are sorted, so the history of this
repository shows what changed and when. The
[data dictionary](https://github.com/dsj1984/whatssettled/blob/main/docs/data-dictionary.md)
explains the tables and fields.

These files are written by a scheduled job. Please do not edit them by hand. To
report an error, open an issue in the
[code repository](https://github.com/dsj1984/whatssettled/issues).

## License

[Creative Commons Attribution 4.0](LICENSE) (CC BY 4.0). Credit "What's Settled"
with a link to the page or record you used.

The sources keep their own licenses. [SOURCES.md](SOURCES.md) credits them.
