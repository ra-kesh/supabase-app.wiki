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
