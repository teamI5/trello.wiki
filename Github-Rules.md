
### Git Branch(Github-Flow)

- main
    - **master** : 기준이 되는 브랜치로 제품을 배포하는 브랜치
    - **develop** : 개발 브랜치로 개발자들이 이 브랜치를 기준으로 각자 작업한 기능들을 Merge
- sub
    - **feature** : 단위 기능을 개발하는 브랜치로 기능 개발이 완료되면 develop 브랜치에 Merge
    - **hotfix** : master 브랜치로 배포를 했는데 버그가 생겼을 떄 긴급 수정하는 브랜치

<br><br>

![image.png](https://i0.wp.com/lanziani.com/slides/gitflow/images/gitflow_1.png)

<br><br><br><br>

### 깃헙 커밋 규칙

작업 타입 | 작업내용
-- | --
✨ update | 해당 파일에 새로운 기능이 생김
🎉 add | 없던 파일을 생성함, 초기 세팅
🐛 bugfix | 버그 수정
♻️ refactor | 코드 리팩토링
🩹 fix | 코드 수정
🚚 move | 파일 옮김/정리
🔥 del | 기능/파일을 삭제
🍻 test | 테스트 코드를 작성
💄 style | css
🙈 gitfix | gitignore 수정
🔨script | package.json 변경(npm 설치 등)




<!-- notionvc: f583492d-1519-42be-ab3f-f012ce445412 --><!--EndFragment-->
</body>
</html>