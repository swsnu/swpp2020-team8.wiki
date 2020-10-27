## Commit Message Rule : Semantic Commit Messages 

Format: `<type>(<scope>): <subject>`

`<scope>` is optional

## Example

```
feat: add hat wobble
^--^  ^------------^
|     |
|     +-> Summary in present tense.
|
+-------> Type: chore, docs, feat, fix, refactor, style, or test.
```

More Examples:

- `feat`: (new feature for the user, not a new feature for build script)
- `fix`: (bug fix for the user, not a fix to a build script)
- `docs`: (changes to the documentation)
- `style`: (formatting, missing semi colons, etc; no production code change)
- `refactor`: (refactoring production code, eg. renaming a variable)
- `test`: (adding missing tests, refactoring tests; no production code change)
- `chore`: (updating grunt tasks etc; no production code change)

<br />
<br />

## Branch Rule : Git Flow (초큼 Simplified) 


* Git-Flow 기반

**master**
**develop**
**feature**
이 계층구조를 중심으로 생각하면 좋을 듯 
<br />

Feature Branch ⇒ Develop Branch (QA)  ⇒ Master Branch (PROD)

### Feature Branch
**naming: feature/<feature>**

feature 네이밍은 너무 길지 않되 하고 있는 작업을 구체적으로 반영할 수 있게 (겹치지 않게!) 해주세용
e.g. feature/sample-question
e.g. feature/sign-up-bug-fix
작업 완료 후 develop으로 pull request를 날려요

<br />

* 관련 task나 bug가 있으면 reference 해놓기
* 다른 사람들의 approve 후 자신의 PR은 스스로 complete
* 더 이상 사용되지 않을 브랜치는 complete하면서 지우기

<br />
* 다른 개발자들의 코드리뷰 후 approve되면 complete (complete 시 Merge type은 Rebase and fast-forward)
* reject 되었거나 unresolved comment들은 수정 작업 후 다시 approve 받아요
* 수정사항 반영하여 모든 코멘트들을 resolve하고 complete 하도록 작업하는 편이에여

### Develop
* 각자 작업한 feature 브랜치들이 합쳐지는 곳
* develop 브랜치에 바로 푸시하는,,, 실수는,,, 저지르지 않는게 모두의 심신건강에 좋습니다,,,

### Master
* 보통 운영에 들어가는 브랜치이므로 급한 hot-fix가 있거나 공식 배포날이 아니면 거의 건드리지 않아요.
* 우리 프로젝트에서는 develop에서 **sprint 끝날 때마다 master로 업데이트** 시키는게 좋을 것 같네용?
* 평소 작업시에는 feature에서 작업 후 => develop으로 PR, Master로는 develop 브랜치에서만 PR 및 Merge 하는게 원칙

### hot-fix
master 배포 후 바로 반영해야 할 버그 수정 사항 있을 때
hotfix 브랜치에서 작업 후 ⇒ develop ⇒ master 순으로 merge


