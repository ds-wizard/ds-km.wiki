There are two main parts of DS Knowledge Model. First is **Core** which contains DS questionnaire data across all specific domains. On the other hand there is **Localization** part where each localization extends or overrides core data (or even other localization data). By picking and combining desired localizations you create final set of questionnaire data which can be used to create DS plans.

## Namespaces

For referencing core and specific localizations we use namespaces. Each [chapter](Chapter-model#Chapter) has defined namespace as attribute, it should also coincide with name of folder in [directory structure](Directory-structure). All core chapters have namespace "core", localizations must have different (unique) namespace. 

If localization wants to change some [question](Chapter-model#Question) it must fill namespace attribute by this [question](Chapter-model#Question) identified by id. Then the question is in "localization mode" and attributes like `addExperts` or `addReferences` can be used, other change from required to optional, etc. 

If localization wants to add some [question](Chapter-model#Question) it will contain just normal question as in core. It can moreover use `insertBefore` attribute to place the [question](Chapter-model#Question) before some other [question](Chapter-model#Question) (either from core or localization). When two questions have same value for this attribute ID (and then namespace) will decide the priority.

## Dependencies

Dependencies are introduced by using [question](Chapter-model#Question) changes, [preconditions](Chapter-model#Precondition), [cross references](Chapter-model#Cross-reference) and [question pointers](Chapter-model#Question-pointer) (in `insertBefore` attribute). It's clear that if you choose some localization, all dependencies should be automatically chosen too.

Graph of dependecies should be soon available as "side effect" of the validator tool.

