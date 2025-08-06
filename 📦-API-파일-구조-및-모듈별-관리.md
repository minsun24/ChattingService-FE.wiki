
## 📌 목적

- 프로젝트 전역에서 Axios 인스턴스를 통합하여 사용
- 모든 API 요청에 `baseURL`, 공통 헤더, accessToken 자동 삽입
- 추후 도메인 변경, 인증 방식 변경 등에 유연하게 대응 가능

<br>

## ✨ 모듈별 관리 장점

- ✅ 기능별 API 분리로 가독성 향상
- ✅ axios 인스턴스 분리로 공통 처리 일원화
- ✅ API 경로/도메인 변경 시 `api.js`만 수정하면 됨
- ✅ 신규 API 추가 시 구조 통일 유지

<br>

## 📁 디렉터리 구조
```
src/
└── api/
    ├── api.js         ← axios 인스턴스 (기본 설정)
    ├── auth.js        ← 로그인 등 인증 관련 API
    └── members.js     ← 회원 목록, 프로필 등 사용자 관련 API
```


## 🔗 api.js
> 공통 axios 인스턴스를 설정하는 파일  
> 모든 요청에 `baseURL`, `Content-Type`, `Authorization` 헤더 자동 포함

```
import axios from 'axios'
import { useUserStore } from '@/stores/userStore'


const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL,  // 공통 prefix
  headers: {
    'Content-Type': 'application/json'
  }
})

// pinia에서 accessToken 을 가져와서 자동 삽입하는 방식
api.interceptors.request.use((config) => {
  const userStore = useUserStore()

  //  store 초기화가 선행되어야 함.
  if (userStore.accessToken) {
    config.headers.Authorization = `Bearer ${userStore.accessToken}`
  }

  return config
})


export default api
```



## 🔐 auth.js
> 인증 관련 API 모듈

```
// src/api/auth.js

import api from '@/api/api'

// 로그인
export const login = (payload) => {
  return api.post('/auth/login', payload)
}

// 이메일 인증 코드 요청
export const sendEmailCode = (payload) => {
  return api.post('/auth/email/send', payload)
}

// 이메일 인증 코드 확인
export const varifyEmailCode  = (payload) => {
  return api.post('/auth/email/verify', payload)
}

```

## 👥 members.js
> 회원 관련 API 모듈

```
//  (회원 Member 도메인 api 모음)
import api from '@/api/api'

// RequeatMappgin("/members")

// 회원가입
export const signup = (payload) => {
    return api.post('/members/signup', payload);
}

```

<br>

## 📚 참고
- .env에 API 주소 지정
```
VITE_API_URL=http://localhost:5000/api
```
=> axios.create()로 만든 인스턴스를 통해 API 호출 시, api.get(...), api.post(...) 형식으로 간결하게 작성 가능

<br>

## ✅ 향후 확장 방향
interceptors.response를 활용한 공통 에러 처리

API 버전(v1, v2) 분리

토큰 만료 시 자동 재발급 로직 추가




