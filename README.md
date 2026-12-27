# Hi, I'm Sarvin

Full-stack developer in Ankara. I build and ship TypeScript and Python products:
Next.js and Node backends, messaging integrations (WhatsApp, Telegram), payments and
automation. Open to remote work.

Website: [sarvinbehyad.com](https://sarvinbehyad.com) · Company: [ASAMENTIS](https://asamentis.com)

## Featured: [shipguard](https://github.com/sarvin-tech/shipguard)

A pre-launch security scanner for Supabase, Firebase and Next.js apps. It finds leaked
service-role keys, tables without row level security, Firebase rules left open and
webhooks that never check the signature, with the file, the line and the fix.

- **Measured, not claimed:** on 20 public starter projects it reported 45 real problems
  with 0 false positives, every finding read by hand, including 5 repositories scanned
  only once with the rules frozen ([evaluation](https://github.com/sarvin-tech/shipguard/blob/main/docs/evaluation.md)).
- **Different from secret scanners:** gitleaks, TruffleHog and Semgrep, run on the same
  20 projects, found none of those 45, because they have no rules for them
  ([comparison](https://github.com/sarvin-tech/shipguard/blob/main/docs/comparison.md)).
- **Fast and local:** about 1.1 s for a 30,871-file monorepo, no network calls, MIT.
- **[shipguard Pro](https://sarvinbh.gumroad.com/l/shipguard-pro)** adds one
  self-updating PR comment, changed-files-only scans, baselines, an HTML report and 11
  more checks.

```bash
npx github:sarvin-tech/shipguard .
```

## Other projects

| Project | What it is |
| --- | --- |
| [nextjs-business-site](https://github.com/sarvin-tech/nextjs-business-site) | Bilingual (EN/TR) small-business site on the Next.js App Router with one Zod schema validating the booking form in the browser and on the server. 31 tests. |
| [telegram-ops-bot](https://github.com/sarvin-tech/telegram-ops-bot) | Telegram bot that takes customer requests for a small business: guided intake, admin commands, reminders, rate limiting, SQLite, EN/TR. 32 tests. |
| [trading-bot-engine](https://github.com/sarvin-tech/trading-bot-engine) | Python backtesting and paper-trading engine with fees, slippage, risk limits and standard metrics. Educational; it never places real orders. 37 tests. |

## Code kits

| Kit | What it is |
| --- | --- |
| [Fawtara Forge](https://sarvinbh.gumroad.com/l/fawtara-forge) | Oman e-invoicing (Peppol PINT OM) for Node.js and TypeScript: JSON in, UBL 2.1 XML out, checked with the official PINT OM rules and the UBL 2.1 XSD, no Java. 10 worked examples, 98 tests. Paid licence. |

## Product

[ClinicOS](https://tryclinicos.com): operations and WhatsApp messaging for dental clinics.

## Contact

sarviin.behyad@gmail.com · [sarvinbehyad.com](https://sarvinbehyad.com)
