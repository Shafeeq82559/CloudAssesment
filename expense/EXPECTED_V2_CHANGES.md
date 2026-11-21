# Expected result: compare expense prd_v1.pdf (old) vs prd_v2.pdf (new)

Total: 14 old statements, 14 new. 10 unchanged, 3 modified, 1 removed, 1 added.
(Note: modified rows are paired by similarity >= 0.8 in the current rule; see "Likely misses".)

| Requirement | What changed | Expected label | difflib ratio |
|---|---|---|---|
| FR-2.1 | auto-approve limit $500 -> $750 (one number) | modified | 0.99 |
| FR-1.3 | light reword, same meaning | modified (or unchanged if judged same meaning) | 0.86 |
| FR-2.4 | heavy rewrite, same intent, wider wording | removed + added (ratio below 0.8) OR modified if the model pairs it | 0.42 |
| FR-1.5 | receipt attachments deleted | removed | - |
| FR-1.6 | 60-day submission window added | added | - |
| everything else | identical | unchanged (10 requirements) | 1.0 |

## Likely misses (do not fix by tuning to this file)
- FR-2.4 will probably show as one removed + one added, because wording changed a lot. That is the known limit of the no-model comparison. It is the test of whether a later model-assisted pairing step helps.
- FR-1.3 may or may not be flagged: it is a pure reword.

## Why it matters for the code analysis
- FR-2.1 change means gap analysis must now check a $750 threshold (code has no threshold at all: still partial/missing logic).
- FR-1.5 removed means a missing item disappears from the gap list.
- FR-1.6 added means a new missing item: no date-age check exists in ClaimService.submit.
