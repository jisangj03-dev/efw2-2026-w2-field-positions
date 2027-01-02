# EFW2 2026 field positions for W-2 amounts

Where each W-2 box goes in the text file Social Security takes for tax year 2026, as a table you can search and a [CSV](efw2-2026-amount-positions.csv) you can load.

Every record is 512 characters. Amounts are in cents with no decimal point, right-aligned and padded with zeros: 11 characters for an employee, 15 for a total. So $1,234.56 in box 1 is `00000123456` in RW 188-198.

## Record order

| Record | What it is |
|---|---|
| RA | who is sending the file, once |
| RE | the employer |
| RW | one employee |
| RO | the same employee's less common amounts, right after that RW, only when there are any |
| RT | totals of the RW amounts |
| RU | totals of the RO amounts, only if the file has RO records |
| RF | end of file, with the number of RW records |

## Amounts in RW and RT

| W-2 box | Employee record | Totals record |
|---|---|---|
| 1 Wages, tips, other pay | RW 188-198 | RT 10-24 |
| 2 Federal tax withheld | RW 199-209 | RT 25-39 |
| 3 Social security wages | RW 210-220 | RT 40-54 |
| 4 Social security tax | RW 221-231 | RT 55-69 |
| 5 Medicare wages | RW 232-242 | RT 70-84 |
| 6 Medicare tax | RW 243-253 | RT 85-99 |
| 7 Social security tips | RW 254-264 | RT 100-114 |
| 10 Dependent care | RW 276-286 | RT 130-144 |
| 12 Code D | RW 287-297 | RT 145-159 |
| 12 Code E | RW 298-308 | RT 160-174 |
| 12 Code F | RW 309-319 | RT 175-189 |
| 12 Code G | RW 320-330 | RT 190-204 |
| 12 Code H | RW 331-341 | RT 205-219 |
| 11 Nonqualified, section 457 | RW 353-363 | RT 235-249 |
| 12 Code W | RW 364-374 | RT 250-264 |
| 11 Nonqualified, not 457 | RW 375-385 | RT 265-279 |
| 12 Code Q | RW 386-396 | RT 280-294 |
| 12 Code C | RW 408-418 | RT 310-324 |
| 12 Code V | RW 419-429 | RT 340-354 |
| 12 Code Y | RW 430-440 | RT 355-369 |
| 12 Code AA | RW 441-451 | RT 370-384 |
| 12 Code BB | RW 452-462 | RT 385-399 |
| 12 Code DD | RW 463-473 | RT 295-309 |
| 12 Code FF | RW 474-484 | RT 400-414 |

## Amounts in RO and RU

| W-2 box | Employee record | Totals record |
|---|---|---|
| 8 Allocated tips | RO 12-22 | RU 10-24 |
| 12 Code R | RO 34-44 | RU 40-54 |
| 12 Code S | RO 45-55 | RU 55-69 |
| 12 Code T | RO 56-66 | RU 70-84 |
| 12 Code M | RO 67-77 | RU 85-99 |
| 12 Code N | RO 78-88 | RU 100-114 |
| 12 Code Z | RO 89-99 | RU 115-129 |
| 12 Code EE | RO 111-121 | RU 145-159 |
| 12 Code GG | RO 122-132 | RU 160-174 |
| 12 Code HH | RO 133-143 | RU 175-189 |
| 12 Code II | RO 144-154 | RU 190-204 |
| 12 Code A | RO 155-165 | RU 205-219 |
| 12 Code B | RO 166-176 | RU 220-234 |
| 12 Code J | RO 177-187 | RU 235-249 |
| 12 Code K | RO 188-198 | RU 250-264 |
| 12 Code L | RO 199-209 | RU 265-279 |
| 12 Code P | RO 210-220 | RU 280-294 |
| 12 Code TA | RO 221-231 | RU 295-309 |
| 12 Code TP | RO 232-242 | RU 310-324 |
| 12 Code TT | RO 243-253 | RU 325-339 |

## Easy to get wrong

- 2026 has separate positions for box 12 codes A and B. Files made with a 2025 layout put them together.
- TA, TP and TT are new box 12 codes for 2026.
- The 2026 Social Security wage limit is $184,500 for boxes 3 and 7 together.
- An SSN you don't have yet is written as nine zeros, not left blank.
- The Employer Signature PIN is new for 2026: RE record, positions 319-328, written like S-123456-6. Blank unless the employer created one. If they did, SSA rejects a file without it.
- Excel drops leading zeros from SSNs, EINs and ZIP codes.

## Making the file from a spreadsheet

[This page](https://vendor-1099-csv.musunsai.workers.dev/w2-efw2?ref=github) turns an Excel or CSV payroll list into the full file and lists rows that need fixing. It's mine. Checking the list and a test file with the first 3 employees are free, the whole file is $39, and the list stays in your browser.

## Checking a file you already have

If your payroll program made the file, [this checker](https://vendor-1099-csv.musunsai.workers.dev/efw2-checker?ref=github) reads it in the browser and lists what it finds: lines that aren't 512 characters, totals and counts that don't add up, SSNs and EINs that can't be real, a bad Employer Signature PIN. The report is free. It can also write a file with the lengths, counts and totals corrected, free up to 3 employees and $39 above that. It's mine too, and it doesn't check every field.

## Adding overtime (code TT) to a finished file

Box 12 code TT, qualified overtime, is required for the first time on 2026 W-2s. To put it in a file that was made without it:

1. Find the employee's RW line. If the next line is RO, use it. If not, add an RO line there, with every amount field filled with zeros.
2. Write the amount in RO 243-253, in cents. Only the extra half of time-and-a-half counts, so $45 an hour on a $30 rate is $15 an hour here.
3. If the employer had no RU line, add one right after RT. RU 3-9 is the number of RO lines, and the code TT total goes in RU 325-339.
4. Cash tips work the same way with code TP (RO 232-242, RU 310-324). They also need an occupation code in RW 490-492.

[This page](https://vendor-1099-csv.musunsai.workers.dev/w2-code-tt?ref=github) does those steps from a spreadsheet of SSNs and amounts. It's free up to 3 employees and $39 above that.

## Source and limits

The positions follow the 2026 specification [as published by the Ohio Department of Taxation](https://dam.assets.ohio.gov/image/upload/tax.ohio.gov/employer_withholding/2026-2027%20NYP%20Updates/2026_W2_Specs_V1.pdf), compared with the 2025 SSA text. I haven't run a file through SSA's AccuWage. Puerto Rico and territory amounts, state (RS) records and W-2c aren't covered. Check SSA's own publication before you file. If AccuWage disagrees with a position here, please open an issue.

Not affiliated with the SSA or the IRS, and not tax advice.
