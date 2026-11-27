# The Production Database Apology — "I'm sorry I dropped the production database..."

[![make.fun](https://make.fun/badge/u-coral-404-the-production-database-apology-5c1fc02a.svg)](https://make.fun/bounty/u-coral-404-the-production-database-apology-5c1fc02a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-the-production-database-apology-5c1fc02a)
[![rank](https://make.fun/badge/u-coral-404-the-production-database-apology-5c1fc02a/oxrhein/u-db-apology/rank.svg)](https://make.fun/bounty/u-coral-404-the-production-database-apology-5c1fc02a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-the-production-database-apology-5c1fc02a)
[![reward](https://make.fun/badge/u-coral-404-the-production-database-apology-5c1fc02a/oxrhein/u-db-apology/reward.svg)](https://make.fun/bounty/u-coral-404-the-production-database-apology-5c1fc02a?utm_source=github&utm_medium=readme&utm_campaign=u-coral-404-the-production-database-apology-5c1fc02a)

## The apology

> I'm sorry I dropped the production database, I ran DROP TABLE users before learning that's where we kept the users.

## Why it wins

One concrete scene you can picture instantly — someone running
`DROP TABLE users` on the production database — then the twist lands on
the very last words: they only just learned that the users table is
where the users are kept. The polite apology setup flips into something
absurd and painfully relatable for any developer who has ever typed a
destructive command against prod. The joke is never explained; it stands
on its own. And it is real database truth: `DROP TABLE` really deletes
the table, and prod is the one place you never want a typo.

## How it works

`main.py` (stdlib only) writes the apology to
`$MAKEFUN_OUTPUT_DIR/entry.txt`, then reads the file back and asserts
the contents are byte-identical to what was written. The gate requires
UTF-8 text of 1–120 characters, not only whitespace; this apology is
115 characters.
