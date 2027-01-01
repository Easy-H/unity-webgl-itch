# unity-webgl-itch

Unity 프로젝트를 WebGL로 빌드하고, 빌드 결과물을 itch.io에 자동 배포하는 GitHub Composite Action입니다.

이 액션은 `game-ci/unity-builder`로 Unity WebGL 빌드를 만들고, itch.io의 `butler` CLI로 지정한 게임 채널에 업로드합니다. Unity `Library` 캐시도 함께 처리하므로 반복 빌드 시간을 줄일 수 있습니다.

## 주요 기능

- Unity WebGL 자동 빌드
- itch.io Butler 자동 설치 및 배포
- Unity `Library` 캐시
- 로컬 tarball Unity 패키지 누락 검사
- 선택적 WebGL 빌드 artifact 업로드
- Unity 프로젝트가 저장소 루트에 있으면 별도 경로 설정 없이 사용 가능

## 요구 사항

- GitHub Actions `ubuntu-latest` runner
- Unity 프로젝트의 `Packages/manifest.json`
- Unity 프로젝트의 `Packages/packages-lock.json`
- Unity 프로젝트의 `ProjectSettings/ProjectVersion.txt`
- Unity 계정 및 Unity license secret
- itch.io Butler API key

## 기본 사용법

Unity 프로젝트가 저장소 루트에 있으면 `unity-project-path`를 생략할 수 있습니다.

```yaml
name: Deploy WebGL to itch.io

on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build and deploy
        uses: your-org/unity-webgl-itch@v0
        with:
          unity-license: ${{ secrets.UNITY_LICENSE }}
          unity-email: ${{ secrets.UNITY_EMAIL }}
          unity-password: ${{ secrets.UNITY_PASSWORD }}
          butler-api-key: ${{ secrets.BUTLER_API_KEY }}
          itch-user: your-itch-user
          itch-game: your-game-slug
```

## Unity 프로젝트가 하위 폴더에 있는 경우

Unity 프로젝트가 저장소 루트가 아닌 하위 폴더에 있다면 `unity-project-path`를 지정하세요.

```yaml
- name: Build and deploy
  uses: your-org/unity-webgl-itch@v0
  with:
    unity-project-path: Happy Planet
    unity-license: ${{ secrets.UNITY_LICENSE }}
    unity-email: ${{ secrets.UNITY_EMAIL }}
    unity-password: ${{ secrets.UNITY_PASSWORD }}
    butler-api-key: ${{ secrets.BUTLER_API_KEY }}
    itch-user: your-itch-user
    itch-game: your-game-slug
```

## Artifact 업로드

빌드 결과물을 GitHub Actions artifact로도 남기고 싶다면 `upload-artifact`를 `true`로 설정하세요.

```yaml
- name: Build, upload, and deploy
  uses: your-org/unity-webgl-itch@v0
  with:
    upload-artifact: "true"
    artifact-name: WebGL
    unity-license: ${{ secrets.UNITY_LICENSE }}
    unity-email: ${{ secrets.UNITY_EMAIL }}
    unity-password: ${{ secrets.UNITY_PASSWORD }}
    butler-api-key: ${{ secrets.BUTLER_API_KEY }}
    itch-user: your-itch-user
    itch-game: your-game-slug
```

## 입력값

| 이름 | 필수 | 기본값 | 설명 |
| --- | --- | --- | --- |
| `unity-project-path` | 아니오 | `.` | Unity 프로젝트 루트 경로 |
| `build-path` | 아니오 | `build` | Unity 빌드 결과물이 생성될 디렉터리 |
| `build-name` | 아니오 | `WebGL` | Unity 빌드 폴더 이름 |
| `itch-channel` | 아니오 | `webgl` | itch.io 업로드 채널 |
| `user-version` | 아니오 | 태그 이름 또는 커밋 SHA 7자리 | itch.io에 표시할 버전 |
| `unity-license` | 예 | 없음 | `game-ci/unity-builder`에 전달할 Unity license |
| `unity-email` | 예 | 없음 | Unity 계정 이메일 |
| `unity-password` | 예 | 없음 | Unity 계정 비밀번호 |
| `butler-api-key` | 예 | 없음 | itch.io Butler API key |
| `itch-user` | 예 | 없음 | itch.io 사용자명 |
| `itch-game` | 예 | 없음 | itch.io 게임 slug |
| `upload-artifact` | 아니오 | `false` | WebGL 빌드 결과물을 GitHub Actions artifact로 업로드할지 여부 |
| `artifact-name` | 아니오 | `WebGL` | 업로드할 artifact 이름 |

## GitHub Secrets

저장소의 `Settings > Secrets and variables > Actions`에 아래 값을 등록하세요.

| Secret | 설명 |
| --- | --- |
| `UNITY_LICENSE` | Unity license 값 |
| `UNITY_EMAIL` | Unity 계정 이메일 |
| `UNITY_PASSWORD` | Unity 계정 비밀번호 |
| `BUTLER_API_KEY` | itch.io Butler API key |

## itch.io 배포 경로

배포 대상은 아래 형식으로 결정됩니다.

```text
itch-user/itch-game:itch-channel
```

예를 들어 아래 입력은 `easyh/happy-planet:webgl` 채널로 업로드합니다.

```yaml
with:
  itch-user: easyh
  itch-game: happy-planet
  itch-channel: webgl
```

## 배포 버전

itch.io에 표시되는 버전은 아래 순서로 정해집니다.

1. `user-version` 입력값
2. 태그로 실행된 경우 태그 이름 (예: `v1.2.0`)
3. 그 외에는 현재 커밋 SHA의 앞 7자리

태그를 푸시할 때 배포하려면 workflow 트리거에 태그를 지정하세요.

```yaml
on:
  push:
    tags:
      - "v*"
```

## 데모를 따로 배포하는 경우

`demo0.1.1`처럼 `v`로 시작하지 않는 태그도 태그 이름이 그대로 버전으로 표시됩니다. 트리거에 해당 패턴을 추가하세요.

태그 이름은 업로드 대상을 바꾸지 않습니다. 설정이 같으면 데모 빌드가 정식판을 덮어쓰므로, 데모용 `itch-game`(또는 `itch-channel`)을 따로 지정하세요.

```yaml
on:
  push:
    tags:
      - "v*"
      - "demo*"

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build and deploy
        uses: your-org/unity-webgl-itch@v0
        with:
          itch-game: ${{ startsWith(github.ref_name, 'demo') && 'your-game-demo' || 'your-game-slug' }}
          unity-license: ${{ secrets.UNITY_LICENSE }}
          unity-email: ${{ secrets.UNITY_EMAIL }}
          unity-password: ${{ secrets.UNITY_PASSWORD }}
          butler-api-key: ${{ secrets.BUTLER_API_KEY }}
          itch-user: your-itch-user
```

이 설정은 태그에 맞춰 업로드 대상만 나눕니다. 데모용 게임 내용(씬 구성 등)은 Unity 프로젝트에서 따로 구분해야 합니다. 데모용 itch.io 페이지는 미리 만들고 [최초 프로젝트 설정](#itchio-최초-프로젝트-설정)을 적용하세요.

## itch.io 최초 프로젝트 설정

itch.io에서 WebGL 빌드를 브라우저에서 실행하려면 최초 1회 아래 설정을 적용해야 합니다.

- **Kind of project**: `HTML`
- **Uploads**: GitHub Actions가 업로드한 `webgl` 채널 파일에 `This file will be played in the browser` 체크
- 기존 웹 UI로 직접 업로드한 zip 파일은 삭제하지 않고 숨김 처리
- 이전 GitHub Actions 배포로 잘못 추가된 파일이 있다면 삭제
- **Embed options**:
  - `Embed in page`를 사용할 경우 viewport width/height 입력
  - 또는 `Click to launch in fullscreen` 선택

## 빌드 결과 경로

기본 설정에서는 Unity 빌드 결과물이 아래 경로에 생성되고, 같은 경로가 itch.io로 업로드됩니다.

```text
build/WebGL
```

경로를 바꾸려면 `build-path`와 `build-name`을 설정하세요.

```yaml
with:
  build-path: dist
  build-name: WebGL
```

## 참고

이 액션은 Linux용 Butler 바이너리를 내려받기 때문에 `ubuntu-latest` runner 사용을 권장합니다.
