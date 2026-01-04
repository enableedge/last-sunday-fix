# Last Sunday - Bug Fix Fork

This is a bug-fixed version of the "Last Sunday: reminder of life rushing by" Chrome extension by [Paras Chopra](https://twitter.com/paraschopra).

Original extension: [Chrome Web Store](https://chrome.google.com/webstore/detail/the-last-sunday-reminder/aiojhapcgfgmiacbbjfgedhlcchmpelh)

## Bug Fixed

**Issue:** The first week of a new year was incorrectly shown as "spent" (red) even though it hadn't ended yet.

**Fix:** Changed `<=` to `<` in `main.js` line 114:

```diff
- if(curWeekOfYear <= this_week) weekBlock='weekBlockSpent';
+ if(curWeekOfYear < this_week) weekBlock='weekBlockSpent';
```

This ensures the current week shows as "left" (green) instead of being prematurely marked as "spent" (red).

## Installation

1. Download or clone this repository
2. Open Chrome/Brave and go to `chrome://extensions/` or `brave://extensions/`
3. Enable "Developer mode" (toggle in top right)
4. Click "Load unpacked" and select this folder

## Testing

Open `test.html` in a browser to run edge case tests covering:
- Current week handling (the bug fix)
- Leap years
- 53-week years (2020, 2026)
- ISO week boundary behavior
- Year transitions

## Credits

- Original extension by [Paras Chopra](https://paraschopra.com)
- Bug fix contributed by the community
