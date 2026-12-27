# free-arabic-templates

A small, documented set of Arabic Excel templates. مجموعة صغيرة وموثقة من نماذج إكسل العربية.

## What is inside / المحتويات

| File | What it is |
|---|---|
| `payroll-ar.xlsx` | مسير رواتب لثلاثة موظفين، مع ورقة إعدادات للنسب |
| `attendance-ar.xlsx` | كشف حضور وانصراف لشهر كامل |
| `cash-book-ar.xlsx` | دفتر نقدية يومي برصيد يتحرك وحده |

Each file is a working example, not a blank form: the sample rows show how the columns are used, and the formulas are open (no password, no hidden sheets).

## The formulas

**payroll-ar.xlsx** — sheet «الإعدادات» holds the insurance rate, the days-in-month divisor and the tax rate; the payroll sheet reads from it.

- Gross: `=SUM(D2:G2)`
- Absence deduction: `=(D2+E2+F2)/الإعدادات!$B$3*H2` — overtime is left out of the day rate on purpose.
- Insurance: `=(D2+E2)*الإعدادات!$B$1` — basic plus housing only, in this example.
- Net: `=J2-K2-L2-I2`

**attendance-ar.xlsx** — three columns most sheets forget: the type of absence, who approved it, and whether the document arrived.

- Absence days: `=COUNTIF(E2:E31,"غائب")`
- Absences with no document: `=COUNTIFS(E2:E31,"غائب",H2:H31,"لا")`

**cash-book-ar.xlsx** — every movement on one line, the balance follows.

- First row: `=D2-E2`
- Next rows: `=F2+D3-E3`
- Expected cash in the drawer: total receipts minus total payments.

## Use / الاستخدام

1. Download the file and open it in Excel or LibreOffice.
2. Change the rates in the settings sheet first, and check them against the official source for your country.
3. Test one row by hand before entering real data.

The sheets are right-to-left. Column order follows how the document is filled in on paper, not how it looks on screen.

## Contributing / المساهمة

Open an issue and describe the document, who fills it in, and who signs it. Please remove personal data from any sample.

The full Excel collection is on [namazejplus.com](https://namazejplus.com/excel/).
