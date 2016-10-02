# Hello MVC
## src
### controller
* DoLogin.java

 loginForm.jsp에서 입력한 정보를 받아와 customerService의 login 메소드의 결과에 따라 loginFail.jsp나 loginSuccess.jsp를 연결시켜준다.
* DoRegister.java

 registerForm.jsp에서 입력한 정보를 받아와 registerSuccess.jsp에서 입력값들을 출력시킬수 있도록 연결시켜준다.
* Home.java

 하이퍼링크에 따라 loginForm.jsp나 registerForm.jsp로 연결시켜준다.

### model
* Customer.java

 회원의 정보(id, password, 이름, 성별, email)를 담기위한 클래스

### service
* CustomerService.java

 Customer를 관리하기 위한 클래스로, addCustomer()로 회원의 정보 추가, findCustomer()로 회원의 정보 찾기, login()으로 입력한 id와 password의 정보일치 여부를 확인 하는 메소드가 있다.

## WebContent
### view
* loginFail.jsp 

 login 하고자 할 때 입력한 id가 없거나, id의 password가 틀렸을때 보여지는 page
* loginSuccess.jsp

 id와 password의 정보가 일치 하였을 때 보여지는 page
* loginForm.jsp

 id 입력창, password 입력창 그리고 입력 button으로 구성된 page.

 입력 button을 클릭하면 입력한 id와 password 정보가 전달된다.
* registerSuccess.jsp

 회원가입에 성공했을 시에 보여지는 page.
* registerForm.jsp

 회원가입 정보 입력 창으로 자신이 원하는 id, password, 이름, 성별, email