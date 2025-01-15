### To create a next js project,just run the following

`npx create-next-app 'app-name' --app --src-dir --use-pnpm --eslint`

### To Install Supabase CLI

`npm install supabase --save-dev`

### Supabase Instances

- supabase is essentially a postgres db with services surrounding it , all tied together via containers
- once such setup is called supabase instance or project
- for each webapp you will have one

### To initialise a supabase instance in the project directory

`npx supabase init`

this will create a new `path/project/supabase` folder with few files in it.
Also creates `config.toml` file

Config.toml - contains a complete working configuration that CLI uses to run the local setup

### To start your first supabase instance

- `cd` into `supabase` folder , call `npx supabase start
- it will take some time and provide you with something like below

![Screenshot 2025-01-15 at 8 24 38 PM](https://github.com/user-attachments/assets/534814ea-4771-4101-9b72-5e7941a052d4)

- save all these somewhere if you want

### What are these things

API URL

- connection url for supabase instance
- unified url that takes all your api calls and depending on the path forward them to correct service to be processed

DB URL

- connection url for db itself,bypassing other services
- already in the form of a PostgreSQL connection string and includes the protocol username and password

STUDIo URL

- dashbaoard url where we conveniently manage and structure data within supabase

Inbucket URL

- a dummy mail server to catch all emails that the services of your local supabase might send such as password recovery or magic login

JWT Secret

- JSON Web Token , ia an encrypted json-formatted value that usually contains authentication data
- this is the secret key with which those encrypted token values are generated
- done internally within suppabase

annon key

- allows us to conect to our instance with the supabase lib
- does not provide any permission by default
- does not matter if it is leaked

service_role key

- superadmin key that allows any kind of manipulation
- should be never used in frontend

### To manage multiple local supabase instance

- `npx supabase stop`
- inside `config.toml` change `port` to something unique
