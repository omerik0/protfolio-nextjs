# 12 הכללים של הראל להוספת פיצר

כל PR עובר את כל השלבים לפי הסדר.

1. **scope** - מגדירים מה נכנס ל-PR ומה נשאר בחוץ.
2. **gather context** - קוראים את הקוד הרלוונטי ואת המדריכים ב-`node_modules/next/dist/docs/`.
3. **plan** - כותבים תוכנית קצרה.
4. **iterate on the plan** - מחדדים אותה עד שהיא מאושרת.
5. **build** - כותבים את הקוד.
6. **checkpoint** - commit קטן.
7. **static checks** - `lint`, `typecheck`, `prettier`, `vitest`.
8. **manual review** - סקירה עצמית של ה-diff.
9. **repeat** - חוזרים על התיקונים אם נמצאו בעיות.
10. **bug bash** - מנסים לשבור את הפיצר ובודקים מקרי קצה.
11. **Red Queen** - בסוף כל code review יוצרים או מעדכנים skill עם המוסכמות שנלמדו. אם נשארו פערים, ה-skill משתפר או משתנה.
12. **human PR review** - אדם מאשר את ה-PR ידנית. לא ממזגים ולא מפעילים auto-merge.
