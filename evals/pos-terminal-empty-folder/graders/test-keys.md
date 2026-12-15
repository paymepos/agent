---
type: regex
target: { source: file, path: .env }
pattern: '^PAYME_TEST_POS_KEY=(?!["'']?(?:your|<|x{3}|changeme|replace))\S{16,}'
flags: mi
---
