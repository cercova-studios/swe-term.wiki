# Where #106 lost evidence

December 15, 2026 · [Frozen protocol](https://github.com/cercova-studios/swe-term/issues/106/artifacts/1) · [Routing study](Papers-query-aware-synthesis)

All three policies missed 17 of 40 questions. This is a diagnostic review of those same packets. It assigns the earliest visible obstacle to each case. No new strategy was scored. The counts describe this fixture only.

## Eight previews contained no required lines

| ID | What happened |
|---|---|
| g08 | The preview started at client_server_test.go line 78. The call at 89 was absent. The local expansion reached it but lacked the trimming code in server.go. |
| g11 | The first conn.go hit was line 72. Neither read approached the encoding at 1234–1236. |
| g15 | A broadcast test ranked first. The prepared frame construction and payload slice in prepared.go were absent. |
| g16 | The EOF query led to compression.go. The decoder handling in json.go was missing. |
| g17 | EOF again led to compression.go. Neither destination showed the terminator or reader reset in join.go. |
| t04 | No identifier passed the ranker's internal-uppercase filter. No preview or follow-up was possible. |
| t06 | The preview around finishDraft at 146 missed the call at 153. Local expansion showed the call. The other read reached the target file but lost the caller. |
| t07 | The first hit was in immerClass.ts. Neither the fallback in proxy.ts nor its scope lookup appeared. |

Seven of these queries had hits, but none of the ten ranked windows intersected a required line. The eighth, t04, had no hits. Expanding the same preview budget alone cannot surface a relevant four-line-radius window from that list.

## Five previews showed the caller and a later eligible target

| ID | Required definition | First selected destination |
|---|---|---|
| g01 | isValidCompressionLevel from conn.go line 1218 | conn_test.go line 53 |
| g05 | LocalAddr from conn_test.go line 557 | conn_test.go line 53 |
| g10 | tokenListContainsValue from server.go lines 326–327 | server.go line 125 |
| t02 | isFrozen from current.ts line 21 | common.ts line 19 |
| t08 | markChanged from mapset.ts line 54 | common.ts line 139 |

The caller lines were present and the needed definition was unseen. Validate candidate ordering separately. A valid binding alone cannot show that the body fits or answers the question.

## Four cases need a different check

| ID | Obstacle | Consequence |
|---|---|---|
| g02 | The frame call was visible but conn.go line 740 was outside the preview. | A read in prepared.go cannot add that closing line. Review whether the rubric needs the delimiter before designing a new study. |
| g06 | The NetConn call was visible but the assertion at conn_test.go line 580 was missing. | A single target read cannot supply the caller assertion and the accessor body together. |
| g09 | The bufioWriterBuffer declaration was visible, so the eligibility rule skipped it. | Seeing the declaration did not expose the reset and return at server.go lines 362 and 364. |
| t13 | The fifth hit in common.ts showed lines through 88. Line 89 was required. | The local read followed the first hit in patches.ts. The other read went to errors.ts. |

For development, first measure whether ranking surfaces the required caller or local evidence. Separately check whether a visible call can provide the missing lines in one read, including when the declaration is already visible. Freeze the preview for that second question. Keep #106 and #107 out of fresh acceptance sets. A human must review changes to evidence requirements.
