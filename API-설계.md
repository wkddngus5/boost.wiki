# API 설계
[[https://rest.codes/flat/full/200.svg]]

|method|api|body parameters|status code|response data|
|---|---|---|---|---|
|GET|/||200|[images]|
|GET|/login||200|"login plz"|
|GET|/logout||301|redirect('/')|
|POST|/user|{email, password, nickname}|201|{_id, email, password, nickname}|
||||403|{error: 'email overlaped!')|
||||500|{error: 'data save failure')|
|POST|/auth/local|{email, password}|301|redirect('/')|
||||301|redirect('/login')|
|GET|/auth/facebook||301|redirect('/')|
||||301|redirect('/login')|
|GET|/auth/github||301|redirect('/')|
||||301|redirect('/login')|
|GET|/image||200|[images]
||||301|redirect('/login')|
|POST|/image|{iamge_title, image_data, image_desc}|201|[image]
|GET|/image/:image_name||200|image_file|
|DELETE|/image/:image_id||200|{deleted_image}|
|PUT|/image/:image_id||200|{updated_image}|

