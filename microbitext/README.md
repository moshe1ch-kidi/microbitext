# microbitext: הרחבות ל-M-micro:bit

בתיקייה הזאת נמצא הקובץ `microbitext.json`, הגלריה של ההרחבות. התוכנה M-micro:bit (Course v5) קוראת אותו מהכתובת:

```
https://ev3kids.org/microbitext/microbitext.json
```

אם אין אינטרנט, או שהקובץ עוד לא הועלה, התוכנה משתמשת בעותק שנמצא בתוכה.

## הוספת הרחבה מכתובת

בחלון **➕ הרחבות** מדביקים אחת מהכתובות האלה:

- קישור לתיקייה ב-GitHub, למשל `https://github.com/USER/REPO/tree/main/microbitext`
- קישור למאגר עצמו, למשל `https://github.com/USER/REPO` (התוכנה מחפשת `microbitext.json` בשורש ובתיקייה `microbitext`)
- קישור ישיר לקובץ `.json`

## מבנה הקובץ

קובץ אחד יכול להכיל הרחבה אחת או כמה הרחבות:

```json
{
  "microbitext": 1,
  "version": "2026-12-24",
  "extensions": [
    {
      "id": "buzzer",
      "version": 1,
      "icon": "🔔",
      "colour": "#AA3377",
      "tags": ["sensors"],
      "name": {"en": "Buzzer", "he": "זמזם", "ar": "طنّان", "es": "Zumbador"},
      "description": {"en": "A buzzer on one pin", "he": "זמזם על יציאה אחת"},
      "helper": "def _bz(p, s):\n  p.write_digital(s)",
      "sim": "import simjs as _xj\ndef _bz(p, s):\n  _xj.extset('buzzer.bz', 'P' + str(p._n), s)",
      "parts": {"bz": {"kind": "lamp", "colour": "#FFB000", "label": {"en": "Buzzer", "he": "זמזם"}}},
      "blocks": [
        {"id": "on", "kind": "statement",
         "text": {"en": "buzzer on %1 %2", "he": "זמזם ב-%1 %2"},
         "args": [
           {"name": "P", "type": "pin", "default": "pin0"},
           {"name": "S", "type": "dropdown", "options": [[{"en": "on", "he": "פועל"}, "1"], [{"en": "off", "he": "כבוי"}, "0"]]}
         ],
         "code": "_bz({P}, {S})"}
      ]
    }
  ]
}
```

| שדה | מה זה |
|---|---|
| `id` | שם באנגלית, אותיות קטנות, בלי רווחים |
| `name`, `description` | טקסט, או טקסט לכל שפה: `en`, `he`, `ar`, `es` |
| `helper` | קוד MicroPython שנכנס ל-micro:bit פעם אחת, רק כשמשתמשים בהרחבה |
| `sim` | (לא חובה) קוד שמחליף את `helper` בסימולטור |
| `helpers` | (לא חובה) קוד נפרד לכל אפשרות ברשימה: באפשרות כותבים `["שם", "ערך", "מפתח"]`, ורק הקוד של האפשרות שנבחרה נכנס ל-micro:bit. כך בנויה הרחבת הרובוט עם 14 הדגמים |
| `simModules` | (לא חובה) מודולים מדומים לסימולטור, למשל `neopixel` |
| `parts` | (לא חובה) רכיבים שמופיעים בסימולטור: `pixels`, `servo`, `screen`, `slider`, `switch`, `lamp`, `value`, `wheels` |
| `blocks` | הלבנים: `statement` (פקודה), `reporter` (ערך), `boolean` (כן/לא) |
| `text` | הטקסט של הלבנה. `%1`, `%2` הם המקומות של הקלטים |
| `args` | הקלטים: `number`, `text`, `bool`, `pin` (P0–P16), `apin` (P0–P2), `colour`, `dropdown` |
| `code` | הקוד של הלבנה. `{P}` מוחלף בערך של הקלט `P` |

**בסימולטור:** הקוד בשדה `sim` קורא לרכיבים בעזרת `_xj.extget('id.part', 'P0')` לקריאת ערך ו-`_xj.extset('id.part', 'P0', value)` להצגה. להרחבה בלי `sim`, לבנים שמחזירות ערך מקבלות מחוון בסימולטור, ופקודות לא עושות כלום.

**בטיחות:** קובץ הרחבה לא מריץ JavaScript בדף. הוא מוסיף רק לבנים וקוד MicroPython.
