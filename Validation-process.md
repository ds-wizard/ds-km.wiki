1. **[[Directory structure]]** = check if the required folders/files exist in order to load the DS KM and also if the forbidden directory naming is being not used
2. **JSON validity** = check if all the DS KM JSON files have a valid JSON syntax (e.g. are loadable)
3. **JSON schema** = validate the content of each DS KM JSON chapter file by actual chapter JSON schema; if not valid, try the older one (via the `formatversion` attribute) and mark it with a _deprecated_ warning
4. **Naming conventions** = check if the file/folder naming is in accordance with the content of file (e.g. number `{n}` of chapter in name `chapter{n}.json` is the same as the value of attribute `chapterid` inside)
5. **Content consistency** = check if the content is consistent (references):