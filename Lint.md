## Java Lint

Java Lint는 `sonarlint`, `klint`, `checkstyle` 등이 있지만 그 중 `checkstyle`을 채택하였습니다.

- `checkstyle`은 `./gradlew checkstyleMain` 명령을 통하여 빌드 중 Lint 적용 여부를 확인할 수 있습니다. 
- IntellJ Plugin을 통하여 프로젝트 내 해당 lint가 적용되었는지 확인 할 수 있습니다.
- 기준은 [Google Java Style Guide](https://checkstyle.sourceforge.io/styleguides/google-java-style-20180523/javaguide.html#:~:text=ava%20Style%20Guide) 로 잡았습니다.
- Pre-commit은 `git hook`을 이용하여 해당 lint가 적용되고 있는지 확인할 예정입니다.

### 참조 내역

- [checkstyle 공식 문서](https://checkstyle.sourceforge.io/)
- [Git Hook 적용 아티클](https://cobi-98.tistory.com/58)