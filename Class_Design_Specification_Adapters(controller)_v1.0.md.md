# **1. 클래스 설계 - adapters(Controller)** 
adapters 패키지의 Controller 부분 설계입니다. Thymeleaf를 사용한 Server-Side Rendering 형태를 사용하기 때문에 직접 html을 렌더링 할 FormController와 로직 처리를 담당할 Controller로 분리하여 설계하였습니다. 

# **2. user.adapters.controller**
User 도메인의 Controller입니다. html 렌더링을 위한 UserFormController와 요청 처리를 위한 UserController가 존재합니다. 

### **2.1 UserFormController**
회원 관련 html을 렌더링하는 Controller입니다. 회원 가입, 로그인, 회원 정보 페이지 등을 불러옵니다. 

![UserFormController](https://github.com/user-attachments/assets/e6b0d5e7-4946-4a0e-8275-566b9caab80c)

### **2.2 UserController**
html 렌더링 없이 로직 처리에 사용되는 Controller입니다. 회원 가입, 로그인, 회원 정보 수정 처리를 위한 로직이 존재합니다.

![UserController](https://github.com/user-attachments/assets/59afa00b-0bb3-43bc-8a17-6ecd4f745e80)

# **3. post.adapters.controller**
Post 도메인의 Controller입니다. html 렌더링을 위한 PostFormController와 요청 처리를 위한 PostController가 존재합니다.

### **3.1 PostFormController**
게시글 관련 html을 렌더링하는 Controller입니다. 게시글 조회, 작성, 수정 등을 불러옵니다.

![PostFormController](https://github.com/user-attachments/assets/667a73f7-24ec-4348-bb46-3a5e64a8f86c)

### **3.2 PostController**
게시글 관련 로직 처리에 사용되는 Controller입니다. 게시글 작성, 수정, 삭제, 추천수 처리 로직이 존재합니다.

![PostController](https://github.com/user-attachments/assets/7c507b38-c7a8-45fa-95b8-03088af13238)

# **4. comment.adapters.controller**
Comment 도메인의 Controller입니다.  Post의 게시글 조회 시점에 같이 추가되어 렌더링 되기 때문에 별도의 FormController 없이 로직 처리를 위한 Controller만 존재합니다.

### **4.1 CommentController**
댓글 작성, 수정, 삭제 등 처리하는 로직이 존재합니다.

![CommentController](https://github.com/user-attachments/assets/c175b3c2-7638-4dd5-88c0-d0e3af3be383)

# **5. photo.adapters.controller**
photo 도메인의 Controller입니다. Comment와 마찬가지로 로직 처리를 위한 Controller만 존재합니다.

### **5.1 PhotoController**
이미지 등록, 삭제 처리를 위한 로직이 존재합니다.

![PhotoController](https://github.com/user-attachments/assets/dc4f2fff-558d-434e-a962-2db4de46697b)