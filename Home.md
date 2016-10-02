# helloMVC
: This is the home page for shopping
## M(model)
### * Customer.java
* 홈페이지 이용자
- id, password, name, gender, email에 대한 정보를 가짐

### * CustomerService.java
* 홈페이지 이용자들을 관리
- HashMap<String(id), Customer>으로 이용자들을 관리
- addCustomer(Customer customer): Map에 이용자를 추가
- findCustomer(String id): id에 해당하는 이용자가 있는지 확인
- login(String id, String password): id, password와 일치하는 이용자가 있는지 확인

## V(view)
### * index.jsp
* main 화면
- 이용자가 login과 register를 선택하여 해당 page로 이동

### * loginForm.jsp
* login 화면
- id, password를 입력
- login(submit)누르면 -> doLogin(controller)호출

### * loginFail.jsp
* login Fail 화면
- Login Failed: ${넘겨받은 id} is not present.
- *Enter all required information! OR *The details you entered were not found in our system! 출력
- 이용자가 go to home page 클릭 시 --> index page

### * loginSuccess.jsp
* login Success 화면
- ${넘겨받은 customer.name} logged in successfully.
- 이용자가 go to home page 클릭 시 --> index page

### * registerForm.jsp
* register 화면
- id, password, name, gender, email를 입력
- register(submit)누르면 -> doRegister(controller)호출

### * registerFail.jsp
* register Fail 화면
- Register Failed
- *Enter all required information! OR *Username already taken! 출력
- 이용자가 go to home page 클릭 시 --> index page

### * registerSuccess.jsp
* register Success 화면
- Your registered successfully.
- ${넘겨받은 customer} 정보들을 출력
- 이용자가 go to home page 클릭 시 --> index page

### * error.jsp
* error 화면
- 이용자가 go to home page 클릭 시 --> index page

## C(controller)
### * DoLogin.java
* login에 대한 server의 처리
- 이용자가 입력한 id, password값을 request로 넘겨받음
- CustomerService에 login이 가능한 이용자인지 확인
- 해당 정보가 일치하면 로그인 가능 --id넘겨줌--> loginSuccess page
- 해당 정보가 없으면 로그인 불가능 --customer넘겨줌--> loginFail page

### * DoRegister.java
* register에 대한 server의 처리
- 이용자가 입력한 id, password, name, gender, email로 넘겨받음
- 해당 정보로 회원가입 
 1. CustomerService의 Map에 이용자 추가
 2. --customer넘겨줌--> registerSuccess page
- 해당 정보 중 하나라도 입력되지 않거나 로그인 아이디가 중복인 경우 회원가입 불가능 --> reagisterFail page

### * Home.java
* main에 대한 server의 처리
- 이용자가 go to login page 클릭 시 --> loginForm page
- 이용자가 go to register page 클릭 시 --> registerForm page
- 그 외 --> error page