# API 설계

|method|api|body parameters|status code|response data|
|---|---|---|---|---|
|GET|/||200|[images]|
|GET|/login||200|"login plz"|
|GET|/logout||301|redirect('/')|
|POST|/user|{email, password, nickname}|201|{_id, email, password, nickname}|
|POST|/auth/local|{email, password}|301|redirect('/')|
|GET|/auth/facebook||301|redirect('/')|
|GET|/auth/github||301|redirect('/')|
|GET|/image|200|[images]
|POST|/image|{iamge_title, image_data, image_desc}|201|[image]
|GET|/image/:image_name||200|image_file|
|DELETE|/image/:image_id||200|{deleted_image}|
|PUT|/image/:image_id||200|{updated_image}|



|controller|api|method|role|
|---|---|---|---|
|Main|/|GET|index.html 리턴|
||/game|GET|game_room.html 리턴|
||/login|GET|login_page.html 리턴|
||/signup|GET|signup_page.html 리턴|
||/logout|GET|logout & redirect to /|
|Room|/rooms|GET|대기실 화면|
||/rooms|POST|room을 생성하고 입장|
||/rooms/{id}|GET|id로 room을 찾아 입장|
||/rooms/{id}|DELETE|입장해있던 room에서 나가기|
