​2.0.1 버전까지의 설정 값입니다.

> 주의: 설정 값이 존재하더라도 기능의 작동을 보증하지 않습니다. 일부 기능은 추가 시점이 상이하나 확인이 필요합니다.

| 이름 | 형식 | 설명 |
| --- | --- | --- |
| apikey | 문자열 | 카카오 개발자 페이지에서 발급받은 번역 API 키 값입니다. |
| googleApiKey | 문자열 | Google Cloud Translation 전용 API 키 값입니다. |
| naverClientId | 문자열 | 네이버 파파고 번역에 사용하는 Client ID 키입니다. |
| naverClientSecret | 문자열 | 네이버 파파고 번역에 사용하는 Client Secret 키입니다. |
| mode | 문자열 | "translate": 번역, "dic": 사전 |
| autoModeChange | 참, 거짓 | 사전 모드에서 검색 결과 없으면 번역으로 자동 전환할지 여부를 판단합니다. |
| ​contextToFind | 참, 거짓 | 오른쪽 클릭 메뉴로 검색 결과를 찾을 지 설정합니다. |
| dragToFind | 참, 거짓 | 드래그해서 찾을 지 설정합니다. |
| enDicMode | 문자열 | ​영어 문자열 인식 시 어떤 사전 모드로 설정할지 설정합니다. |
| krDicMode | 문자열 | 한국어 문자열 인식 시 어떤 사전 모드로 설정할지 설정합니다. |
| fontMode | 문자열 | sansSerif (나눔스퀘어), serif(리디바탕) 중 글꼴을 설정합니다. |
| fontSize | 문자열 | 글꼴 크기를 `pt` 단위로 설정합니다. |
| openNewTab | 참, 거짓 | 새 탭에서 열지 여부를 결정합니다. **2.0.1에서 추가** |
| srcLang | 문자열 | 카카오 번역에서 사용할 번역 대상 언어를 설정합니다. |
| srcLangGoogle | 문자열 | Google 번역에서 사용할 번역 대상 언어를 설정합니다. |
| srcLangNaver | 문자열 | 네이버 파파고에서 사용할 번역 대상 언어를 설정합니다. |
| targetLang | 문자열 | 카카오 번역에서 사용할 번역 결과 언어를 설정합니다. |
| targetLangGoogle | 문자열 | Google 번역에서 사용할 번역 결과 언어를 설정합니다. |
| ​targetLangNaver | 문자열 | 네이버 번역에서 사용할 번역 결과 언어를 설정합니다. |
| translateProvider | 문자열 | 번역 제공자를 설정합니다. |