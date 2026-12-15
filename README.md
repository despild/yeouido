# 여의도
[최신 릴리스](https://github.com/despild/yeouido/releases/latest) · [실행 검사](https://github.com/despild/yeouido/actions/workflows/test-release.yml)

![여의도공원에서 시작하는 탐험](images/park.png)

## 여의도에서 보내는 두 가지 하루

**여의도 탐험**에서는 Muskull과 함께 한강 둔치로 내려가거나 더현대 서울, 63빌딩 전망대, 국회의사당을 방문할 수 있습니다. M을 눌러 지도를 열고 목적지를 선택하세요.

**여의도 아포칼립스**는 황폐해진 여의도에서 펼쳐지는 1인칭 탈출 게임입니다. 거리에서 장비를 모으고, 실내를 배회하는 감염자를 피해 구호 물자 3개를 여의도공원 집결지로 옮기세요. G로 계단실과 임무 경로를 전환하고 Tab으로 가방을 확인합니다.

![여의도 아포칼립스의 IFC 서울 앞 거리](images/ifc.png)

### 게임 선택

| 게임 | Windows 64비트 | macOS Universal | Ubuntu x86_64 |
|---|---|---|---|
| 여의도 탐험 | [ZIP](https://github.com/despild/yeouido/releases/download/v1.0.0/Yeouido-Windows.zip) | [ZIP](https://github.com/despild/yeouido/releases/download/v1.0.0/Yeouido-macOS.zip) | [tar.gz](https://github.com/despild/yeouido/releases/download/v1.0.0/Yeouido-Ubuntu-x86_64.tar.gz) |
| 여의도 아포칼립스 | [ZIP](https://github.com/despild/yeouido/releases/download/v1.0.0/Yeouido-Apocalypse-Windows.zip) | [ZIP](https://github.com/despild/yeouido/releases/download/v1.0.0/Yeouido-Apocalypse-macOS.zip) | [tar.gz](https://github.com/despild/yeouido/releases/download/v1.0.0/Yeouido-Apocalypse-Ubuntu-x86_64.tar.gz) |

압축을 풀고 동봉한 **시작하기.txt**를 읽어 주세요. Godot과 Blender를 별도로 설치할 필요가 없습니다. 최신 그래픽 드라이버와 Godot Forward+를 지원하는 그래픽 장치가 필요합니다.

* Windows와 Ubuntu에서는 실행 파일과 PCK를 같은 폴더에 두세요. Windows 실행 파일은 별도 인증서로 서명하지 않았습니다.
* Mac은 Apple Silicon과 Intel을 모두 지원하도록 빌드했습니다. 임시 서명이 적용되었으며 Apple 공증은 받지 않았습니다. [Apple 안내](https://support.apple.com/ko-kr/102445)를 참고하세요.
* Ubuntu는 압축 해제 후 폴더 안에서 `./Yeouido.x86_64` 또는 `./Yeouido-Apocalypse.x86_64`를 실행하세요. 앱 목록에 아이콘을 등록하려면 동봉한 `install-menu.sh`를 사용할 수 있습니다.

### 데이터와 제작 범위

지면은 [서울특별시 공개 자료](https://data.seoul.go.kr/dataList/OA-22241/F/1/datasetView.do)의 2023년 국토지리정보원 수치지형도 표고점과 등고선을 8m 간격으로 보간했습니다. 건물 기초 등 일부를 평탄하게 보정했습니다. 건물 외관과 실내는 게임용으로 각색했으며 일반 건물은 8종의 실내 구성을 공유합니다.

지도 데이터 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL 1.0. 지도 자료는 `Yeouido-MapData.zip`에, 파일별 SHA-256은 `SHA256SUMS.txt`에 있습니다. 그 외 출처는 각 패키지의 Sources.txt를 참조하세요.

