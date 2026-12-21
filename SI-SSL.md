# SI (System Integration: 시스템 구축)

## N : N 매핑
* 권장: 해당 키만 자식 테이블로 이동. 표현은 쉼표(,)로 구분
* 임시 방편: 한 컬럼에 여러키를 쉼표(,)로 구분 (마지막 문자를 쉼표(,)로 끝내도 괜찮을 듯)

## DBSAFER
* `DBSAFER 계정`은 `DB 서버 Port`에 접속 가능한 권한을 준다.
* ❕ `DBSAFER 계정`과 DB 접속 `user / password`는 전혀 상관 없다.
* 개발 서버를 `원격 데스크톱`으로 접근 하는 기능도 `DBSAFER`에 존재 한다.

## Sparrow
* 높음까지만 수정. 보통과 낮음은 있어도 됨

# SSL
## curl
```sh
# SSL 인증서 없이 접속 하기 1
curl --ssl-no-revoke -fsSL https://....sh | sh

# SSL 인증서 없이 접속 하기 2
echo "ssl-revoke-best-effort" >> ~/.curlrc
curl -fsSL https://....sh | sh
```

## 링크들
* [yarn install SSL 오류 나올때](https://github.com/ovdncids/tools/blob/master/NexusYarn.md#yarn-install-ssl-%EC%98%A4%EB%A5%98-%EB%82%98%EC%98%AC%EB%95%8C)

# PowerPoint
## VBA 매크로
* Alt + F11 > 삽입 > 모듈
```vba
Sub ReplaceVariables()
    Dim companyName As String
    Dim projectName As String
    companyName = "ABC 주식회사"
    projectName = "2027 사업계획"

    Dim sld As Slide, shp As Shape
    For Each sld In ActivePresentation.Slides
        For Each shp In sld.Shapes
            If shp.HasTextFrame Then
                With shp.TextFrame.TextRange
                    .Replace "{{회사명}}", companyName
                    .Replace "{{프로젝트}}", projectName
                End With
            End If
        Next
    Next
End Sub
```
* 텍스트 상자에 `{{회사명}}`, `{{프로젝트}}` 넣고 생성된 ReplaceVariables 모듈을 실행 시키면 변경됨
* `.pptm` 파일로 저장해야 매크로 사용 가능하므로 실행 후 `.pptx` 파일을 만드는 용도로 사용
