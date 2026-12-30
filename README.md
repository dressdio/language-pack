# language-pack

Airpass 앱이 언어 팩으로 내려받는 글꼴이다. IBM Plex 글꼴을 **고치지 않은 원본 그대로** 담았다.

Unmodified IBM Plex fonts that the Airpass app downloads as language packs.
Licensed under the SIL Open Font License 1.1 (see `LICENSE.txt`).

## 파일

| 파일 | 언어 | 크기 (바이트) | SHA-256 |
|---|---|---|---|
| `IBMPlexSansJP-SemiBold.ttf` | 일본어 (가나 + 한자) | 5,715,564 | `86b084fe5d11172153f81c5dd5f1bef8515d2b4ab6df63463801c218d97c0291` |
| `IBMPlexSansSC-SemiBold.ttf` | 중국어 간체 | 8,422,796 | `76706e94340ac068ec2d398dc2f387946c815a3610f35c41cc93a8f8097d6c6b` |
| `IBMPlexSansTC-SemiBold.ttf` | 중국어 번체 | 5,465,400 | `64b5e46147b71b61b9030518cf1591ac308131b1ab7af3e8441979b622afa062` |
| `LICENSE.txt` | OFL 1.1 라이선스 | 4,456 | `7e6b2818edbd8f6a01ae80641cc8f16a51080d08fb4e532be3a0b6f74adb07da` |

같은 값이 `SHA256SUMS`에도 있다 (`sha256sum -c SHA256SUMS`로 확인).

## 출처

- IBM 공식 저장소 [IBM/plex](https://github.com/IBM/plex), 커밋 `63f350c122ddcf6d36be39d1a363bb623e45533a`
- 경로: `packages/plex-sans-{jp,sc,tc}/fonts/complete/ttf/hinted/IBMPlexSans{JP,SC,TC}-SemiBold.ttf`
- 받은 파일의 git 해시가 IBM 저장소의 것과 같은지 확인했다 (2026-12-30).
  - JP `d4720d09403678baf0a2b6a4e65f570f2e72e185`
  - SC `4f0a897a942c49856b20429e3a3e8038fa51a93a`
  - TC `0caa3524ec4a53e9589d526c97795c467b340dcc`
- `LICENSE.txt`는 세 글꼴 폴더의 `LICENSE.txt`가 모두 같아서 하나만 두었다.

## 라이선스

- SIL Open Font License 1.1. Copyright © 2017 IBM Corp. with Reserved Font Name "Plex".
- 고치지 않은 원본이라 원래 이름을 그대로 쓴다.
- 글꼴을 고치면(글자를 줄이는 것도 포함) 'Plex'라는 이름을 쓸 수 없다. 고친 글꼴은 다른 이름으로 올린다.
- 글꼴만 따로 팔 수 없다.

## 지키는 규칙

- 태그(`fonts-v1` 등)를 붙인 뒤에는 그 태그의 파일을 바꾸지 않는다. 바꿀 때는 새 태그를 만든다.
- 앱은 받은 파일의 SHA-256이 앱에 적어 둔 값과 같을 때만 쓴다.
- 이 저장소에는 글꼴, 라이선스, 설명만 둔다. 코드나 비밀 정보는 넣지 않는다.

## 앱이 받는 주소 (태그 `fonts-v1` 기준)

- 첫째: `https://raw.githubusercontent.com/dressdio/language-pack/fonts-v1/<파일>`
- 예비: `https://cdn.jsdelivr.net/gh/dressdio/language-pack@fonts-v1/<파일>`
