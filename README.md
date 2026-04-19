# ICT/SMC Asian Range Trading Strategy

This repository contains a professional TradingView strategy built with **Pine Script v5** based on Institutional Credit Theory (ICT) and Smart Money Concepts (SMC).

## Strategy Overview

The strategy focuses on the "Asian Range" as a liquidity anchor and seeks reversals or continuations when price expands outside this range and interacts with high-probability institutional zones.

### Core Logic

1.  **Asian Session Identification**:
    *   **Time**: 00:00–06:00 (Exchange Time).
    *   The strategy marks the High and Low of this period.
2.  **Trading Rules**:
    *   **No Trade Zone**: No trades are executed inside the Asian Range.
    *   **Short Bias**: Only look for Shorts when price is **above** the Asian High.
    *   **Long Bias**: Only look for Longs when price is **below** the Asian Low.
3.  **Automated Zone Detection**:
    *   **FVG (Fair Value Gap)**: Identifies price imbalances.
    *   **IFVG (Inverse FVG)**: Detects when an FVG is broken and acts as support/resistance.
    *   **BPR (Balanced Price Range)**: Identifies overlapping bull/bear imbalances.
    *   **UTZ (Upthrust Zone)**: Detects liquidity sweeps (Liquidity Grab).
4.  **Entry Conditions**:
    *   Price must interact with a detected zone outside the Asian range.
    *   **Confirmation**: Entry triggers on a candle close **below** the zone for Shorts or **above** the zone for Longs.
5.  **Risk Management**:
    *   **Stop Loss**: Placed at the opposite boundary of the trigger zone.
    *   **Take Profit**: Default 1:2 Risk-to-Reward (RR) ratio or targeting the opposite side of the Asian Range.

## Features

*   **Non-Repainting**: All signals and detections are confirmed on bar close.
*   **Highly Visual**: Automatically plots Asian Range lines, color-coded SMC zones, and entry/exit labels.
*   **Customizable**: Adjust session times, RR ratios, and toggle specific zone types in the settings.

## How to Use

1.  Copy the code from `ict_smc_strategy.pine`.
2.  Open **TradingView**.
3.  Open the **Pine Editor** at the bottom.
4.  Paste the code and click **"Add to Chart"**.
5.  Access **Settings** to customize the session time or risk parameters.

---

# אסטרטגיית מסחר ICT/SMC Asian Range

פרויקט זה מכיל אסטרטגיית מסחר מקצועית ל-TradingView שנכתבה ב-**Pine Script v5** המבוססת על מושגי ICT ו-SMC.

## סקירת האסטרטגיה

האסטרטגיה מתמקדת בטווח האסייתי (Asian Range) כעוגן נזילות ומחפשת היפוכים או המשכיות כאשר המחיר חורג מהטווח הזה ומתקשר עם אזורים מוסדיים בהסתברות גבוהה.

### לוגיקה מרכזית

1.  **זיהוי הסשן האסייתי**:
    *   זמן: 00:00–06:00 (זמן בורסה).
    *   האסטרטגיה מסמנת את הגבוה והנמוך של תקופה זו.
2.  **חוקי מסחר**:
    *   אין לסחור בתוך הטווח האסייתי.
    *   שורט (Short): רק מעל הגבוה האסייתי.
    *   לונג (Long): רק מתחת לנמוך האסייתי.
3.  **זיהוי אזורים אוטומטי**:
    *   **FVG**: זיהוי חוסר איזון במחיר.
    *   **IFVG**: זיהוי פריצה של FVG המשמש כעת כתמיכה/התנגדות.
    *   **BPR**: זיהוי חפיפה בין חוסר איזון שורי לדובי.
    *   **UTZ**: זיהוי "ניקוי נזילות" (Liquidity Grab).
4.  **תנאי כניסה**:
    *   אינטראקציה עם אחד האזורים מחוץ לטווח.
    *   **אישור (Confirmation)**: כניסה בסגירת נר מתחת לאזור (לשורט) או מעל האזור (ללונג).
5.  **ניהול סיכונים**:
    *   סטופ לוס (SL) בקצה האזור.
    *   тейק פרופיט (TP) ביחס סיכון/סיכוי של 1:2 או יעד בצד השני של הטווח האסייתי.

## דרישות טכניות

*   Pine Script v5 בלבד.
*   ללא Repainting.
*   קוד נקי ומודולרי.
