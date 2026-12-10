# Content Strategy

## Summary

This project rewrites the beginner documentation for HDX, the Humanitarian Data Exchange. HDX is a site where organizations share data for humanitarian work. I worked alone, on the Find section of the official documentation, and on two API endpoints.

## Audience

| Question | Answer |
|---|---|
| Who is the reader? | An absolute beginner. The reader has never used HDX. |
| What does the reader know? | How to use a web browser. The reader does not know technical words. |
| What does the reader want? | To find, download and follow humanitarian data. |
| Language | English, in plain words. |
| API reader | A beginner who wants to try the HDX API for the first time. |

## Problems found

I audited each original page and wrote one Issue for each topic. See [Audit.md](Audit.md). The findings fall into five groups.

| Problem | Where I found it | Issues |
|---|---|---|
| Technical words, and several audiences in one text | The Welcome page | [#1](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/1) |
| Thin definitions, with no example or image | The Glossary | [#2](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/2) |
| A task that is missing | Account creation | [#3](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/3) |
| Tasks mixed with other content, or with other tasks | Search, download, request, contact and notifications | [#4](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/4), [#5](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/5), [#6](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/6), [#7](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/7), [#8](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/8) |
| Reference information that is hard to scan | Metadata fields and licenses | [#9](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/9), [#10](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/10) |
| API pages with errors, gaps and no examples | package_search and package_show | [#11](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/11), [#12](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/issues/12) |

## Strategy

| Decision | Reason |
|---|---|
| One topic type per page: concept, task or reference | The reader finds what they need, and each page has one job. |
| One task per page | The reader follows one set of steps from start to end. |
| Steps that I tested on the live HDX site | The steps match what the reader sees. |
| A screenshot for each main step | The reader sees where to click. |
| Plain words, short sentences, and "you" | A beginner understands the text. |
| Tables for reference information | The reader scans the information fast. |
| Only information from the official documentation or from my tests | The content stays correct. |
| Real, tested examples in the API documentation | The reader can copy a request that works. |

## New structure

The Wiki has 10 topics. Each topic uses the instructor's template for its type.

| # | Topic | Type |
|---|---|---|
| 1 | What Is HDX? | Concept |
| 2 | What Is a Dataset on HDX? | Concept |
| 3 | How to Create an HDX Account and Log In | Task |
| 4 | How to Search for Data | Task |
| 5 | How to Download a Dataset | Task |
| 6 | How to Request By Request Data | Task |
| 7 | How to Contact a Dataset Contributor | Task |
| 8 | How to Get Notifications About a Dataset | Task |
| 9 | Dataset Page Elements and Metadata Fields | Reference |
| 10 | HDX Data Licenses | Reference |

The Home page groups the topics in tables. The sidebar lists every topic. The API guide has its own page, [API Reference](https://github.com/appianingmk-hash/HDX-Beginner-Documentation/wiki/API-Reference).

## API documentation

| Endpoint | Change |
|---|---|
| package_search | Add the missing `start` parameter, use ISO3 country codes, and show a real answer. |
| package_show | Show a real answer and the error answer. |

The Swagger page is [HDX Dataset API for Beginners](https://app.swaggerhub.com/apis/acemulti/hdx-dataset-api/1.0.0). It has an introduction, key terms, the response format and the limit.

## Work plan

| Phase | Work | Status |
|---|---|---|
| 1 | Get the product approved by the instructor | Done |
| 2 | Audit the original pages, and open one Issue for each topic | Done |
| 3 | Test the tasks on the live HDX site, and take screenshots | Done |
| 4 | Write the 10 Wiki pages | Done |
| 5 | Document the 2 API endpoints in Swagger | Done |
| 6 | Record the overview video | To do |
| 7 | Submit the GitHub link on Moodle, before December 11 | To do |
