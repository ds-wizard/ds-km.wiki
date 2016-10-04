## Input

* DS KM data root (datamodel folder of this repository)
* List of _desired_ localization names

## Process steps

* Load all DS KM data
* Create list of _to-process_ namespaces
  * Add "core" to  _to-process_ list
  * For each _desired_ localization: add it to _to-process_ list and browse this localization for required localization (via cross references, question extension, precondition, etc.). Each required namespace add to desired if not already in desired or _to-process_ lists.
  * Remove all data from namespaces that are not in the _to-process_ list
  * **!!!** Order of namespaces in the list matters
* Make unified chapters
  * Make list of chapters: add "core" chapters, chapters from localization can overwrite attributes if defined
    * If question contains `namespace` attribute, then insert it into target question (desired namespace, same chapter id, same question id) to the `extensions` list
    * Else add question to common chapter
* Apply extensions
* Reorder questions (`insertBefore`)
* Apply preconditions (make tree)

## Output

* (Pre)compiled JSON

