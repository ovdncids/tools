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


# 색상표
* [Hexcodle 게임](https://hexcodle.com)

| HEX | 10진수 | 비율 |
|---|---|---|
| `00` | 0 | 0% |
| `20` | 32 | 약 12.5% |
| `40` | 64 | 약 25% |
| `60` | 96 | 약 37.5% |
| `80` | 128 | 약 50% |
| `A0` | 160 | 약 62.5% |
| `C0` | 192 | 약 75% |
| `E0` | 224 | 약 87.5% |
| `FF` | 255 | 100% |

| HEX | 10진수 | 비율 |
|---|---|---|
| `33` | 51 | 정확히 20% |
| `66` | 102 | 정확히 40% |
| `99` | 153 | 정확히 60% |
| `CC` | 204 | 정확히 80% |
| `55` | 85 | 정확히 33.3% (1/3) |
| `AA` | 170 | 정확히 66.7% (2/3) |

| 색 | 이름 | HEX |
|---|---|---|
| ![](https://placehold.co/20x20/FF0000/FF0000.png) | 빨강 | `#FF0000` |
| ![](https://placehold.co/20x20/FF0080/FF0080.png) | 장미 | `#FF0080` |
| ![](https://placehold.co/20x20/800000/800000.png) | 갈색(밤색) | `#800000` |
| ![](https://placehold.co/20x20/FF8000/FF8000.png) | 주황 | `#FF8000` |
| ![](https://placehold.co/20x20/FF8080/FF8080.png) | 토마토 | `#FF8080` |
| ![](https://placehold.co/20x20/FFFF00/FFFF00.png) | 노랑 | `#FFFF00` |
| ![](https://placehold.co/20x20/FFFF80/FFFF80.png) | 겨자 | `#FFFF80` |
| ![](https://placehold.co/20x20/00FF00/00FF00.png) | 초록 | `#00FF00` |
| ![](https://placehold.co/20x20/008000/008000.png) | 짙은초록 | `#008000` |
| ![](https://placehold.co/20x20/00FF80/00FF80.png) | 봄초록 | `#00FF80` |
| ![](https://placehold.co/20x20/80FF00/80FF00.png) | 연두 | `#80FF00` |
| ![](https://placehold.co/20x20/80FF80/80FF80.png) | 연초(파스텔 그린) | `#80FF80` |
| ![](https://placehold.co/20x20/808000/808000.png) | 올리브 | `#808000` |
| ![](https://placehold.co/20x20/0000FF/0000FF.png) | 파랑 | `#0000FF` |
| ![](https://placehold.co/20x20/8080FF/8080FF.png) | 연파(파스텔 블루) | `#8080FF` |
| ![](https://placehold.co/20x20/00FFFF/00FFFF.png) | 하늘 | `#00FFFF` |
| ![](https://placehold.co/20x20/80FFFF/80FFFF.png) | 연하늘 | `#80FFFF` |
| ![](https://placehold.co/20x20/0080FF/0080FF.png) | 찐하늘 | `#0080FF` |
| ![](https://placehold.co/20x20/008080/008080.png) | 청녹 | `#008080` |
| ![](https://placehold.co/20x20/000080/000080.png) | 남색(네이비) | `#000080` |
| ![](https://placehold.co/20x20/8000FF/8000FF.png) | 보라 | `#8000FF` |
| ![](https://placehold.co/20x20/800080/800080.png) | 자주 | `#800080` |
| ![](https://placehold.co/20x20/FF00FF/FF00FF.png) | 핑크(자홍, 마젠타) | `#FF00FF` |
| ![](https://placehold.co/20x20/FF80FF/FF80FF.png) | 연핑 | `#FF80FF` |

* RGB > HSL > OKLCH > CSS(oklch())
