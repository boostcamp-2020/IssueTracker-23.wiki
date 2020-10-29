## API 명세
### 목록
- [user](#user-)
  - Login (OAuth)
- [issue](#issues)
  - CREATE
  - READ (Issue list)
  - READ (Detail page)
  - UPDATE (Edit issue)
  - UPDATE (Open / Close)
- [label](#label-label)
  - CREATE
  - READ
  - UPDATE
  - DELETE
- [milestones](#milestones-curling_stone)
  - CREATE
  - READ
  - UPDATE
  - DELETE
- [comment](#comment-left_speech_bubble)
  - CREATE
  - UPDATE
  - DELETE
### user 👫
<!-- - 회원가입
    - method : POST
    - url : /api/user/register
    - request
    - response -->
- 로그인(OAuth)
    - method : GET
    - url : /api/user/login (redirect url)
    - request
        - body
        ```
        {
            req.query.code -> api post authentication server
            response.data.access_token (json)
            github user api get -> userdata{id, name, image ..}
            
        }
        ```
    - response
        ```
        {
            "code" : 200,
            "message" : "Success",
            "data" : {
                "id" : id
            }        
        
        }
        ```

### issues🗨
- CREATE
    - method : POST
    - url : /api/{repositoryId}/issues
    - request
        - body
        ```
        {
            title,
            description,
            assignees:[],
            labels:[],
            milestoneId,
            author
        }
        ```
    - response
        ```
        {
            "code" : 200,
            "message" : "Success",
            "data" : {
                "id" : id
            }
        }
        ```
- READ
    - method : GET
    - url : /api/{repositoryId}/issues
    - request 
    - response
        ```
        {
            "code" : 200,
            "message" : "Success",
            "data" : [
                {
                    "id" : id,
                    "title" : title,
                    "issue_number" : issue_number,
                    "author" : {
                        "id" : id,
                        "name" : name,
                        "profile_url" : profile_url,
                        }
                    "create_date" : create_date,
                    "update_date" : update_date,
                    "close_date": close_date
                    "labels" : [
                        {
                            "id" : id,
                            "name" : name,
                            "color" : color
                        }
                        ...
                    ],
                    "milestone" : {
                        "id" : id,
                        "title" : title
                    },
                    "assignees" : [
                        {
                            "id" : id,
                            "profile_url" : profile_url,
                        },
                        ...
                    ],
                    "number_of_comments": 4
                },
                ...
            ]
        }
        ```
- READ (상세)
    - method : GET
    - url : /api/{repositoryId}/issues/{issueId}
    - request 
    - response
        ```
        {   
            "code": 200,
            "message" : "Success",
            "data": {
                "title" : title,
                "description" : description,
                "author" : {
                    "profile_url" : profile_url,
                    "id" : id,
                    "user_name" : user_name,
                },
                "create_date" : create_date,
                "update_date" : update_date,
                "close_date" : close_date,
                "issue_number" : issue_number,
                "milestone" {
                    "id" : id,
                    "title" : title,
                    "due_date" : due_date,
                    "number_of_opened_issues": 3,
                    "number_of_closed_issues": 0,
                },
                "labels" : [
                    {
                        "id": id,
                        "name": name,
                        "color": color
                    },
                    ...
                ],
                "comments" : [
                    {
                        "author" : {
                            "profile_url" : profile_url,
                            "id" : id,
                            "user_name" : user_name,
                        },
                        "description" : description,
                        "create_date" : create_date,
                        "update_date" : update_date,
                    },
                    ...
                ],
                "assignees" : [
                    {
                        "id": id,
                        "user_name": user_name,
                        "profile_url": profile_url
                    },
                    ...
                ]
            }
            
        }
        ```

- UPDATE (issue 수정)
    - method : PUT
    - url : /api/{repositoryId}/issues
    - request
        - body
        ```
        {
            id,
            title,
            description,
            assignees:[],
            labels:[],
            milestoneId
        }
        ```
    - response
        ```
        {
            "code": 200,
            "message": "Success",
            "data": {
                "id" : id
            }
        }
        ```

- UPDATE (open,close)
    - method : PATCH
    - url : /api/{repositoryId}/issues
    - request
        - body
        ```
        {
            id,
            open
        }
        ```
    - response
        ```
        {
            "code": 200,
            "message": "Success",
            "data": {
                "id" : id
            }
        }
        ```

### label :label: 
- CREATE
    - method : POST
    - url : /api/{repositoryId}/labels
    - request
        - body
        ```
        {    
            name,
            description,
            color,
        }
        ```
    - response
        ```
        {
            "code" : 200,
            "message" : "Success",
            "data" : {
                "id" : id
            }
        }
        ```
- READ
    - method : GET
    - url : /api/{repositoryId}/labels
    - request
    - response
        ```
        { 
            "code" : 200,
            "message" :"Success", 
            "data" : [
                {
                    "id" : id,
                    "name" : name,
                    "description" : description,
                    "color" : color
                },
                ...
            ]
        }
        ```        
- UPDATE
    - method : PUT
    - url : /api/{repositoryId}/labels
    - request
        - body
        ```
        {
            id,
            name,
            description,
            color
        }
        ```
    - response
        ```
        {
            "code": 200,
            "message": "Success",
            "data": {
                "id": id
            }
        }
        ```
- DELETE
    - method : DELETE
    - url : /api/{repositoryId}/labels/{labelId}
    - request
    - response
        ```
        {
            "code": 200,
            "message": "Success"
        }
        ```

### milestones :curling_stone: 
- CREATE
    - method : POST
    - url : /api/{repositoryId}/milestones
    - request
        - body
            ```
            {
                title (required),
                due_date (optional),
                description (optional)
            }
            ```
    - response
        ```
        { 
            "code" : 201,
            "message" :"Success", 
            "data" : {
                "id" : id
            },
        }
        ```


- READ
    - method : GET
    - url : /api/{repositoryId}/milestones
    - request
    - response
        ```
        { 
            "code" : 200, 
            "data" : [
                {
                    "id" : id,
                    "title" : title,
                    "description" : description,
                    "due_date" : due_date,
                    "number_of_opened_issues": 3,
                    "number_of_closed_issues": 0,
                },
                ...
            ]
        }
        ```
- UPDATE
    - method : PUT
    - url : /api/{repositoryId}/milestones
    - request
        ```
       {
            id,
            title,
            due_date,
            description,
            close_date
        }
        ```
    - response
        ```
        { 
            "code" : 200, 
            "data" : {
                "id" : id
            }
        }
        ```
- DELETE
    - method : DELETE
    - url : /api/{repositoryId}/milestones/{milestoneId}
    - request
    - response
        ```
        { 
            "code" : 200,
            "message" : "Success"
        }
        ```
        
### comment :left_speech_bubble: 
- CREATE
    - method : POST
    - url : /api/{issueId}/comments
    - request
        - body
        ```
        {
            "description" : description,
            "authorId" : authorId,
        }
        ```
    - response
        ```
        {
            "code" : 201,
            "data" : {
                "id": id
            }
        }
        ```

- UPDATE
    - method : PUT
    - url : /api/{issueId}/comments
    - request
        - body
        ```
        {
            "id" : id,
            "description" : description,
        }
        ```
    - response
		```
        { 
            "code" : 200, 
            "data" : {
                "id" : id
            }
        }
        ```
- DELETE
    - method : DELETE
    - url : /api/{issueId}/comments/{commentId}
    - request
    - response
		```
        { 
            "code" : 200, 
            "message" : "Success",
        }
        ```


### 공통
- FAIL (Server Error)
```
{
    "code" : 500,
    "message" : "Fail"
}
```
- FAIL (Not Found)
```
{
    "code": 404,
    "message": "Fail"
}
```

- FAIL (Unauthorized)
```
{
    "code": 401,
    "message": "Fail"
}
```
