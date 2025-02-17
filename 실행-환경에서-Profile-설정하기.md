현재 각 운영 환경에 맞게 Profile이 설정되어 있어요!

| 프로필 | 사용 |
| --- | --- |
| prod | 프로덕션 서버 환경 |
| test | 테스트 코드 환경 |
| dev | 개발 서버 환경 |
| local | 로컬 개발 환경 |

로컬 환경에서 개발된 기능을 테스트하기 위해 IntelliJ 내에서 실행 환경 설정이 필요합니다.

## 사용법
1. 실행 설정에 들어갑니다.

점 세개 - Edit

<img width="821" alt="image" src="https://github.com/user-attachments/assets/641ab50f-8cdf-47c0-b206-853c3f3ad32d" />

2. Active Profile 항목에 `local`을 추가합니다.
 
<img width="800" alt="image" src="https://github.com/user-attachments/assets/f6b8a37b-4f41-42cc-a428-7a6b45b15aca" />

3. local 프로필 properties를 확인합니다.

`application-local.properties`
`application-local-api.properties`

두 가지의 프로퍼티 파일이 필요합니다.

> 만약 local-api 파일이 없을 경우, 아래와 같이 수행해주세요.
> 1. git submodule update --remote 로 서브모듈 업데이트
> 2. gradle에서 CopyModule 클릭
<img width="412" alt="image" src="https://github.com/user-attachments/assets/8acc2c87-d302-4f3a-8d51-11ac0475dc8c" />
