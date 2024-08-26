# 🗃️Git Repository
![image](https://github.com/user-attachments/assets/2800092b-6ee1-4908-b920-955aabea07aa)

<br/>


# 📈Github Flow
![image](https://github.com/user-attachments/assets/844b0187-24c3-4dc6-8da9-f80d7ce16399)

- `upstream`은 `main 브랜치`와 `feature 브랜치들`을 가진다.
- `main 브랜치`는 실제 서비스 되는 브랜치를 의미한다. (CI/CD에 의해 배포되는 브랜치)
- **각 Fork Repository에서 구현된 기능**을 `feature 브랜치`로 `PR`을 보낸 후, 코드리뷰를 통해 **feature 브랜치로 merge**한다.
- **기능이 모두 구현되면** 해당 feature 브랜치를 `main 브랜치로 PR`을 보내 최종적으로 반영한다.

<br/>


# ✏️Pull Request
![image](https://github.com/user-attachments/assets/c9f8aa44-1c96-4980-b3cc-d6bb04c35809)

- PR Template을 이용하여 PR을 작성한다.
- 작업 내용은 코드 리뷰어가 빠른 이해가 가능하도록 최대한 자세히 작성한다.
- 만약 관련된 Issue가 있으면, 해당 Issue의 번호와 URL을 작성한다.
- Ticket 번호는 Notion의 JIRA에서 끊었던 티켓의 번호를 작성한다. (밑 사진 참고)

![image](https://github.com/user-attachments/assets/2994b781-4419-46af-bd66-ee44f8edc848)

<br/>

# 💬Code Review

[효과적인 코드리뷰를 위한 리뷰어의 자세](https://tech.kakao.com/posts/498)

1. 왜 개선이 필요한지 이유를 충분한 설명해 주세요.
2. 답을 알려주기보다는 스스로 고민하고 개선 방법을 선택할 수 있게 해주세요.
3. 코드를 클린 하게 유지하고, 일관되게 구현하도록 안내해 주세요.
4. 리뷰 과정이 숙제검사가 아닌 학습과정으로 느낄 수 있게 리뷰해 주세요.
5. 리뷰를 위한 리뷰를 하지 마세요. 피드백 할 게 없으면 칭찬해 주세요.