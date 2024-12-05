# 커밋 메시지에 사용자와 기계 모두가 이해할 수 있는 의미를 부여하기 위한 스펙

<타입>[적용 범위(선택 사항)]: <설명>

[본문(선택 사항)]

[꼬리말(선택 사항)]

타입의 경우 issue의 라벨과 비슷한 형식 입니다. 

    feat: A new feature
    fix: A bug fix
    docs: Changes to documentation
    style: Formatting, missing semi colons, etc; no code change
    refactor: Refactoring production code
    test: Adding tests, refactoring test; no production code change
    chore: Updating build tasks, package manager configs, etc; no production code change


## 예시 (예시는 영문이지만, 한글로 작성해도 좋습니다.)

- 설명과 BREAKING CHANGE 꼬리말을 가지는 커밋 메시지

        feat: allow provided config object to extend other configs

        BREAKING CHANGE: `extends` key in config file is now used for extending other config files

- 단절적 변경(breaking change)에 주의를 주기 위해 !를 포함한 커밋 메시지

        feat!: send an email to the customer when a product is shipped

- 단절적. 변경(breaking change)에 주의를 주기위해 적용 범위와 ! 를 포함한 커밋 메시지

        feat(api)!: send an email to the customer when a product is shipped
        BREAKING CHANGE 꼬리말과 !를 함께 포함한 커밋 메시지
        chore!: drop support for Node 6

        BREAKING CHANGE: use JavaScript features not available in Node 6.

- 본문이 없는 커밋 메시지

        docs: correct spelling of CHANGELOG

- 적용 범위를 가지는 커밋 메시지

        feat(lang): add polish language

- 다중-단락 본문과 다수의 꼬리말을 가진 커밋 메시지

        fix: prevent racing of requests

        Introduce a request id and a reference to latest request. Dismiss
        incoming responses other than from latest request.

        Remove timeouts which were used to mitigate the racing issue but are
        obsolete now.

        Reviewed-by: Z
        Refs: #123

> 위에서 본문이 없는 커밋메시지를 기본으로 생각하고 진행하시면 됩니다. 
