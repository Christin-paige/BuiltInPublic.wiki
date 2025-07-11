# Setting up your environment

### 1. Clone the repo

```bash
git clone https://github.com/Christin-paige/BuiltInPublic.git
cd BuiltInPublic
```
### 2. Install dependencies 

```bash
npm install
# or
yarn install
```

### 3. Supabase Local Setup

Running Supabase locally will require the [Supabase CLI](https://supabase.com/docs/guides/local-development?queryGroups=package-manager&package-manager=npm) and [Docker](https://docs.docker.com/engine/install/) installed as prerequisites.

With the Supabase CLI and Docker setup, open a terminal and navigate to the root of the project. Supabase is configured with the toml file in `/supabase/config.toml` and all that should be required to get it running is to start the local Supabase instance

```bash
supabase start
```

***Windows Users:***
If you are using Docker with WSL2, you may encounter an error starting Supabase with the vector service (related to logging). To avoid this, you can exlude it when starting Supabase since it's not necessary buy running:
```bash
supabase start --exclude vector
```
This will skip the vector logging container, which is not compatible with Docker's socket on Windows/WSL2.

It will take a little time for Supabase to download the required Docker containers on the first run. When it's finished you should see an output like this:

```bash
API URL: http://127.0.0.1:54321
GraphQL URL: http://127.0.0.1:54321/graphql/v1
S3 Storage URL: http://127.0.0.1:54321/storage/v1/s3
DB URL: postgresql://postgres:postgres@127.0.0.1:54322/postgres
Studio URL: http://127.0.0.1:54323
Inbucket URL: http://127.0.0.1:54324
JWT secret: super-secret-jwt-token-with-at-least-32-characters-long
anon key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0
service_role key: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImV4cCI6MTk4MzgxMjk5Nn0.EGIM96RAZx35lJzdJsyH-qQwv8Hdp7fsn3W0YpN81IU
S3 Access Key: 625729a08b95bf1b7ff351a663f3a23c
S3 Secret Key: 850181e4652dd023b7a98c58ae0d2d34bd487ee0cc3254aed6eda37307425907
S3 Region: local

```

***NOTE**: The values in the output above only apply to your local instance of Supabase, they may differ on your machine. Never share the anon or service role keys from a production instance.*

### 4. Set up environment variables
- Create a .env file in the root of the project and add:
```bash
NEXT_PUBLIC_SUPABASE_URL=http://127.0.0.1:54321
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6ImFub24iLCJleHAiOjE5ODM4MTI5OTZ9.CRXP1A7WOeoJeXxjNni43kdQwgnWNReilDMblYTn_I0
NEXT_PUBLIC_SUPABASE_SERVICE_ROLE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZS1kZW1vIiwicm9sZSI6InNlcnZpY2Vfcm9sZSIsImV4cCI6MTk4MzgxMjk5Nn0.EGIM96RAZx35lJzdJsyH-qQwv8Hdp7fsn3W0YpN81IU
GITHUB_AUTH_EXTERNAL_CLIENT_ID=123456 //Your Client ID will go here
GITHUB_AUTH_EXTERNAL_SECRET=123456 //Your github secret goes here
GOOGLE_AUTH_EXTERNAL_CLIENT_ID=//Your Client ID will go here
GOOGLE_AUTH_EXTERNAL_SECRET=//Your google secret goes here
```

### 5. Seeding Database
- To seed the database using npm, run:
```bash
npm run db:setup
```
- For yarn, run:
```bash
yarn db:setup
```

- Now you can open [http://localhost:3000](http://localhost:3000) with your browser to see the website.
- And open [http://localhost:54323](http://localhost:54323) with your browser to view the Supabase Dashboard.

#### This step is crucial for seeing data and signing in as a test user.
- To sign in as a test user the testing emails are numbered 1-4: builtinpublic1+testuser1@gmail.com
- The password for each is: builtinpublic123
- Use these test users to try out your code and visualize it.

### 6. Auth Setup
#### To enable Google Auth:
1. Go to your Supabase project
2. Under Authentication > Providers, enable Google
3. Add your credentials (Client ID & Secret from Google Cloud Console)
4. Set redirectTo in the supabase.auth.signInWithOAuth() to call your app URL


#### Supabase Auth Local Setup
Our current setup supports login via GitHub or Google

Of the two, GitHub is the simplest to setup

##### GitHub Auth
You'll need to setup an application in your GitHub account to handle GitHub authentication.

Go to Settings -> Developer Settings and select OAuth apps
![Developer setting screenshot](images/oathapps.png)
Click the New OAuth App button on this screen and you should see the following form:
![Register app form](images/registerapp.png)
Give your app a descriptive name. For the Homepage URL, enter `http://localhost:3000`, this is the URL that requests for authentication will originate from

For the Authorization callback URL, enter `http://localhost:54321/auth/v1/callback`, this is the URL GitHub will redirect to after authenticating

Click the button labeled "Register application"

On the next screen you will see:
![App registration confirmed](images/appregistered.png)

You will need the Client ID and a Client secret to finish. Click the button labeled "Generate a new client secret", and copy the generated secret to the clipboard. Add the following variables to your `.env`

```typescript
GITHUB_AUTH_EXTERNAL_CLIENT_ID=// the Client ID from the previous step
GITHUB_AUTH_EXTERNAL_SECRET=// the generated Client secret from the previous step
```

With your GitHub application created and registered, and your environment variables set, we just need to restart your local Supabase instance. Run the following in your terminal
```bash
supabase stop
supabase start
```

### 7. Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Visiting the login page will allow you to authenticate with GitHub once you've set everything up. After which, you can verify that a user has been created by visiting the Supabase dashboard at `localhost:54323` in your browser.

Select "Table Editor" from the left sidebar, choose the auth schema from the dropdown on the Table Editor screen, and select `users` from the list of tables. You should see that a user has been created with the email you use for GitHub