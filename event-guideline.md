# Event plan for 2027

Use the printed `Taschenkalender_2027.pdf` for dates and weekly crews and the
local `data/list-users.json` for personnel numbers, ranks and qualifications.
Keep both sources and the generated workbook private. Save the workbook at
`assets/year-2027/event-plan-2027.xlsx`. Git ignores operational assets
outside `assets/examples/`.

Keep `Termine` first and active for conversion. Use `Taschenkalender` to check
the dates against the printed calendar. Enter dates and times as native Excel
values in local time (`Europe/Rome`). Use a unique `<kind>-YYYY-MM-DD` ID
based on the start date. For a restricted event, separate the exact
`personnel_number` values with `;`. Leave `participants` empty for everyone.

## Events for everyone

Enter every **Übung** from 20:00 to 21:00. For the dates below, set
`all_date` to `FALSE` and use **09:00–10:00** on the same day. These are
the agreed conversion times. They also apply to Weihnachtsfeier.

| Date in 2027 | Summary in Termine | Printed label, if different |
|---|---|---|
| 9 January | 6-Wehren-Rennen | |
| 30 January | Bez.-Ski/Rodel-Renn | |
| 6 February | Ball | |
| 26 February | Jahreshauptversammlung | Jahreshauptvers. |
| 3 April | Bezirksfeuerwehrtag | |
| 6 June | Herz Jesu | |
| 13 June | 150-Jahr-Feier | |
| 7 August | Ausflug | |
| 8 August | Ausflug | |
| 18 December | Weihnachtsfeier | Weih.-feier |

The calendar lists **Ausflug** on both days. Keep a separate event for each
date. **Floriani** has no printed date in 2027, so omit it. Skip other
holidays and annotations unless the plan explicitly includes them.

## Duty shifts

- Read each crew from its Monday–Sunday week. Assign one **Nachtdienst** per
  night from 22:00 to 07:00 the following day. The opening partial week
  covers 1–3 January. The last shift ends at 07:00 on 27 December. The week
  beginning 27 December has no printed crew.
- For the 13 Sundays from 20 June through 12 September inclusive, replace
  both weekend night shifts with one **Wochenenddienst** from Saturday
  22:00 to Monday 07:00. Keep the same crew throughout. Ferragosto falls
  on Sunday 15 August and is covered by the 14–16 August shift.

## Restricted meetings and exercises

| Event | Time | Participants in the 2027 plan |
|---|---|---|
| Atemschutz | 20:00–21:00 | The 25 members of the printed duty crews with the `Atemschutzträger` qualification |
| Sitzung | 20:00–21:00 | Members with rank `KDT`, `KDT-STV`, `ZKDT` or `GKDT`, or with `Ausschussmitglied`, `Schriftfuehrer`, `Kassier` or `Geraetewart` |

Match `atemschutztraeger` to `Atemschutzträger`. The earlier guideline's
`geraewart` refers to `Geraetewart` in the member list.

## Formatting and verification

Apply each fill across columns A–J. Leave all other event rows unfilled.

| Event | Colour | Hex |
|---|---|---|
| Übung | Blue | `BDD7EE` |
| Atemschutz | Green | `C6E0B4` |
| Sitzung | Yellow | `FFF2A8` |
| Weihnachtsfeier | Red | `F4B6B6` |

A full conversion should produce **396 events with none skipped**. Check
334 Nachtdienste, 13 Wochenenddienste, 20 Übungen, 7 Atemschutz events,
12 Sitzungen and 10 morning events. Every personal calendar includes the
30 shared events plus only the assignments for that personnel number.

## 2026 archive

The local 2026 plan, `assets/year-2026/event-plan-2026.xlsx`, uses
`data/taschenkalendar-2026.pdf` from October onward. It has nightly
22:00–07:00 shifts, the same evening event times and an all-day
Weihnachtsfeier. Keep those rules with the archived plan.

