1. **[[Directory structure]]** = check if required folders/files exist in order to load DS KM and also if forbidden directory naming is being not used
2. **JSON validity** = check if all DS KM JSON files have valid JSON syntax (e.g. are loadable)
3. **JSON schema** = validate the content of each DS KM JSON chapter file by actual chapter JSON schema, if not valid, try older (via `formatversion` attribute) and mark it with a _deprecated_ warning
4. **Naming conventions** = check if the file/folder naming is in accordance with content of file (e.g. number `{n}` of chapter in name `chapter{n}.json` is the same as value of attribute `chapterid` inside)
5. **Content consistency** = check if content is consistent (references):