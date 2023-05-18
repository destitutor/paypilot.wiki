이 문서에서는 프로젝트에서 Java를 작성할 때 따라야 하는 코딩 컨벤션에 대해 설명합니다. 여기서 코딩 컨벤션은 네이버의 ["캠퍼스 핵데이 Java 코딩 컨벤션"](https://naver.github.io/hackday-conventions-java/#editorconfig)을 따르고 있습니다.

# IntelliJ
## 코딩 컨벤션 적용 방법
1. [이곳](https://github.com/naver/hackday-conventions-java/blob/master/rule-config/naver-intellij-formatter.xml)에서 `naver-intellij-formatter.xml`을 다운로드 한다.
2. [File > Settings](단축키 Shift+Alt+S) 메뉴로 이동해서 [Editor > Code Style > Java] 항목으로 이동한다.
3. [Scheme] 항목의 오른쪽에 있는 톱니바퀴 아이콘을 클릭한다.
4. [Import Scheme > IntelliJ IDEA Code Style XML]을 선택한다.
5. 1에서 다운로드한 `naver-intellij-formatter.xml` 파일을 선택한 후 [OK] 버튼을 누른다.

## 저장할 때마다 코딩 컨벤션 자동으로 적용하기
1. [File > Settings](단축키 Shift+Alt+S) 메뉴로 이동해서 [Tools > Actions on Save] 항목으로 이동한다.
2. 'Reformat code(저장 시 자동으로 포맷 적용)'와 'Optimize imports(저장 시 사용하지 않는 import 제거)'에 체크한다.