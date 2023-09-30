시나브로 꼬마사전 버전 2.1.0 이후 적용되는 설정 파일 값입니다.

이전 버전에 대해서는 [과거 설정 페이지](lilySettingsValue)를 참조하세요.

> 주의: 2.1.0 버전부터 사용하고 있으나, 아래 기재된 기능이 2.1.0 시점에서 모두 사용 가능함을 뜻하지는 않습니다. 일부 기능은 개발 중이며, 추후 활용할 수 있도록 사전에 설정 형태를 개정한 것입니다.

## 대분류

| 명칭 | 자료형 | 설명 |
| --- | --- | --- |
| platformMode | 문자열 | "dic" 혹은 "translate" 값이 올 수 있습니다. 사전 모드 혹은 번역 모드를 선택하는 모드입니다. |
| useOptions | 배열 | "dragToFind", "openNewTab", "contextToFind"만이 유효합니다. 드래그해서 찾기, 새 탭으로 더보기 열기, 오른쪽 클릭 메뉴로 찾기 옵션을 저장합니다. |
| dictionarySettings | 객체 | 어학사전 설정입니다. 상세 내용은 하단 dictionarySettings 문단에서 확인하세요. |
| translationSettings | 객체 | 번역 설정입니다. 상세 내용은 하단 translationSettings 문단에서 확인하세요. |
| appearance | 객체 | 모양새 설정입니다. 상세 내용은 하단 appearance 문단에서 확인하세요. |

### `dictionarySettings`

| 명칭 | 자료형 | 설명 |
| --- | --- | --- |
| detectMode | 배열 - 객체 | 배열 내 객체 형태로 구성됩니다. 객체 내의 설정은 아래 detectMode 문단을 참조하세요. |
| additionalOptions | 배열 | "autoModeChange" 값만 가능합니다. 사전 검색 결과가 없으면 자동으로 번역 모드로 전환하도록 설정할 경우 이 값이 부여됩니다. |

#### `detectMode`

| 명칭 | 자료형 | 필수 여부 |설명 |
| --- | --- | --- | --- |
| lang | 문자열 | O | 어떤 언어로 인식될 때 이 설정값이 적용되는지를 뜻합니다. "kr"이면 한국어로 인식될 때, "en"이면 영어로 인식될 때입니다. |
| use | 문자열 | O | 인식된 언어에 대한 사전 결과 언어를 뜻합니다. "lang"이 "kr"일 때 이 값도 "kr"이면 국어사전 결과를 표시합니다. "kr", "en", "cn", "jp" 값이 올 수 있습니다. |
| stdict | 참, 거짓 | 부분적 | lang: kr, use: kr인 쌍에 한해 국립국어원 표준국어대사전을 사용할지 여부를 설정합니다. |
| stdictOptions | 객체 | X | 객체 내부에는 "api" 키 값이 들어갈 수 있습니다. 임의의 API 키를 사용하고 싶은 경우 기입합니다. |

### `translationSettings`

| 명칭 | 자료형 | 설명 |
| --- | --- | --- |
| current | 문자열 | 현재 번역 공급자를 가리킵니다. 아래 provider 문단의 company 문자열과 일치해야 합니다. |
| provider | 객체 | 번역 공급자별 설정이 기재됩니다. `kakaodev`, `naver`, `google` 키를 갖는 문자열이 아래 `provider` 문단 안의 내용을 갖습니다. |

#### `provider`

| 명칭 | 자료형 | 필수 여부 | 설명 |
| --- | --- | --- | --- |
| api | 문자열 | 부분적 | API 키 값을 저장합니다. 네이버는 형식이 달라 사용하지 않습니다. |
| id | 문자열 | X | Client ID 값을 저장합니다. 네이버 설정 시에만 사용합니다. |
| secret | 문자열 | X | Client Secret 값을 저장합니다. 네이버 설정 시에만 사용합니다. |
| srcLang | 문자열 | O | 번역할 언어를 저장합니다. 자동 감지의 경우 "auto"로 설정합니다. |
| targetLang | 문자열 | O | 번역 결과로 받을 언어를 저장합니다. |

### `appearance`

| 명칭 | 자료형 | 설명 |
| --- | --- | --- |
| cornerType | 문자열 | `sharp` 날카로운 모서리 `round` 부드러운 모서리를 갖습니다. |
| font | 문자열 | 사용할 글꼴 이름을 기재합니다. |
| fontType | 문자열 | 사용할 글꼴이 부리(명조) 형태인지, 민부리(고딕) 형태인지 기재합니다. |
| fontFeature | 문자열 | 사용할 글꼴이 유니코드 글꼴 기능 설정 가능 글꼴인 경우, 원하는 기능을 설정할 수 있습니다. |
| fontWeight | 객체 | 아래 weight 문단을 참조해주세요. 각 UI 부분 별 개별 굵기를 설정할 수 있습니다. |
| fontColor | 객체 | 아래 color 문단을 참조해주세요. 각 UI 부분 별 문자열의 개별 색상을 설정할 수 있습니다. |

> fontType, fontFeature, fontWeight 및 fontColor는 `2.1.0`까지 각각 type, feature, weight, color였으며 추가 설정 도입에 따른 명칭 변경이 `3.0.0`부터 적용되었습니다.

#### `weight`

| 명칭 | 자료형 | 설명 |
| --- | --- | --- |
| header | 숫자 | 단어의 굵기를 설정할 수 있습니다. |
| meaning | 숫자 | 단어 뜻의 굵기를 설정할 수 있습니다. |
| readMore | 숫자 | 더보기 링크의 굵기를 설정할 수 있습니다. |

#### `color`

| 명칭 | 자료형 | 설명 |
| --- | --- | --- |
| header | 문자열 | 단어의 색상을 설정할 수 있습니다. |
| meaning | 문자열 | 단어 뜻의 색상을 설정할 수 있습니다. |
| readMore | 문자열 | 더보기 링크의 색상을 설정할 수 있습니다. |

## 한눈에 보기

```
"platformMode": "dic" / "translate",
"useOptions": [
    "dragToFind", "openNewTab", "rightClickMenu"
],
"dictionarySettings": {
    "detectMode": [
        {
            "lang": "kr",
            "use": "kr",
            "stdict": true / false,
            "stdictOptions": {
                "api": 
            }
        },
        {
            "lang": "en",
            "use": "kr"
        }
    ],
    "additionalOptions": [
        "autoModeChange"
    ]
},
"translationSettings": {
    current: "kakaodev",
    provider: [
        {
            "company": "kakaodev",
            "api": ,
            "srcLang": "auto",
            "targetLang": "kr"
        },
        {
            "company": "naver",
            "secret": ,
            "id": ,
            "srcLang": "auto",
            "targetLang": "ko"
        },
        {
            "company": "google",
            "api": ,
            "srcLang": "auto",
            "targetLang": "ko"
        }
    ]
},
"appearance": {
    "font": "Pretendard Variable" / "NanumSquare" / "RIDIBatang" / any other custom values,
    "type": "sans-serif" / "serif",
    "feature": "ss05" / any other custom values,
    "weight": {
        "header": 500 / any other custom values,
        "meaning": 300 / any other custom values,
        "readMore": 300 / any other custom values
    },
    "color" : {
        "header": "cornflowerblue" / any other custom values,
        "meaning": "black" / any other custom values,
        "readMore": "gray" / any other custom values
    }
}
```