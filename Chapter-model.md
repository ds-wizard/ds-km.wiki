This page describes all objects of model, attributes and relations. This page correlates with JSON schema.

# Model entities

Legend for Core/Local attributes markings:

* **R** = required
* **O** = optional
* **X** = forbidden (can not contain this attribute)

## Chapter

Chapter is top-level object of the DS KM JSON files. Contains data about chapter but also some metadata.

| Attribute     | Core | Local | Type     | Notes                                                                                                                                                                      |
|---------------|:----:|:-----:|----------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| chapterid     |  R   | R     | integer  | Constained by minimal and maximal value.                                                                                                                                   |
| namespace     |  R   |  R    | string   | For core chapter must be "core" otherwise must be different (core chapter can not contain question localizations).                                                         |
| formatversion |  R   |  R    | integer  | Declares the version of JSON schema used (e.g. format). "Metadata" for easier handling with files.                                                                         |
| title         |  R   |  O    | string   | Title is required in core, but localization can override it or leave it the same.                                                                                          |
| text          |  O   |  O    | string   | Introduction text of chapter is always optional.                                                                                                                           |
| questions     |  R   |  R    | [Question](#question)[] | Array of questions in chapter, core chapter can contain only core questions (fully defined) but localization can contain also question localization - extension/override). |


## Question

| Attribute     | Core | Local | Type               | Notes                                                                                                |
|---------------|:----:|:-----:|--------------------|------------------------------------------------------------------------------------------------------|
| questionid    |   R  |   R   | integer   | Constrained by minimal value 1.                                                                      |
| namespace     |   X  |   O   | string | Only localization can define namespace of question (from which is extended/overriden).               |
| precondition  |   O  |   O   | [Precondition](#precondition)    | Question can "show up" only if different question is answered (can depend what the answer is).       |
| insertBefore  |   X  |   O   | [QuestionPointer](#question-pointer)    | New question in localization can explicitly require order by this attribute.                         |
| references    |   O  |   O   | [Reference](#reference)[]        | Define (or redefine) array of references for the question.                                           |
| addReferences |   X  |   O   | [Reference](#reference)[]        | Only localization (if namespace is specified) can add extra references to original ones.             |
| experts       |   O  |   O   | [Expert](#expert)[]           | Define (or redefine) array of experts for the question.                                              |
| addExperts    |   X  |   O   | [Expert](#expert)[]           | Only localization (if namespace is specified) can add extra experts to original ones.                |
| type          |   R  |   O   | string (enum)      | Question has a type which determines how answer will loot like (options, text field, numeric, etc.). |
| title         |   R  |   O   | string             | The question formulation.                                                                                        |
| text          |   O  |   O   | string             | Advice and description of question to provide respondent additional infomation for decision.         |

### Option Question

| Attribute  | Core | Local | Type            | Notes                                                                                 |
|------------|:----:|:-----:|-----------------|---------------------------------------------------------------------------------------|
| type       |  R   |   R   | string (enum)   | Must be "option", determines this specialization of [Question](#question).                       |
| answers    |  R   |   O   | [OptionAnswer](#option-answer)[] | Minimal length = 1                                                                    |
| addAnswers |  X   |   O   | [OptionAnswer](#option-answer)[]  | Only localization (if namespace is specified) can add extra answers to original ones. |

### Field Question

| Attribute  | Core | Local | Type            | Notes                                                                                 |
|------------|:----:|:-----:|-----------------|---------------------------------------------------------------------------------------|
| type       |  R   |   R   | string (enum)   | Must not be "option", determines this specialization of [Question](#question).                       |

Actual possible types of field questions are:

* **list** = list of string fields (respondent can add items)
* **number** = numeric answer (double or integer)
* **string** = single string field
* **text** = text are for longer strings such as some description
* **date** = date field

## Option Answer

| Attribute | Core | Local | Type    | Notes                                                 |
|-----------|:----:|:-----:|---------|-------------------------------------------------------|
| id        |   R  |   R   | integer | Constrained by minimal value 0.                       |
| label     |   R  |   R   | string  | Text of answer (typically just "Yes" or "No").        |
| advice    |   O  |   O   | string  | Optional advice to show up after picking this option. |

## Precondition

| Attribute  | Core | Local | Type    | Notes                                                                             |
|------------|:----:|:-----:|---------|-----------------------------------------------------------------------------------|
| answerid   |   O  |   O   | integer | [Answer](#option-answer) ID (minimum 0). If not specified, precondition takes any answer.           |
| questionid |   R  |   R   | integer | [Question](#question) ID (minimum 1).                                                          |
| namespace  |   O  |   O   | string  | Default value is the same namespace in which is precondition defined (innermost). |

## Reference

### Cross Reference

| Attribute  | Core | Local | Type          | Notes                                                                             |
|------------|:----:|:-----:|---------------|-----------------------------------------------------------------------------------|
| type       |   R  |   R   | string (enum) | Must be "xref", determines specialization of reference.                           |
| chapterid  |   R  |   R   | integer       | [Chapter](#chapter) ID with minimal and maximal value constraint.                             |
| questionid |   R  |   R   | integer       | [Question](#question) ID with minimal value 1.                                                 |
| namespace  |   O  |   O   | string        | Default value is the same namespace in which is precondition defined (innermost). |

### DMP Book Reference

| Attribute | Core | Local | Type          | Notes                                                      |
|-----------|:----:|:-----:|---------------|------------------------------------------------------------|
| type      |   R  |   R   | string (enum) | Must be "dmpbook", determines specialization of reference. |
| chapter   |   R  |   R   | string        | Chapter of the DMP book.                                   |

### URL Reference

| Attribute | Core | Local | Type          | Notes                                                  |
|-----------|:----:|:-----:|---------------|--------------------------------------------------------|
| type      |   R  |   R   | string (enum) | Must be "url", determines specialization of reference. |
| weblink   |   R  |   R   | string        | URI of referenced resource.                            |
| anchor    |   O  |   O   | string        | Text to show up instead of URI.                        |

## Question Pointer

| Attribute  | Core | Local | Type      | Notes                                                 |
|------------|:----:|:-----:|-----------|-------------------------------------------------------|
| chapterid  |   R  |   R   | integer   | [Chapter](#chapter) ID with minimal and maximal value constraint. |
| questionid |   R  |   R   | integer   | [Question](#question) ID with minimal value 1.                     |
| namespace  |   R  |   R   | namespace | Any namespace (in which question is defined).         |

## Expert

| Attribute | Core | Local | Type          | Notes                                                  |
|-----------|:----:|:-----:|---------------|--------------------------------------------------------|
| name      |   R  |   R   | string        | Full name of the expert.                               |
| email     |   O  |   O   | string        | Email address to contact the expert.                   |
| class     |   O  |   O   | string (enum) | Can be "individual" (default value) or "organisation". |

# Additional constraints

* All referenced objects must exist (namespace, chapterid, questionid, answerid).
* Preconditions and crossreferences in Core can not reference localizations.
