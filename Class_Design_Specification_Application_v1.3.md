# **1. 클래스 설계 - application**
application 패키지 내부 클래스 설계입니다. 유스케이스 설계를 통해 정의된 인터페이스 구현체인 Service 클래스와 데이터 전송을 위한 DTO 클래스를 설계하였습니다. 

# **2. user.application**
user 패키지 application 하위 설계입니다. User 엔티티에 대한 DTO와 Service 클래스가 존재합니다.

### **2.1.1 application.dto.UserDTO.Request**
User 엔티티 요청에 사용될 DTO입니다. 회원가입, 회원 정보 수정 등 요청 정보 전송을 위해 사용됩니다.

![User Request](https://github.com/user-attachments/assets/efe64d3a-7592-4252-9e6e-b6204da4a63e)

### **2.1.2 application.dto.UserDTO.Response**
User 엔티티 응답에 사용될 DTO입니다. 회원 정보 조회 시 데이터 전송을 위해 사용합니다. 해당 회원이 작성한 게시글들을 볼 수 있습니다.

![UserDTO Response](https://github.com/user-attachments/assets/197cb1e9-04a1-4b4e-b3ba-851d23b6c039)

### **2.2 application.service.UserService**
User 도메인의 비즈니스 로직이 들어있는 Service 클래스입니다. UserCrudUseCase 인터페이스와 LoginUseCase 인터페이스를 상속받아 구현됩니다. 

![UserService](https://github.com/user-attachments/assets/498475b5-201c-4610-8910-adecafe973e1)


필드로 UserRepository와 DTO 변환 클래스인 Mapper를 가지고 있습니다. 

# **3. post.application**
post 패키지 application 하위 설계입니다. Post 엔티티에 대한 DTO, 검색 조건을 위한 PostSearchCond와 비즈니스 로직이 담긴 Service 클래스가 존재합니다.

### **3.1.1 application.dto.PostDTO.UserRequest**
Post 엔티티 응답에 사용될 DTO입니다. 회원 전용 DTO로 회원이 게시글 등록 및 수정 요청의 경우 데이터 전송을 담당하게 됩니다. MultipartFile로 이미지 파일 리스트를 가집니다. 

![Post URequest](https://github.com/user-attachments/assets/deabb746-b8d9-4cb1-aedb-35138aecd9e4)

### **3.1.2 application.dto.PostDTO.NonUserRequest**
비회원 유저들을 위한 DTO입니다. 비회원 유저가 게시글 등록 및 삭제 요청 시 데이터 전송을 담당하게 됩니다. 회원 아이디 대신 게시글 표기 이름과 비밀번호를 가지고 있습니다. 

![Post NURequest](https://github.com/user-attachments/assets/c0d66893-aab5-4841-8c1e-6c8406e95ac4)

### **3.1.3 application.dto.PostDTO.Response**
응답에 사용될 DTO입니다. 게시글 조회를 위한 데이터 전송을 담당하고 있습니다.

![Post Response](https://github.com/user-attachments/assets/ca1dc988-8aa4-493e-827a-f92199bcb921)

### **3.1.4 application.dto.PostDTO.UserInfoResponse**
회원 정보 조회 시 해당 회원이 작성한 게시글 전달을 위해 사용되는 DTO입니다. 

![PostDTO UserInfoResponse](https://github.com/user-attachments/assets/f1ccc183-af76-4467-93b6-7a562263f600)

### **3.2 application.dto.PostSearchCond**
Post를 검색하기 위한 조건이 들어있는 클래스입니다. 제목 검색, 내용 검색, 작성자 검색 등을 조합한 검색을 위해 사용됩니다.

![PostSearchCond](https://github.com/user-attachments/assets/7c7594f4-f3bf-4f9a-bfaa-bab1be5fb23e)


### **3.3 application.service.PostService**
Post 도메인의 비즈니스 로직이 정의된 클래스입니다. PostCrudUseCase 인터페이스와 RecommendPostUsecase 인터페이스를 상속받아 구현됩니다. 

![PostService](https://github.com/user-attachments/assets/7e0c7910-e6d7-453a-89f6-817e15d87b29)

필드로 PostRepository와 DTO 변환을 위한 Mapper가 존재합니다. 

# **4. comment.application**
comment 패키지 application 하위 설계입니다. Comment 엔티티의 DTO와 Service 클래스가 존재합니다.

### **4.1.1 application.dto.CommentDTO.UserRequest**
Comment 엔티티 회원 요청에 사용될 DTO입니다. 회원이 댓글 작성 및 수정 요청 시 데이터 전송을 담당합니다.

![comt URequest](https://github.com/user-attachments/assets/389069eb-6f7d-4361-9756-51e81d34b29e)

### **4.1.2 application.dto.CommentDTO.NonUserRequest**
비회원 요청을 담당할 DTO입니다. 비회원 댓글 작성 및 수정 요청에 사용됩니다.

![comt NURequest](https://github.com/user-attachments/assets/75422f02-511e-4a7f-921a-fd573b268c70)

### **4.1.3 application.dto.CommentDTO.Response**
Comment 엔티티 응답에 사용될 DTO입니다. 게시글 조회 시 출력될 댓글 데이터 전송을 담당합니다. 

![comt Response](https://github.com/user-attachments/assets/b474ad3e-a1c2-4b72-a3e0-052e3c065f92)

### **4.2 application.service.CommentService**
Comment 도메인의 비즈니스 로직이 정의된 클래스입니다. CommentCrudUseCase를 상속받아 구현됩니다. 

![comtService](https://github.com/user-attachments/assets/a68c5715-ccc1-49cd-a9f0-2b2c93a81916)

필드로 CommentRepository와 DTO 변환을 위한 Mapper가 존재합니다.

# **5. photo.application**
photo 패키지 application 하위 설계입니다. Photo 엔티티의 DTO와 Service 클래스가 존재합니다.

### **5.1 application.dto.PhotoDTO**
Photo 엔티티 데이터 전송에 사용될 PhotoDTO입니다. 이미지 파일이 저장된 경로, 업로드 시간 등을 가지고 있습니다.

![PhotoDTO](https://github.com/user-attachments/assets/2f337048-4143-43bc-8638-759eb860d1b2) 

### **5.2 application.service.PhotoService**
Photo 도메인의 비즈니스 로직이 정의된 클래스입니다. PhotoCrudUseCase를 상속받아 구현되었습니다. 

![PhotoService](https://github.com/user-attachments/assets/c9615026-5482-4c08-bca5-8400a6a2e988)

필드로 PhotoRepository와 DTO 변환을 위한 Mapper가 존재합니다.
---
DTO 구조 참고: https://github.com/hojunnnnn/board?tab=readme-ov-file#1-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EC%86%8C%EA%B0%9C