## Auth

### OAuth 로그인 리다이렉트
```javascript
Request GET /auth/redirect/{authProvider}

```

```javascript
Response 303
```

### OAuth 인증 코드
```javascript
Request GET /auth/{authProvider}/sign-in?code
```

```javascript
Response 200
{
  accessToken: string
}
```

## Member

### 유저 프로필 정보
```javascript
Request GET /members/profile?username={username}
```

```javascript
Response 200
{
	"id": int,
 	"username": string,
	"profileImage": string,
	"name": string,
	"biography": string,
	"followerCnt": int,
	"followingCnt": int,
	"isFollowing": boolean
}
```

### 유저 개인 정보
```javascript
Request GET /members/me
```

```javascript
Response 200
{
	"id": int,
	"name": string,
 	"usename": string,
	"profileImage": string,
	"name": string,
	"biography": string,
	"email": string
}
```

### 유저 개인 정보 수정
```javascript
Request POST /members/me multipart/form-data
body
{
 	"username": string,
	"biography": string
}
image
```

```javascript
Response 200
```

### 유저 검색
```javascript
Request GET /members/search?username={username}&page={page}
```

```javascript
Response 200
{
  "members": [
		{
			"id": int,
			"username": string,
			"profileImage": string
		},
		{
			"id": int,
			"username": string,
			"profileImage": string
		}
	],
	"last": boolean,
	"offset": int
}
```

### 팔로우
```javascript
Request POST /members/{memberId}/follow
```

```javascript
Response 200
```

### 팔로우 취소

```javascript
Request DELETE /members/{memberId}/follow
```

```javascript
Response 200
```

### 디바이스 토큰 추가

```javascript
Request POST /members/device
{
  "token": string
}
```

```javascript
Response 200
```

## Feed

### 유저 피드 조회

```javascript
Request GET /feed/me?page={page}
```

```javascript
Response 200
{
  "feed": [
		{
			"id": int,
			"username": string,
			"images": [
				"imageUrl": string,
				"imageUrl": string
			],
			"likeCnt": int,
			"content": string,
			"createdAt": yyyy-MM-dd'T'HH:mm:ss,
			"isLike": boolean
		},
		{
			"id": int,
			"username": string,
			"images": [
				"imageUrl": string,
				"imageUrl": string
			],
			"likeCnt": int,
			"content": string,
			"createdAt": yyyy-MM-dd'T'HH:mm:ss,
			"isLike": boolean
		}
	],
	"last": boolean,
	"offset": int
}
```

### 최신 피드 조회

```javascript
Request GET /feed/timeline?page={page}
```

```javascript
Response 200
{
  "timeline": [
		{
			"id": int,
			"imageUrl": string,
		},
		{
			"id": int,
			"imageUrl": string,
		}
	],
	"last": boolean,
	"offset": int
}
```

## Post

### 게시글 업로드

```javascript
Request POST /posts multipart/form-data
body
{
	"content": string"
}
```

```javascript
Response 200
```

### 특정 게시글 조회

```javascript
Request GET /posts/{postId}
```

```javascript
Response 200
{
	"id": int,
	"authorId": int,
	"authorUsername": string,
	"authorProfile": string,
	"images": [
		"imageUrl": string,
		"imageUrl": string
	],
	"likeCnt": int,
	"content": string,
	"createdAt": yyyy-MM-dd'T'HH:mm:ss,
	"isLike": boolean
}
```

### 게시글 삭제

```javascript
Request DELETE /posts
```

```javascript
Response 200
```

## Like

### 좋아요

```javascript
Request POST /posts/{postId}/like
```

```javascript
Response 200
```

### 좋아요 취소

```javascript
Request DELETE /posts/{postId}/like
```

```javascript
Response 200
```

## Comment

### 댓글 조회

```javascript
Request GET /posts/{postId}/comments?page={page}
```

```javascript
Response 200
{
	"comments": [
		{
			"id": int
			"authorId": int,
			"authorProfile": string,
			"authorUsername": string,
			"content": string,
			"createdAt": yyyy-MM-dd'T'HH:mm:ss
			"content": string
		}
	],
	"last": boolean,
	"offset": int
}
```

### 댓글 작성

```javascript
Request POST /posts/{postId}/comments
{
	"content": string
}
```

```javascript
Response 200
```

### 댓글 삭제

```javascript
Request DELETE /posts/{postId}/comments
```

```javascript
Response 200
```

## Alarm

### 알람 조회

```javascript
Request GET /alarms?page={page}
```

```javascript
Response 200
{
	"alarms": [
		{
			"id": int,
			"text": string,
			"read": boolean
		}
	],
	"last": boolean,
	"offset": int
}
```

### 알람 조회

```javascript
Request POST /alarms/{alarmId}/read
```

```javascript
Response 200
```
