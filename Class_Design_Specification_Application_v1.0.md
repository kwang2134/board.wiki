# **1. 클래스 설계 - application**
application 패키지 내부 클래스 설계입니다. 유스케이스 설계를 통해 정의된 인터페이스 구현체인 Service 클래스와 데이터 전송을 위한 DTO 클래스를 설계하였습니다. 

# **2. user.application**
user 패키지 application 하위 설계입니다. User 엔티티에 대한 DTO와 Service 클래스가 존재합니다.

### **2.1 application.dto.UserDTO**
User 엔티티 데이터 전송에 사용될 UserDTO 입니다. 비밀번호와 외래키로 연결된 테이블 정보를 제외한 나머지를 가지고 있습니다.

![UserDTO](https://github.com/user-attachments/assets/4416b0ab-684b-498f-8ec0-410e5548f387)


### **2.2 application.service.UserService**
User 도메인의 비즈니스 로직이 들어있는 Service 클래스입니다. UserCrudUseCase 인터페이스와 LoginUseCase 인터페이스를 상속받아 구현됩니다. 

![UserService](https://github.com/user-attachments/assets/3380387a-531e-40fd-965f-a61dfb45a4b8)


필드로 UserRepository와 DTO 변환 클래스인 Mapper를 가지고 있습니다. 

# **3. post.application**
post 패키지 application 하위 설계입니다. Post 엔티티에 대한 DTO, 검색 조건을 위한 PostSearchCond와 비즈니스 로직이 담긴 Service 클래스가 존재합니다.

### **3.1 application.dto.PostDTO**
Post 엔티티 데이터 전송에 사용될 PostDTO 입니다. 외래키로 연결된 테이블을 제외하면 엔티티와 거의 동일한 모습입니다. 

![PostDTO](https://github.com/user-attachments/assets/d405a1d8-7807-418e-b881-31ee4ca45a5c)


### **3.2 application.dto.PostSearchCond**
Post를 검색하기 위한 조건이 들어있는 클래스입니다. 제목 검색, 내용 검색, 작성자 검색 등을 조합한 검색을 위해 사용됩니다.

![PostSearchCond](https://github.com/user-attachments/assets/7c7594f4-f3bf-4f9a-bfaa-bab1be5fb23e)


### **3.3 application.service.PostService**
Post 도메인의 비즈니스 로직이 정의된 클래스입니다. PostCrudUseCase 인터페이스와 RecommendPostUsecase 인터페이스를 상속받아 구현됩니다. 

![PostService](https://github.com/user-attachments/assets/dbfd2b48-4715-4d0c-8398-99e25a2ae9dd)


필드로 PostRepository와 DTO 변환을 위한 Mapper가 존재합니다. Repository 설계 시 searchPosts에 사용될 검색 쿼리를 분리할 Repository가 추가될 예정입니다. 

# **4. comment.application**
comment 패키지 application 하위 설계입니다. Comment 엔티티의 DTO와 Service 클래스가 존재합니다.

### **4.1 application.dto.CommentDTO**
Comment 엔티티 데이터 전송에 사용될 CommentDTO 입니다. 

![CommentDTO](https://github.com/user-attachments/assets/ac82e987-ba1d-4ef1-be14-539dffb81982)


Post와 마찬가지로 엔티티와 비슷한 형태입니다. 

### **4.2 application.service.CommentService**
Comment 도메인의 비즈니스 로직이 정의된 클래스입니다. CommentCrudUseCase를 상속받아 구현됩니다. 

![CommentService](https://github.com/user-attachments/assets/a9821ada-a6f2-4dcd-a65b-7a047dc8ec81)


필드로 CommentRepository와 DTO 변환을 위한 Mapper가 존재합니다.

# **5. photo.application**
photo 패키지 application 하위 설계입니다. Photo 엔티티의 DTO와 Service 클래스가 존재합니다.

### **5.1 application.dto.PhotoDTO**
Photo 엔티티 데이터 전송에 사용될 PhotoDTO 입니다.

![PhotoDTO](https://github.com/user-attachments/assets/076f009c-1883-40c3-add5-cd81fbaebac4)


엔티티와 동일하지만 객체를 아이디만 전달하는 방식으로 변경되었습니다. 

### **5.2 application.service.PhotoService**
Photo 도메인의 비즈니스 로직이 정의된 클래스입니다. PhotoCrudUseCase를 상속받아 구현되었습니다. 

![PhotoService](https://github.com/user-attachments/assets/142e3ca6-7eee-4b3f-9bb5-cf17602274f8)

필드로 PhotoRepository와 DTO 변환을 위한 Mapper가 존재합니다.