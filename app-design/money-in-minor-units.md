# Storing money as whole numbers (minor units)

> **In one sentence:** computers can't store most decimals exactly, so money should be stored as whole numbers of the smallest unit (paise, cents, dirhams), with QAR 12.50 stored as `1250`.

## In simple terms

Ask a computer `0.1 + 0.2` and it says **0.30000000000000004**. That's fine for a game score, but not for a bank balance. If you count in **cents** instead (`10 + 20 = 30`), the answer is always exact.

## How it works

- Decimals are stored in binary, and numbers like 0.1 have no exact binary form, just as 1/3 has no exact decimal form (0.3333…).
- So store integers in the **minor unit**, and convert only when showing or reading a number:

```js
toMinor('1234.50', 'QAR')   // → 123450   (when the user types)
formatMoney(123450, 'QAR')  // → "QAR 1,234.50"   (when showing it)
```

- **Not every currency has 2 decimals:** JPY has 0, and KWD, BHD and OMR have **3** (1 dinar = 1000 fils). Use the currency's real number of decimals (browsers know them through `Intl.NumberFormat`).
- **Never add different currencies together.** ₹ + QAR is meaningless without an exchange rate. Keep totals per currency, or convert explicitly and say so ("≈").
- Validate input: refuse "12.345" for a 2-decimal currency rather than silently rounding it.

## How I used it

- A finance app stores every amount as an integer and is tested for exactness (`0.1 + 0.2 = 0.30`), for KWD's 3 decimals, and for JPY's 0.
- A transaction paid in INR from a QAR ledger stores **both** whole-number amounts plus the rate used.
- The database column is `bigint` with a check that the amount is above zero.

## Common questions

**Q: Why not just round to 2 decimals?**
A: Rounding errors still pile up across thousands of transactions, and some currencies don't use 2 decimals at all.

**Q: Isn't there a decimal type for this?**
A: Databases have one (`numeric`), but JavaScript doesn't natively. Integers work everywhere and are simple.

## Alternatives

- **Decimal types** (a database `numeric` column, or Python's `Decimal`): store exact decimals. Choose them when the database does the sums, such as reports and totals, or when amounts need many decimal places.
- **Floating-point numbers**: simple, but `0.1 + 0.2` isn't exactly `0.3`. **Avoid for money.**
- **Money libraries** (Dinero.js, currency.js): handle amounts, currencies and rounding for you. Choose one when you support several currencies or need tricky rounding and splitting.
- **Amounts as text strings** (common in payment APIs): exact and safe to pass around, but you must convert before doing any maths.

I used whole numbers of the smallest unit because they're exact, fast and simple, and work the same in the app and the database.

## Learn more

- [What every programmer should know about floating point](https://floating-point-gui.de/)
