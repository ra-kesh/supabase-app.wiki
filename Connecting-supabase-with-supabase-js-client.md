### initialsing js client

`npm install @supabase/supabase-js`

- this lib will be always needed while using any js/ts project
- provides a function called `createClient` , that allows us to initialise a client by providing it with the supabase URL and a key

- create a file called `.env.local` and add url and key

`NEXT_PUBLIC_SUPABASE_URL=https://your-url
 NEXT_PUBLIC_SUPABASE_ANON_KEY=sYQMA369pT...
 `

- create a file called `project/src/supabase-utils/browserClient.js`

`import { createBrowserClient } from "@supabase/ssr";
export const getSupabaseBrowserClient = () =>
  createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL as string,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY as string
  );
`

- this complimentary package from `@supabase/ssr` is a framework independent wrapper
- used to make cookie management easy on both frontned and backend

### why not default supabase client

- default supabase client will not store anything readable by server side
- only work for soley a frontend based application
- even if we use it on the backend , it will not work as expected there
- will always assume that no user is logged in, even if you are logged it due to missing cookie management

### Ways to get and set cookies in next js

- based pn the request and response objects ,often named `req` and `res`
- builtin `cookie()` facililty in app router
- only middleware file uses `req` and `res`
- server rendered component , route handler , server action all uses `cookies()`

### To a create supabase client based on req and res for middleware

- create a new file called `supabase-utils/reqResClient`

`import { createServerClient } from "@supabase/ssr";
import { NextRequest, NextResponse } from "next/server";
import { Database } from "../../supabase/supabase";

export const getSupabaseReqresClient = ({
request,
}: {
request: NextRequest;
}) => {
const response = {
value: NextResponse.next({ request: request }),
};

const supabase = createServerClient<Database>(
process.env.NEXT_PUBLIC_SUPABASE_URL as string,
process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY as string,
{
cookies: {
getAll() {
return request.cookies.getAll();
},
setAll(cookiesToset) {
cookiesToset.forEach(({ name, value }) => {
request.cookies.set(name, value);
});

          response.value = NextResponse.next({ request });

          cookiesToset.forEach(({ name, value, options }) => {
            response.value.cookies.set(name, value, options);
          });
        },
      },
    }

);
return { supabase, response };
};
`

- this is little bit complicated due to architectural issue of next js , I will be get back to it, later with proper explanation

### To create supabase backend client with App router

- as we have `cookie` utility from the `next/header`, there's no need to pass anything from outside

`import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export const getSupabaseCookiesUtilClient = async () => {
const cookieStore = await cookies();

return createServerClient(
process.env.NEXT_PUBLIC_SUPABASE_URL as string,
process.env.NEXT_PUBLIC_SUPABASE_ANNON_KEY as string,
{
cookies: {
getAll() {
return cookieStore.getAll();
},

        setAll(cookiesToset) {
          try {
            cookiesToset.forEach(({ name, value, options }) => {
              cookieStore.set(name, value, options);
            });
          } catch (error) {
            console.error("failed to set cookies", error);
          }
        },
      },
    }

);
};
`
