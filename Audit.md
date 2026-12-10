# Audit of the HDX documentation

## Summary

I audited the original HDX documentation for absolute beginners. The audit covers 10 topics and 2 API endpoints. For each one, I opened a GitHub Issue. Each Issue holds one key finding and a screenshot as evidence. It also lists what I will fix.

## Method

1. I read the original page for each topic.
2. I tested the steps on the live HDX site, where a topic is a task.
3. I wrote one key finding, with a screenshot as evidence.
4. I wrote a new Wiki page, or a Swagger page, that fixes the finding.

## Wiki topics

| # | Topic | Type | Key finding | Issue |
|---|---|---|---|---|
| 1 | What Is HDX? | Concept | The introduction uses technical words, and it speaks to three audiences in one sentence. | [#1](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/1) |
| 2 | What Is a Dataset on HDX? | Concept | The only definition of "dataset" is one sentence, with no example and no image. | [#2](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/2) |
| 3 | How to Create an HDX Account and Log In | Task | No page explains how to create an account. | [#3](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/3) |
| 4 | How to Search for Data | Task | The page mixes different topic types. | [#4](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/4) |
| 5 | How to Download a Dataset | Task | Three tasks share one page, with only one screenshot. | [#5](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/5) |
| 6 | How to Request By Request Data | Task | The task is among other content, and it has no visuals. | [#6](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/6) |
| 7 | How to Contact a Dataset Contributor | Task | The task is at the end of a reference page. | [#7](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/7) |
| 8 | How to Get Notifications About a Dataset | Task | The conditions for notifications are in an FAQ. | [#8](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/8) |
| 9 | Dataset Page Elements and Metadata Fields | Reference | The list mixes definitions with instructions. | [#9](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/9) |
| 10 | HDX Data Licenses | Reference | The page uses collapsed sections and legal wording. | [#10](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/10) |

## API endpoints

| Endpoint | Key finding | Issue |
|---|---|---|
| package_search | The country filter example returns no datasets, and the parameter table is incomplete. | [#11](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/11) |
| package_show | The page shows no example answer and no error answer. | [#12](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/12) |

## Result

| Deliverable | Link |
|---|---|
| Rewritten Wiki pages | [Wiki](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/wiki) |
| Swagger documentation | [HDX Dataset API for Beginners](https://app.swaggerhub.com/apis/acemulti/hdx-dataset-api/1.0.0) |
