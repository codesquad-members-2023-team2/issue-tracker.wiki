# API RETURN 예시

## HTTP Response Header

```json
{
	"status" : "Number",
	"message" : "String",
	"servertime" : "String"
}
```

## HTTP Response Body

```json
{
	"data" : "Object"
}
```

# OAuth

## FE/iOS

- 깃헙으로 로그인 버튼 클릭
- → code를 받으면 code와 함께 `/api/oauth/login?code={code}` 로 요청
- →

## OAuth 인증(연동) (GET /oauth)

### Response

```json
{
	"code" : "String"
}
```

- code (아래 2개의 API의 query parameter에 활용)

## OAuth로 로그인 (GET /api/oauth/login?code=)

### Response

```json
{
	"id" : "Number",
	"loginId" : "String",
	"profileUrl" : "String"
}	
```

# issue

## 이슈 목록 조회 (GET /issues/, GET /)

### 기능

- 이슈 목록을 조회합니다. (default: 열린 이슈만)

### query parameter (filter, page, search 등)

(GET /issues?`status`=조건A&`assignee`조건B&search=이슈이름…)

- ?`status`=open/close&`assignee`=유저id,유저id&`label`=레이블id&`milestone`=마일스톤id&`writer`=작성자id&`pageNum`=페이지번호
- pageNum이 없으면 1페이지에 보여지는 목록을 반환
    - ?pageNum=1    // offset은 10으로 고정되었으므로 없어도 됨.
- 필터 조건 추가
    - &filter=조건A+조건B..
- 검색 조건이 추가
    - &search=이슈이름
- 검색만 있으면
    - ?search=title

### http status code Ex

```json
// 정상
{
	"status" : 200,
	"message" : "메세지 형식 정하기(ex. 이슈 목록 조회를 성공했습니다.)"	
}

// 비회원 유저가 요청한 경우
{
	"status" : 403,
	"message" : "메시지 형식 정하기(ex. 권한이 없습니다.)"	
}

// offset 또는 pageNum이 없는 경우
{
	"status" : 400,
	"message" : "메시지 형식 정하기(ex. 필수 정보가 없습니다.)"	
}
```

### response

```json
{
	"issues" : [{
		"issueId" : "Number",
		"title" : "String",
		"content" : "String",
		"userName" : "String",   // 작성자
		"profileUrl" : "String",
		"isOpen" : "Boolean",
		"createdAt" : "String",   // YYYY-MM-DD HH:mm:ss
		"closedAt" : "String",   // YYYY-MM-DD HH:mm:ss
		"milestoneName" : "String"
		"labelList" : [{
			"labelId" : "Number",
			"labelName" : "String",
			"backgroundColor" : "String", //#000000
			"fontColor" : "String" //#000000
		}]
	}],
	"userList" : [{   // 담당자 필터, 작성자 필터에 같이 사용
		"userId" : "Number",   // id
		"userName" : "String",   // username
		"profileUrl" : "String"
	}],
	"labelList" : [{
		"labelId" : "Number",
		"labelName" : "String",
		"backgroundColor" : "String",
		"fontColor" : "String",
		"description" : "String"
	}],
	"miletoneList" : [{
		"milestoneId" : "Number",
		"milestoneName" : "String",
		"description" : "String"
	}],
	"countAllLabels": "Number",
	"countAllMilestones" : "Number",
	"countAllClosedMilestones" : "Number",
	"countOpenedIssues" : "Number",
	"countClosedIssues" : "Number"
}
```

## 이슈 목록 페이지에서 열기/닫기 (PATCH /issues)

### 기능

- 이슈 목록 페이지에서 선택한 이슈들을 열거나 닫을 수 있습니다.
- Open 이슈면 Close 상태로 변경, Close 이슈면 Open으로 변경 / 그 외 예외처리(동시에 요청하는 경우)

### request body

```json
// 닫을 또는 열 이슈들의 issueId
{
	"issues" : [
			"issueId" : "Number", //1,2 ...
			"isOpen" : "Boolean" // Open이면 True, Close면 False **바꿀 상태**를 기준으로 보내주세요. (iOS랑도 얘기)
		]
}
```

### response: redirect (GET /issues)

---

## 이슈 상세 조회 페이지에서 열기/닫기 (PATCH /issues/{issueId}/status)

### 기능

- 이슈 상세 페이지에서 해당 이슈를 열거나 닫을 수 있습니다.
- Open 이슈면 Close 상태로 변경, Close 이슈면 Open으로 변경 / 그 외 예외처리(동시에 요청하는 경우)

### request body

```json
// 닫을 또는 열 이슈들의 issueId
{
	"isOpen" : "Boolean"   // 변경할 상태를 기준으로 Open이면 True, Close면 False
}
```

### response: redirect (GET /issues/{issueId})

---

## 이슈 폼 조회 (GET /issues/create)

### 기능

- 이슈 폼을 조회할 수 있습니다.

### response

```json
{
	"userList" : [{   // 담당자 필터, 작성자 필터에 같이 사용
		"userId" : "Number",   // id
		"userName" : "String",   // username
		"profileUrl" : "String"
	}],
	"labelList" : [{
		"labelId" : "Number",
		"labelName" : "String",
		"backgroundColor" : "String",
	}],
	"miletoneList" : [{
		"milestoneId" : "Number",
		"milestoneName" : "String",
		"countAllIssues" : "Number",
		"countAllClosedIssues" : "Number",
		"progress" : "Number" // (%)
	}]
}
```

---

## 새로운 이슈 생성 (POST /issues)

### request body

```json
// 제목과 코멘트는 필요(프론트, iOS, BE 전부 처리 권장)

{
	"title" : "String",
	"content" : "String",
	"imgUrl" : "String",
	"userId" : "Number",   // 작성자
	"userList" : [{   // 담당자 목록
		"userId" : "Number"   // id
	}],
	"labelList" : [{ //라벨 목록
		"labelId" : "Number"
	}], 
	"milestoneId" : "Number"
}
```

### response (redirect GET /issues)

## 이미지 첨부 (POST /issues/image)

### request

```json
"imageData" : "multi-part-form-data"  // ??
```

### response

```json
"imageUrl" : "String"
```

## 이슈 상세 조회(GET /issues/{issueId})

### 기능

- 특정 이슈에 대한 상세 내용을 조회합니다.

### response

```json
{
	"issueId" : "Number",
	"title" : "String",
	"content" : "String",
	"userName" : "String",   // 작성자
	"profileUrl" : "String",
	"isOpen" : "Boolean",
	"createdAt" : "String",   // YYYY-MM-DD HH:mm:ss
	"closedAt" : "String",   // YYYY-MM-DD HH:mm:ss
	"attachedMilestone" : {
		"milestoneId" : "Number",
		"milestoneName" : "String",
		"countAllIssues" : "Number",
		"countAllClosedIssues" : "Number",
		"progress" : "Number"   //5(%)
	},
	"attachedLabelList" : [{
		"labelId" : "Number",
		"labelName" : "String",
		"backgroundColor" : "String",   //#000000
		"fontColor" : "String"   //#000000
	}],
	"attachedAssigneeList" : [{   // 담당자 리스트
		"userId" : "Number",
		"userName" : "String",   // username
		"profileUrl" : "String"
	}],
	"commentList" : [{
		"commentId" : "Number",
		"userId" : "Number",   //세션과 비교
		"userName" : "String",
		"profileUrl" : "String",
		"content" : "String",
		"createdAt" : "String",   // YYYY-MM-DD HH:mm:ss
		"updateAt" : "String"   // YYYY-MM-DD HH:mm:ss
	}],
	"userList" : [{   // 담당자 필터, 작성자 필터에 같이 사용
		"userId" : "Number",   // id
		"userName" : "String",   // username
		"profileUrl" : "String"
	}],
	"labelList" : [{
		"labelId" : "Number",
		"labelName" : "String",
		"backgroundColor" : "String",
		"fontColor" : "String",
		"description" : "String"
	}],
	"milestoneList" : [{
		"milestoneId" : "Number",
		"milestoneName" : "String",
		"description" : "String"
	}]
}
```

---

## 상세 이슈 제목 수정(편집) (PATCH /issues/{issueId}/title)

### 기능

```jsx
// 해당 이슈에 대해 수정할 정보

{
	"title" : "String"
}
```

## 상세 이슈 내용 수정 (PATCH /issues/{issueId}/content)

### 기능

```jsx
// 해당 이슈에 대해 수정할 정보

{
	"title" : "String",
}
```

## 상세 이슈 Assignee 수정 (PATCH /issues/{issueId}/assignees)

```jsx
// 해당 이슈에 대해 수정할 정보

{
	"userList" : [{   // 담당자 목록
		"userId" : "Number"   // id
	}]
}
```

## 상세 이슈 Milestone 수정 (PATCH /issues/{issueId}/milestones)

```jsx
// 해당 이슈에 대해 수정할 정보

{
	"milestoneId" : "Number"
}
```

## 상세 이슈 Label 수정 (PATCH /issues/{issueId}/labels)

```jsx

{
	"labelList" : [{ //라벨 목록
		"labelId" : "Number"
	}]
}
```

### response : redirect:/issues/{issueId}

# label

## label 목록 조회 (GET /labels)

- 레이블 목록
    - 레이블 명
    - 레이블 배경 색상
    - 레이블 설명
    - 레이블 폰트 색상
- 레이블 전체 개수

### response

```json
{
	"labelList" : [{
		"labelId" : "Number",
		"labelName" : "String",
		"backgroundColor" : "String",
		"fontColor" : "String",
		"description" : "String"
	}],
	"countAllLabels": "Number",
	"countAllMilestones" : "Number"
}
```

## label 등록 (POST /labels)

### 기능

- 새로운 label을 추가할 수 있습니다.

### request

```json

{
	"labelName" : "String",
	"backgroundColor" : "String",
	"fontColor" : "String",
	"description" : "String"
}
```

### response

- 성공 시 : 200 OK
- 실패 시 : 400 Bad Request

## label 수정 (PATCH /labels/{labelId})

### 기능

- label을 수정할 수 있습니다.

### request

```json

{
	"labelName" : "String",
	"description" : "String",
	"backgroundColor" : "String",
	"fontColor" : "String"
}
```

### response

- 성공 시 : 200 OK
- 실패 시 : 400 Bad Request

## label 삭제 (DELETE /labels/{labelId})

### 기능

- label을 삭제할 수 있습니다.

### request

```json
//empty
```

### response

- 성공 시 : 200 OK
- 실패 시 : 400 Bad Request

# comment

## comment 등록 (POST /issues/{issueId})

### 기능

- 특정 이슈에 대해 댓글을 추가할 수 있습니다.

### request body

```json
// 댓글 내용 + (user_id)
{
	"userId" : "Number",   // 댓글 작성자(댓글을 작성하는 유저의 Id)
	"content" : "String",
}
	
```

### response

- 성공 시 : 200 OK
- 실패 시 : 400 Bad Request

## comment 수정 (PATCH /issues/{issueId}/comments/{commentId})

### 기능

- 본인이 작성한 댓글을 수정할 수 있습니다.

### request body

```json

{
	"userId" : "Number",   // 댓글 작성자(댓글을 작성하는 유저의 Id)
	"content" : "String"
}
	
```

### response

- 성공 시: 200 OK
- 실패 시: 400 Bad Request

## comment 삭제 (DELETE /issues/{issueId}/comments/{commentId})

### 기능

- 본인이 작성한 댓글을 삭제할 수 있습니다.

### request

empty

### response

- 성공 시: 200 OK
- 실패 시: 400 Bad Request

# milestone

## milestone 목록 조회 (GET /milestones)

### 기능

- 마일스톤 목록을 조회할 수 있습니다.

### response

```json

{
	"miletoneList" : [{
		"milestoneId" : "Number",
		"milestoneName" : "String",
		"description" : "String",
		"isOpen" : "boolean",
		"completedAt" : "String", //YYYY-MM-DD HH:mm:ss
		"countAllIssues" : "Number",
		"countAllClosedIssues" : "Number",
		"progress" : "Number"
	}],
	"countOpenedMilestones" : "Number",
	"countClosedMilestones" : "Number",
	"countAllMilestones" : "Number",
	"countAllLabels" : "Number"
}
```

## milestone 생성 (POST /milestones)

### 기능

- 새로운 milestone을 생성할 수 있습니다.

### request

```json

{
		"name" : "String",
		"description" : "String",
		"completedAt" : "String", // YYYY-MM-DDTHH:mm:ss
		"isOpen" : "Boolean"
}
```

### response

- 성공 : 200 OK
- 실패 : 400 Bad Request

## milestone 수정 (PATCH /milestones/{milestoneId})

### 기능

- milestone을 수정할 수 있습니다.

### request

```json

{
	"name" : "String",
	"description" : "String",
	"completedAt" : "String", //YYYY-MM-DD HH:mm:ss
	"isOpen" : "Boolean"
}
```

### response

- 성공 시: OK 200
- 실패 시: Bad Request 400

## milestone 삭제 (DELETE /milestones/{milestoneId})

### 기능

- milestone을 삭제할 수 있습니다.

### request

```json
//empty
```

### response

- 성공 시: 200 OK
- 실패 시: 400 Bad Request