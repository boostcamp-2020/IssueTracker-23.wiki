# ERD

### Entity
- issue
- user
- comment
- label
- milestone
- image
- repository

### Attribute
- issue
    - id
    - title
    - description
    - create_date
    - update_date
    - close_date 
    - author
    - assignees
    - labels
    - milestone
    - comments
    - issue_number
- user
    - user_id
    - password
    - nickname
    - user_name
    - profile_url
    - oauth
- comment
    - comment_id
    - description
    - author
    - create_date
    - update_date
    - issue_id
- label
    - label_id
    - name
    - color
    - description
- milestone
    - milestone_id
    - title
    - due_date
    - description
    - close_date
![erd-whiteboard-photo](https://user-images.githubusercontent.com/50394490/97594061-a21ff100-1a45-11eb-83bc-87362c3433f1.png)

![IssueTracker-erd](https://user-images.githubusercontent.com/47937211/97310108-36535200-18a6-11eb-9780-f9df815817d9.png)

# 추가 고려 사항

User별로 여러 Repository를 갖고 있고, 해당 Repository별로 다른 Issue들이 있는 것까지 고려할지?

## Entity & Attribute

- repository
    - id
    - owner
    - members
    - name
    - description

![IssueTracker-erd-edited](https://user-images.githubusercontent.com/47937211/97321491-45400180-18b2-11eb-9c87-cfd02a305642.png)


# Table Schema

![issue tracker table schema](https://user-images.githubusercontent.com/50394490/97421347-be416680-194f-11eb-89f2-b5ee6b1a7436.png)

Repository까지 고려해서 Table 변환 (수정: 20.10.28 19:00)
