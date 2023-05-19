![](https://i.imgur.com/t3e0wtg.png)

# Github Flow
저희는 Github Flow를 기반으로 한 브랜치 전략을 사용하고 있습니다. Github Flow는 간단하고 직관적인 전략으로 개발 팀의 생산성을 높이는 데 도움이 됩니다.

1. **Master Branch:** 
    - 항상 프로덕션 준비 상태를 유지
    - 모든 코드는 항상 배포 가능한 상태여야 함
    - 해당 브랜치에 merge를 하기 전에 충분한 테스트를 거쳐야 함
   
2. **Feature Branches:** 
    - 새로운 기능이나 버그 수정이 필요할 때마다 새로운 브랜치 생성
    - 브랜치는 항상 Master 브랜치에서 분기해야 함
    - 이름은 관련 작업을 명확하게 설명해야 함(예: 'add-transfer-limit')
    - git flow에 존재하는 feature 브랜치나 develop 브랜치가 별도로 존재하지 않음
    - 작업을 수시로 서버에 push하여 다른 사람들이 확인할 수 있게 함

3. **Pull Requests:** 
    - 작업이 완료되면, 해당 Feature 브랜치를 Master 브랜치로 병합하기 위해 Pull Request 생성
    - 팀원들에게 리뷰를 요청하고, 변경사항을 토론하기 위한 장소 제공
    - 리뷰가 완료되고 모든 테스트가 통과되면, Pull Request는 Master 브랜치로 병합

4. **Deploy and Monitor:** 
    - Master 브랜치에 병합된 후에는 변경사항을 프로덕션 환경에 즉시 배포
    - 배포 후에는 해당 변경사항에 대해 주의 깊게 모니터링
    - CI/CD를 자동화하여 master 브랜치에 배포되었을 때, 테스트와 빌드를 자동으로 거친 후 이상이 없다면 production에 자동으로 반영

5. **Branch Cleanup:** 
    - Merge가 완료된 브랜치는 삭제
    - 작업이 완료되었음을 나타내며, 팀원이나 본인이 실수로 오래된 브랜치를 사용하는 것을 방지
    - 브랜치 삭제는 간단하게 진행하며, 삭제한 브랜치를 복원하는 것 또한 간단하게 처리할 수 있음