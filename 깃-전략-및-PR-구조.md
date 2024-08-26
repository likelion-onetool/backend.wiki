# Git Repository
![image](https://github.com/user-attachments/assets/2800092b-6ee1-4908-b920-955aabea07aa)

# Github Flow
![image](https://github.com/user-attachments/assets/844b0187-24c3-4dc6-8da9-f80d7ce16399)

- `upstream`은 `main 브랜치`와 `feature 브랜치들`을 가진다.
- `main 브랜치`는 실제 서비스 되는 브랜치를 의미한다. (CI/CD에 의해 배포되는 브랜치)
- **각 Fork Repository에서 구현된 기능**을 `feature 브랜치`로 `PR`을 보낸 후, 코드리뷰를 통해 **feature 브랜치로 merge**한다.
- **기능이 모두 구현되면** 해당 feature 브랜치를 `main 브랜치로 PR`을 보내 최종적으로 반영한다.


