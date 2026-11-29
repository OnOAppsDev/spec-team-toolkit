# LLD Template — Web + Backend

Use this structure for every LLD. Section numbers and appendix letters never change, so documents in different languages and different projects map one-to-one. Section titles are localized to the document language (Hebrew by default); IDs, technical identifiers, API field names, and data types stay in English.

A section that doesn't apply keeps its heading, with one line: `לא רלוונטי לפיצ'ר זה – <reason>` (or the equivalent in the document language). Don't delete it and don't renumber the sections after it. Don't add mandatory sections, tables, or columns beyond those below.

**The body is for the reader who approves or builds.** Sections 1–6 hold only what the client needs to approve the scope and what development and QA need to build and test it. Material that serves traceability and project management — sources, source-reading rules, development readiness, closed items — goes to the appendices.

## Project profile

Three settings are fixed once per project (not per document) and recorded wherever the project keeps its cross-document decisions — or, when the project has no such place, as a short block at the top of Appendix A in every document. They change how sections 3.1, 5.3 and 5.4 are filled:

| Setting | Values | Effect |
|---|---|---|
| System | New system / Changes to an existing system | Existing system: 5.4 has the column "חדש / קיים" and a migration line. New system: neither |
| Internal API contracts and database schema | In the LLD / In the development team's Detail Design (DD) | In the LLD: 5.3 specifies every internal operation in full, and the "(מוצע)" rules apply to 5.3–5.4. In DD: 5.3 holds external interfaces only, and 5.4 opens with a sentence saying the database schema is set in DD |
| Layers | Fixed for the whole project / Vary by document | Vary: 3.1 has the "שכבות מושפעות" table. Fixed: the table is omitted |

## Section map

| # | Hebrew title | English title | When |
|---|---|---|---|
| 1 | היסטוריית שינויים | Change History | Always |
| 2 | מקרא | Legend | Always |
| 3 | סקירה והיקף | Overview and Scope | Always |
| 4 | צד הגולש | Website Visitor | Always. No visitor side at all (a process-only feature): the heading stays with `לא רלוונטי לפיצ'ר זה – תהליך ללא ממשק משתמש`. Visitor side exists but its design hasn't arrived: `לא רלוונטי בשלב זה – ממתין לעיצוב`, and the section is added in a later version, keeping existing IDs |
| 5 | אינטגרציה וכללים עסקיים | Integration and Business Rules | When the feature calls any API (new or existing) or has a scenario crossing frontend, backend, or CMS beyond plain rendering of CMS content |
| 6 | צד העורך | Content Editor | When a CMS manages any part of the feature |
| נספח א | מקורות וכללי קריאה | Appendix A – Sources and Source-Reading Rules | Always |
| נספח ב | מוכנות לפיתוח | Appendix B – Development Readiness | Always |
| נספח ג | נושאים שנסגרו | Appendix C – Closed Items | When any item, scenario or rule has been closed |

## ID scheme

Every component, field, rule, scenario, API operation, open item, and assumption has a unique ID. Other rows reference it by ID instead of repeating its content.

| Code | Meaning | Defined in |
|---|---|---|
| `CAP-xx` | Capability of the feature – the unit of understanding and of development readiness | 3.1 |
| `SR-xx` | Source-reading rule – how a source is read: what is valid, superseded, interpreted, or how a conflict was resolved | Appendix A |
| `UI-xx` | Displayed component | 4.4 |
| `CMS-xx` | Field a content editor fills in | 6.4 |
| `BR-xx` | Business rule | 5.1 |
| `SC-xx` | Cross-system scenario | 5.2 |
| `API-xx` | Interface or API operation the feature uses — internal (when the project profile puts internal contracts in the LLD) or external; new, changed, or existing (existing: link only) | 5.3 |
| `BQ-xx` / `TQ-xx` | Open question — business / technical | End of the section it belongs to; Appendix C once closed |
| `AS-xx` | Assumption — not yet confirmed, or a confirmed working assumption whose change would require updates | End of the section it belongs to; Appendix C once closed |

A closed item, scenario or rule keeps its ID and moves to Appendix C, marked "נסגר" with a pointer to where the decision now lives.

Reference rules:

- **Code plus short name.** Write the code followed by a short name — `SC-01 חישוב תוצאות`, `BR-05 פילטר לפי תג` — so the reader understands it without looking it up. When the name already appears in the same sentence, the code alone in parentheses is enough.
- **Say shared things once.** When the same reference would repeat on every row of a table (for example, every rule's execution location is "to be decided by the development team"), state it once above the table instead.
- **Range references** such as `` `CMS-20` עד `CMS-35` `` count as references to every ID in the range.
- **Definitions** are the first cell of a table row (`| UI-01 |`), a list item that starts with the code (`` - `BQ-01` name: … ``), or a heading that starts with the code (`#### SC-01 – …`). `scripts/trace_check.py` relies on these three forms.

## Skeleton

```md
# מסמך אפיון LLD – [שם הפיצ'ר]

**סטטוס:** DRAFT
**פרויקט:** [שם הפרויקט]
**מסמך אושר ע"י:** [לפי הפרויקט]
**עודכן לאחרונה:** [DD/MM/YYYY]

## 1. היסטוריית שינויים

| תאריך | גרסה | תיאור השינוי | מחבר השינוי |
|---|---|---|---|
| [DD/MM/YYYY] | 0.1 | [תיאור] | [שם] |

## 2. מקרא

[טבלת הקודים מסעיף "ID scheme", רק עם הקודים שמופיעים במסמך.]

| קוד | משמעות |
|---|---|
| `CAP-xx` | יכולת (3.1) |

המקורות וכללי הקריאה – נספח א. המוכנות לפיתוח – נספח ב. נושאים שנסגרו – נספח ג.

## 3. סקירה והיקף

### 3.1 תיאור הפיצ'ר
[פסקת פתיחה: מה הפיצ'ר כולו עושה, למי, ואיך היכולות שלו מתחברות זו לזו.]

[תרשים התהליך העסקי מקצה לקצה – כשהפיצ'ר הוא תהליך. לפי ההנחיות, שואלים לפני שמייצרים.]

[שכבות מושפעות – רק כשהשכבות משתנות בין מסמכי הפרויקט (פרופיל הפרויקט):]

| שכבה | מושפעת? | פירוט |
|---|---|---|
| Web UI | [כן / לא / ממתין לעיצוב] | [סעיף 4] |
| Backend | [חדש / משתנה / שימוש בקיים / לא] | [סעיף 5] |
| CMS | [כן – <CMS וגרסה> / לא] | [סעיף 6] |

#### CAP-01 – [שם היכולת]

**מטרה עסקית:** [איזו בעיה היכולת פותרת ולמי. משפט או שניים.]

**מה היכולת עושה:** [פרוזה של 3–8 משפטים: מה מפעיל אותה, מה קורה בדרך ומה התוצאה. כתוב כך שקורא שלא היה בראיון יבין בלי לפתוח סעיף אחר.]

**מי מפעיל ומי מושפע:** [תפקידים, מערכות, תהליכים אוטומטיים.]

**קריטריונים לקבלה:** [חובה כשסעיף 4 לא רלוונטי או נדחה. קריטריונים שניתן לבדוק, עם הפניה ל-`BR-xx` / `SC-xx`.]
- [קריטריון]

**פירוט:** [הפניות לכללים, לתרחישים ולישויות של היכולת.]

### 3.2 מחוץ להיקף
- [פריט]

## 4. צד הגולש

### 4.1 סיפור משתמש
[מטרת הגולש.]

### 4.2 תנאים מקדימים
- [תנאי]

### 4.3 הנחות יסוד ואילוצים
- [הנחה או אילוץ שאושרו]

### 4.4 טבלת רכיבים

| ID | רכיב | תיאור ופרטים | מקור התוכן | לוגיקה ומצבים | המחשה |
|---|---|---|---|---|---|
| UI-01 | [שם] | [מה מוצג, כולל אייקונים] | [`CMS-xx` שם / `API-xx` → `field.path` / מילון `key` / קבוע / נגזר – `BR-xx`, או הכלל בעמודת הלוגיקה כשסעיף 5 לא רלוונטי] | [מצבים ומקרי קצה; עבור API: מתי נקרא, הצלחה/ריק/שגיאה/כשל חלקי] | [צילום מסך או קישור Figma] |

### 4.5 רספונסיביות ונגישות
[רק דרישות ייחודיות לפיצ'ר וחריגות מההתנהגות הסטנדרטית של סביבת הפיתוח.]

| נושא | דרישה | רכיבים |
|---|---|---|
| [רספונסיביות / נגישות] | [דרישה] | [`UI-xx`] |

### 4.6 קריטריונים לקבלה
- [קריטריון שניתן לבדוק, עם הפניה ל-`UI-xx` / `SC-xx`]

### 4.7 נושאים פתוחים והנחות

**נושאים עסקיים פתוחים**
- `BQ-01` [שם קצר]: [שאלה]

**נושאים טכניים פתוחים**
- `TQ-01` [שם קצר] (בעלים: [אנליסט / צוות פיתוח / ...]): [שאלה]

**הנחות**
- `AS-01` [שם קצר]: [הנחה]

## 5. אינטגרציה וכללים עסקיים

### 5.1 כללים עסקיים

[הכללים מקובצים לפי יכולת. חובות שהמסמך מטיל על מסמכים אחרים, כשיש כאלה, בקבוצה נפרדת בסוף.]

**`CAP-01` – [שם היכולת]**

| ID | כלל | פירוט | מקור |
|---|---|---|---|
| BR-01 | [שם] | [התנהגות בלבד: הכלל המלא, כולל המערכת שמבצעת אותו או "ייקבע ע"י צוות הפיתוח" עם הפניה ל-TQ. כלל חסום מסומן "חסום – `BQ-xx`"] | [סעיף במקור / `SR-xx` / החלטה רוחבית. ריק כשהכלל נקבע בראיון] |

### 5.2 תרחישים חוצי מערכות

#### SC-01 – [שם התרחיש]

| היבט | פירוט |
|---|---|
| סוג | [אינטראקציה של משתמש / תהליך רקע מתוזמן / תהליך רקע שמופעל מאירוע] |
| תזמון | [רק בתהליך מתוזמן: תדירות ושעה, או הפניה ל-TQ] |
| טריגר | [פעולות או אירועים שמפעילים, עם `UI-xx`] |
| מקורות נתונים | [`CMS-xx`, `API-xx`, מקורות חיצוניים] |
| כללים | [`BR-xx`, ומי מבצע כל אחד] |
| קלט | [מה עובר בין המערכות] |
| פלט | [מה חוזר ולאן] |
| מה הגולש רואה | [טעינה / הצלחה / ריק / שגיאה / כשל חלקי, עם `UI-xx`. כשאין צד גולש, השורה נקראת "מי מקבל את התוצאה": משתמש מושפע, יומן, מערכת אחרת] |
| שלבים | [חובה כשיש בתרחיש יותר מפעולה אחת: רשימה ממוספרת של השלבים, ומי מבצע כל שלב, כולל ענפי כשל] |

### 5.3 ממשקים וחוזי API

[כשפרופיל הפרויקט קובע שחוזים פנימיים נכתבים ב-DD: הסעיף נקרא "ממשקים חיצוניים", מכיל רק את טבלת הממשקים ואת ה-`API-xx` של ממשקים חיצוניים, וכשאין כאלה – "לא רלוונטי לפיצ'ר זה – אין ממשקים חיצוניים". כשהחוזים הפנימיים באפיון ואין ממשקים חיצוניים – במקום הטבלה: "אין ממשקים חיצוניים".]

| ממשק | שימוש | כשהוא לא זמין |
|---|---|---|
| [מערכת או שירות חיצוני, עם `API-xx` כשיש] | [`BR-xx` / `SC-xx`] | [מה קורה ואיך זה משפיע על המשתמש] |

#### API-01 – [שם הממשק החיצוני]

- **בעלים:** [מי מגדיר ומתחזק את הממשק]
- **סוג:** [REST / OData / קובץ / תור, ומי כותב את השליפות]
- **שימוש:** [`BR-xx`, `SC-xx`]
- **מה המערכת צריכה ממנו:** [פעולות ונתונים, כדרישה פונקציונלית]
- **חוזה:** [קישור, או טבלת הנתונים שהתקבלה, או "חסום – `BQ-xx`"]

[חוזים פנימיים – רק כשפרופיל הפרויקט קובע שהם באפיון. כל פעולה שהפיצ'ר משתמש בה מקבלת `API-xx`. פעולה קיימת: שורה אחת עם קישור לחוזה והשדות שהפיצ'ר צורך, בלי לשכפל את החוזה. פעולה חדשה או משתנה: בלוק מלא, עם "(מוצע)" ליד כל ערך שמוצע לפי המוסכמות ועוד לא אושר ע"י צוות ה-Backend.]

#### API-01 – `[METHOD] /path` (קיים)

[קישור לחוזה]. שדות בשימוש: `[field]`, `[field]`.

#### API-02 – `[METHOD] /path` (מוצע)

- **מטרה:** [משפט אחד]
- **הרשאה:** [תפקיד / scope / ללא]
- **Request (מוצע):** [ללא גוף, כשאין]
  ```json
  { }
  ```
- **Response – הצלחה ([status]) (מוצע):**
  ```json
  { }
  ```
- **ולידציה:** [כללים לכל שדה בבקשה, כשיש קלט]
- **שגיאות:**

| Status | מצב | Body | מה הגולש רואה |
|---|---|---|---|
| [status לפי המוסכמה, או status (מוצע)] | [מצב] | [מבנה, `errorCode`: `VALUE` (מוצע)] | [`UI-xx` / התנהגות] |

- **תאימות לאחור:** [רק כשמשנים חוזה קיים]

### 5.4 מודל נתונים

[כשפרופיל הפרויקט קובע שהסכמה נכתבת ב-DD: "סכמת בסיס הנתונים – טבלאות, מפתחות, טיפוסים פיזיים ושמות סופיים – נקבעת ב-Detail Design של צוות הפיתוח. השמות כאן מוצעים, כדי שמסמכים אחרים יוכלו להפנות אליהם."]

| ישות | שדה | סוג | אילוצים | חדש / קיים | הערות |
|---|---|---|---|---|---|
| [entity] | [field] | [type לוגי] | [required, unique...] | [חדש / קיים – רק במערכת קיימת] | [הערות] |

[במערכת קיימת: השלכות מיגרציה על נתונים קיימים, או "אין". שינויי סכמה ב-CMS נכתבים בסעיף 6.4 בלבד.]

### 5.5 ערכים התחלתיים

[ערכים שנטענים בהתקנה: רשימות קבועות, תפקידים, קטלוגים, פרמטרים ראשוניים. לכל טבלה – המקור. כשאין: "לא רלוונטי לפיצ'ר זה – אין ערכים התחלתיים".]

| רשימה | ערכים | מקור |
|---|---|---|
| [שם] | [ערך; ערך] | [סעיף במקור / `SR-xx`] |

### 5.6 נושאים פתוחים והנחות
[באותו מבנה כמו 4.7.]

## 6. צד העורך

### 6.1 סיפור משתמש
[מטרת עורך התוכן.]

### 6.2 תנאים מקדימים
- [תנאי]

### 6.3 הנחות יסוד ואילוצים
- [למשל: מספר המופעים המותר של התבנית]

### 6.4 מבנה התוכן ושדות
[משפט פתיחה לכל תבנית: מה עורך התוכן מזין כשהוא משלב את הרכיב או יוצר את הדף. אופן חלוקת הטבלאות נתון לשיקול האנליסט – ראו `lld_instructions.md`.]

#### 6.4.1 [שם התבנית או סוג התוכן]

| ID | שם שדה | תיאור | סוג שדה ([CMS וגרסה]) | חובה | בקרות ומגבלות | הערות לעורך |
|---|---|---|---|---|---|---|
| | **[רמה / קבוצה בהיררכיה]** | | | | | |
| CMS-01 | [שם] | [תפקיד השדה] | [שם העורך המדויק] | [כן / לא] | [ולידציה, מגבלות, ברירת מחדל כשרלוונטי] | [הנחיות לעורך] |

### 6.5 אופן הגעת התוכן לאתר

| שדה | נצרך ב- | עיבוד | התנהגות כשהתוכן חסר |
|---|---|---|---|
| [`CMS-xx`] | [`UI-xx` / `SC-xx` / `API-xx`] | [מיפוי, טרנספורמציה] | [fallback] |

[caching ועדכניות, או הפניה ל-TQ.]

### 6.6 הרשאות

| יחידה / תפקיד | קבוצה | יצירה | עריכה | אישור | פרסום |
|---|---|---|---|---|---|

### 6.7 Work Flow
[הפניה לתהליך קיים, או תיאור תהליך האישור והפרסום.]

### 6.8 קריטריונים לקבלה
- [קריטריון שניתן לבדוק]

### 6.9 נושאים פתוחים והנחות
[באותו מבנה כמו 4.7.]

## נספחים

### נספח א – מקורות וכללי קריאה

[פרופיל הפרויקט – רק כשאין לפרויקט מקום להחלטות רוחביות: "**פרופיל הפרויקט:** מערכת – [חדשה / קיימת]; חוזים פנימיים וסכמת DB – [באפיון / ב-DD]; שכבות – [קבועות / משתנות]".]

| מקור | קישור | סטטוס |
|---|---|---|
| [מסמך דרישה / HLD / Figma / חוזה API / ריפו / אפיון מופנה / סיכום פגישה] | [קישור או –] | [נקרא / חסר / אין גישה – ומה נעשה במקום] |

**כללי קריאה.** [כללים שחלים על כל הפרויקט נרשמים במקום שהפרויקט קובע ומופנים לכאן לפי מזהה, בלי העתקה. כשאין: "אין – המקורות נקראו כלשונם".]

| ID | במקור | כלל הקריאה | נימוק | הוחלט ע"י |
|---|---|---|---|---|
| SR-01 | [מקור וסעיף, או סיכום פגישה ותאריך] | [מה תקף / מה מוחלף ובמה / איך מתפרש מונח / איך הוכרעה סתירה / מה לא נלקח בחשבון] | [למה] | [אנליסט / החלטה רוחבית / `BQ-xx` שנסגר] |

### נספח ב – מוכנות לפיתוח

[נכון לגרסה X. פרט שמסומן חסום לא ממומש ע"י השלמה עצמית – לא ע"י מפתח ולא ע"י כלי AI.]

| יכולת | סטטוס | ניתן לפתח עכשיו | חסום, ולמה | תלוי ב- |
|---|---|---|---|---|
| `CAP-01` [שם] | [ניתן לפיתוח / ניתן לפיתוח חלקית / חסום] | [מה] | [מה, ומה מותר בינתיים, או "לא לממש"] | [`BQ-xx`, `TQ-xx`, `AS-xx`, מסמך אחר, תלות חיצונית, עיצוב] |

### נספח ג – נושאים שנסגרו

[נשמרים כדי שהמזהים יישארו יציבים, ולא דורשים פעולה.]

| ID | נושא | סטטוס והכרעה |
|---|---|---|
| BQ-01 | [שם] | נסגר – [מי ומתי]: [ההכרעה, והפניה למקום שבו היא חיה עכשיו] |
```
