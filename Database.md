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

![Copy of IssueTracker-erd](https://user-images.githubusercontent.com/47937211/97310108-36535200-18a6-11eb-9780-f9df815817d9.png)

# Table Schema

![issue tracker table schema](https://user-images.githubusercontent.com/47937211/97379500-4e5bbd80-1908-11eb-975c-8b12b570016e.png)

Repository까지 고려해서 Table 변환

# 추가 고려 사항

User별로 여러 Repository를 갖고 있고, 해당 Repository별로 다른 Issue들이 있는 것까지 고려할지?

## Entity & Attribute

- repository
    - id
    - owner
    - members
    - name
    - description

![image](https://user-images.githubusercontent.com/47937211/97321491-45400180-18b2-11eb-9c87-cfd02a305642.png)


