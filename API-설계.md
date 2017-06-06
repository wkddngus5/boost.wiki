# API 설계

|method|api|body parameters|status code|response data|
|---|---|---|---|---|
|GET|/||[[https://rest.codes/flat/full/200.svg]]|[images]|
|GET|/login||[[https://rest.codes/flat/full/200.svg]]|"login plz"|
|GET|/logout||[[https://rest.codes/flat/full/301.svg]]|redirect('/')|
|POST|/user|{email, password, nickname}|[[https://rest.codes/flat/full/201.svg]]|{_id, email, password, nickname}|
||||[[https://rest.codes/flat/full/403.svg]]|{error: 'email overlaped!')|
||||[[https://rest.codes/flat/full/500.svg]]|{error: 'data save failure')|
|POST|/auth/local|{email, password}|[[https://rest.codes/flat/full/301.svg]]|redirect('/')|
||||[[https://rest.codes/flat/full/301.svg]]|redirect('/login')|
|GET|/auth/facebook||[[https://rest.codes/flat/full/301.svg]]|redirect('/')|
||||[[https://rest.codes/flat/full/301.svg]]|redirect('/login')|
|GET|/auth/github||[[https://rest.codes/flat/full/301.svg]]|redirect('/')|
||||[[https://rest.codes/flat/full/301.svg]]|redirect('/login')|
|GET|/image||[[https://rest.codes/flat/full/200.svg]]|[images]
||||[[https://rest.codes/flat/full/301.svg]]|redirect('/login')|
|POST|/image|{iamge_title, image_data, image_desc}|[[https://rest.codes/flat/full/201.svg]]|[image]
|GET|/image/:image_name||[[https://rest.codes/flat/full/200.svg]]|image_file|
|DELETE|/image/:image_id||[[https://rest.codes/flat/full/200.svg]]|{deleted_image}|
|PUT|/image/:image_id|{iamge_title, image_data, image_desc}|[[https://rest.codes/flat/full/201.svg]]|{updated_image}|

