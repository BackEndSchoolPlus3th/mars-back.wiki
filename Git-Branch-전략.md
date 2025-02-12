# GitHub Flow

<img src="https://cdn-ak.f.st-hatena.com/images/fotolife/s/shoma2da/20151104/20151104223339.png" alt="Github Flow" width="400">

| 브랜치 | 역할 | 규칙 |
|-------|------|------|
| main | 운영 서버 배포 | - 운영 서버에 배포되는 branch<br>- develop branch에서 QA가 완료된 경우만 merge<br>- 직접적인 업데이트는 불가 |
| develop | 개발 서버 배포 | - 개발 서버에 배포되는 branch<br>- feat branch의 기능들이 완성되는 branch<br>- merge할 때, squash merge한다.<br>- 삭제하지 않는다. |
| feat | 신규 기능 추가 | - Issue별 기능 단위로 생성되는 branch<br>- develop branch에서 생성<br> |
| hotfix | 긴급한 버그 및<br>에러 수정 | - 최신 main branch에서 생성<br>- main branch에 우선적으로 merge 후, develop<br>branch에도 merge한다. |

* 운영서버에 배포하기 전까지는 main branch를 사용하지 않는다. (github flow 전략)