# Setup
1. access to http://localhost:5050
<img src="https://user-images.githubusercontent.com/57817950/145506994-4ee0f95c-fa67-4f89-9ec2-e9961db7b7d8.png" width="50%">

2. メールアドレスとパスワードを入力してログイン
    - email: PGADMIN_DEFAULT_EMAIL(docker-compose.yml)
    - password: PGADMIN_DEFAULT_PASSWORD(docker-compose.yml)
3. Click "Add New Server"
<img src="https://user-images.githubusercontent.com/57817950/145507221-f8fd7140-d1af-47c6-b223-a0a587e1e2c5.png" width="50%">

4. サーバー情報を入力
    - General/Name: 任意
    - Connection/Host name address: postgres
    - Connection/Port: 5432
    - Connection/Maintenance database: POSTGRES_DB(postgres.env)
    - Connection/Username: POSTGRES_USER(postgres.env)
    - Connection/Password: POSTGRES_PASSWORD(postgres.env)

<img src="https://user-images.githubusercontent.com/57817950/145507367-5c6377de-fc47-4d26-9f18-f229ee5e23a3.png" width="40%">
<img src="https://user-images.githubusercontent.com/57817950/145507438-9ae958d9-35f8-45d7-8c23-e645193f3254.png" width="40%">


5. Click "Save"

# Show table 
1. Select "Servers -> {General/Name} -> Databases -> {POSTGRES_DB} -> Schemas -> public -> Tables" in left tab.
<img src="https://user-images.githubusercontent.com/57817950/145507699-51da2fbd-9564-41cc-8cdc-96b8ba41d248.png" width="80%">

2. 任意のテーブルを右クリックして"View/Edit Data -> All Rows"
<img src="https://user-images.githubusercontent.com/57817950/145507769-3a76701f-63c6-42c4-b174-656b43e324e2.png" width="80%">
<img src="https://user-images.githubusercontent.com/57817950/145508226-727d7b05-1ff9-43a9-9ab3-470dc2728a94.png" width="80%">
