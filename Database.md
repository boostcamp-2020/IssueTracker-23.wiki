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

# 추가 고려 사항

User별로 여러 Repository를 갖고 있고, 해당 Repository별로 다른 Issue들이 있는 것까지 고려할지?

## Entity & Attribute

- repository
    - id
    - owner
    - members
    - name
    - description

![Copy of IssueTracker-erd_v2](https://user-images.githubusercontent.com/47937211/97312021-60a60f00-18a8-11eb-9ee3-0626d6f6ec14.png)

