![](https://i.imgur.com/t3e0wtg.png)

# Github Flow
저희는 Github Flow를 기반으로 한 브랜치 전략을 사용하고 있습니다. Github Flow는 간단하고 직관적인 전략으로 개발 팀의 생산성을 높이는 데 도움이 됩니다.

1. **Master Branch:** Master 브랜치는 항상 프로덕션 준비 상태를 유지해야 합니다. 즉, Master 브랜치의 모든 코드는 항상 배포 가능한 상태여야 합니다.
2. **Feature Branches:** 새로운 기능이나 버그 수정이 필요할 때마다 새로운 브랜치를 생성해야 합니다. 이 브랜치는 Master 브랜치에서 분기해야 하며, 이름은 관련 작업을 명확하게 설명해야 합니다(예: 'add-transfer-limit').
3. **Pull Requests:** 작업이 완료되면, 해당 Feature 브랜치를 Master 브랜치로 병합하기 위해 Pull Request를 생성해야 합니다. 이 요청은 팀원들에게 리뷰를 요청하고, 변경사항을 토론하기 위한 장소를 제공합니다.
4. **Review and Test:** 모든 Pull Request는 다른 팀원들에게 리뷰를 요청해야 합니다. 리뷰가 완료되고 모든 테스트가 통과되면, Pull Request는 Master 브랜치로 병합될 수 있습니다.
5. **Deploy and Monitor:** Master 브랜치에 병합된 후에는 변경사항을 프로덕션 환경에 즉시 배포해야 합니다. 배포 후에는 해당 변경사항에 대해 주의 깊게 모니터링해야 합니다.