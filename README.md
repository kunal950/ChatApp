# Chat App

[Open the live app](http://13.204.80.10:3000/login) · [Browse the frontend source](./frontend/src/) · [Open the chat page code](./frontend/src/app/chat/page.tsx)

Chat App is a real-time, one-to-one messaging app. Users sign in with an email code, find other users, and exchange text and images. The chat screen shows online status, typing indicators, unread counts, and read receipts.

## Try the live app

1. Open [the login page](http://13.204.80.10:3000/login). The EC2 deployment uses **HTTP on port 3000**.
2. Enter an email address you can access. Enter the six-digit code from your inbox within five minutes. You can request another code after one minute.
3. On first sign-in, the app creates your account automatically. Open **New Chat**, search for another user, and select them to start messaging.

To test both sides of a conversation, sign in with a second email address in a private browser window. Use test accounts and non-sensitive messages because the demo uses unencrypted HTTP.

## Get the source code

The [frontend](https://github.com/kunal950/ChatAppFrontend) and [backend](https://github.com/kunal950/chatAppBackend) are Git submodules. Each has its own history. To download both at the versions used by this project, replace `<parent-repository-url>` with the parent repository's clone URL.

```bash
git clone --recurse-submodules <parent-repository-url> ChatApp
cd ChatApp
```

If you already cloned the parent repository, run this command from its root. Run it again after pulling a change that updates either submodule.

```bash
git submodule update --init --recursive
```

When contributing, commit and push changes inside the affected submodule first. Then stage the updated submodule path in the parent repository and commit that version change.

## Run the frontend locally

Use Node.js 22 and npm. From the folder containing this README, run these commands in a terminal.

```sh
cd frontend
npm ci
npm run dev
```

Open [http://localhost:3000/login](http://localhost:3000/login). If Next.js selects a different port, use the address printed in the terminal. To edit the frontend in VS Code, run `code .` from the same `frontend` folder in a second terminal.

**Local development uses the live EC2 backend by default.** You can run the UI without installing the backend services. Sign-ins, uploads, and messages will use the live deployment.

To use locally running services instead, change the two exports in [AppContext.tsx](./frontend/src/context/AppContext.tsx) before starting the frontend.

```ts
export const user_service = "http://localhost:5000";
export const chat_service = "http://localhost:5002";
```

The Socket.IO client also uses `chat_service`. Restore the EC2 addresses before building a release for the live app.

## Find the frontend code

The frontend uses Next.js App Router, React, TypeScript, and Tailwind CSS. Start with [the root layout](./frontend/src/app/layout.tsx) to see how the application and socket providers wrap each page.

| What you want to change | Source |
| --- | --- |
| Initial redirect to `/chat` | [Home page](./frontend/src/app/page.tsx) |
| Email sign-in and code verification | [Login page](./frontend/src/app/login/page.tsx) and [verification form](./frontend/src/components/VerifyOtp.tsx) |
| Conversations, sending messages, and typing events | [Chat page](./frontend/src/app/chat/page.tsx) |
| User search and conversation list | [Chat sidebar](./frontend/src/components/ChatSidebar.tsx) |
| Message display and attachments | [Message list](./frontend/src/components/ChatMessages.tsx) and [message input](./frontend/src/components/MessageInput.tsx) |
| Profile settings | [Profile page](./frontend/src/app/profile/page.tsx) |
| API addresses, session, users, and chats | [Application context](./frontend/src/context/AppContext.tsx) |
| Real-time connection and online users | [Socket context](./frontend/src/context/SocketContext.tsx) |
| Site-wide styles | [Global CSS](./frontend/src/app/globals.css) |

## How the services work together

| Service | Port | Responsibility |
| --- | --- | --- |
| [Frontend](./frontend/) | 3000 | Displays the UI and connects to the user and chat services from the browser. |
| [User](./backend/user/src/) | 5000 | Handles sign-in, verifies codes, issues JWTs, and manages profiles in MongoDB. |
| [Mail](./backend/mail/src/) | 5001 | Reads the `send-otp` queue from RabbitMQ and emails sign-in codes. |
| [Chat](./backend/chat/src/) | 5002 | Stores conversations in MongoDB, handles image uploads through Cloudinary, and delivers live updates over Socket.IO. |

When a user requests a code, the user service stores it in Redis and queues an email through RabbitMQ. After verification, the browser uses the session token to load chats and the user list. The browser connects directly to the chat service for live updates.

## Run all three backend services locally

Use Node.js 22, npm, and PowerShell. Start each terminal in the folder containing this README. The frontend can run independently against EC2, so follow the [frontend setup](#run-the-frontend-locally) to point it at your local services before testing.

### 1. Start MongoDB, Redis, and RabbitMQ

Reuse existing instances if available. For example, if `docker ps` shows RabbitMQ on port 5672, skip the RabbitMQ command and use that broker's credentials in both the user and mail services.

For a fresh local setup with Docker running, use the following commands. These containers bind to the local machine only. The example RabbitMQ password is for local development only.

```powershell
docker run -d --name chatapp-mongo -p 127.0.0.1:27017:27017 -v chatapp-mongo-data:/data/db mongo:7
docker run -d --name chatapp-redis -p 127.0.0.1:6379:6379 redis:7
docker run -d --name chatapp-rabbit -p 127.0.0.1:5672:5672 -e RABBITMQ_DEFAULT_USER=chatapp -e RABBITMQ_DEFAULT_PASS=local_chatapp_only rabbitmq:4
docker logs chatapp-rabbit
```

Wait for RabbitMQ to report that startup is complete. On later runs, restart these containers with `docker start chatapp-mongo chatapp-redis chatapp-rabbit`. If RabbitMQ starts after the Node services, restart the mail and user processes so they reconnect.

### 2. Configure each service

Copy each template to a file named `.env` in the same folder. This PowerShell loop preserves existing files. If you already have a configuration, compare it with the template before starting the service.

```powershell
foreach ($service in 'user', 'mail', 'chat') {
    $file = "backend/$service/.env"
    if (-not (Test-Path $file)) {
        Copy-Item "backend/$service/.env.example" $file
    }
}
```

Keep the variable names and capitalization exactly as shown. Store real credentials only in the ignored `.env` files. Generate **one** local signing secret using the following command and paste the same output into both user and chat as `JWT_SECRET`.

```powershell
node -e "console.log(require('node:crypto').randomBytes(32).toString('hex'))"
```

#### User service · [backend/user/.env.example](./backend/user/.env.example)

| Variable | Local value or purpose |
| --- | --- |
| `PORT` | `5000` |
| `MONGO_URI` | `mongodb://127.0.0.1:27017` for accounts. Both services select the database `Chatappmicroserviceapp` in code. |
| `REDIS_URL` | `redis://127.0.0.1:6379` for verification codes and request limits. |
| `JWT_SECRET` | Shared signing secret generated above. |
| `Rabbitmq_Host` | `127.0.0.1`. Supply the hostname only. The client uses AMQP port 5672. |
| `Rabbitmq_Username` | `chatapp` for the example container. |
| `Rabbitmq_Password` | `local_chatapp_only` for the example container. |

#### Mail service · [backend/mail/.env.example](./backend/mail/.env.example)

| Variable | Local value or purpose |
| --- | --- |
| `PORT` | `5001` |
| `Rabbitmq_Host` | `127.0.0.1`. Use the same broker as the user service. |
| `Rabbitmq_Username` | `chatapp` for the example container. |
| `Rabbitmq_Password` | `local_chatapp_only` for the example container. |
| `USER` | Gmail address that sends verification codes. |
| `PASSWORD` | Gmail app password for the sender. The mail consumer connects to `smtp.gmail.com` on port 465. |

If your shell already sets `USER`, dotenv can keep the operating system username. In that case, start the compiled mail service from `backend/mail` with `node -r dotenv/config dist/index.js dotenv_config_override=true` to give the mail file's settings priority.

#### Chat service · [backend/chat/.env.example](./backend/chat/.env.example)

| Variable | Local value or purpose |
| --- | --- |
| `PORT` | `5002` for HTTP and Socket.IO. |
| `MONGO_URI` | `mongodb://127.0.0.1:27017` for conversations and messages. |
| `JWT_SECRET` | Must match the user service so chat can verify its tokens. |
| `USER_SERVICE` | `http://127.0.0.1:5000` without a trailing slash. The chat service appends the API path. |
| `Cloud_Name` | Cloudinary cloud name for image uploads. |
| `Api_Key` | Cloudinary API key. |
| `Api_Secret` | Cloudinary API secret. |

Email sign-in requires working Gmail credentials. You can test text chat without Cloudinary credentials, but image uploads require all three Cloudinary settings.

### 3. Install dependencies and build

Each service has its own lockfile. The build scripts call `tsc`, so this loop supplies TypeScript 5.9.3 through npm without requiring a global installation.

```powershell
foreach ($service in 'mail', 'user', 'chat') {
    Push-Location "backend/$service"
    try {
        npm ci
        if ($LASTEXITCODE -ne 0) { throw "Install failed for $service" }
        npm exec --yes --package=typescript@5.9.3 -- npm run build
        if ($LASTEXITCODE -ne 0) { throw "Build failed for $service" }
    } finally {
        Pop-Location
    }
}
```

### 4. Start the services and verify the connections

Run each row in a separate PowerShell terminal. Leave each process running. Start mail first so it can receive verification requests.

| Terminal | Command | What to check |
| --- | --- | --- |
| 1 · Mail | `Set-Location backend/mail; npm start` | The consumer is listening for OTP emails. |
| 2 · User | `Set-Location backend/user; npm start` | MongoDB, Redis, and RabbitMQ connect successfully. |
| 3 · Chat | `Set-Location backend/chat; npm start` | MongoDB connects and the server listens on port 5002. |
| 4 · Frontend | `Set-Location frontend; npm run dev` | The frontend dependencies are installed and both service addresses point to localhost. |

Open [local login](http://localhost:3000/login) and request a code. If the email does not arrive, check both the user and mail logs. The user service can report success even when the queue is disconnected.

For a quick API check, run these commands without a login token. Both protected routes should return **HTTP 401**. A connection error means the service is unreachable.

```powershell
curl.exe -i http://127.0.0.1:5000/api/v1/me
curl.exe -i http://127.0.0.1:5002/api/v1/chat/all
```

Stop each process with Ctrl+C. After editing TypeScript, repeat the build step before restarting. Changes to `.env` only require restarting the affected service.

## EC2 frontend deployment

The deployed frontend uses a static Next.js export. PM2 runs [serve-static.cjs](./frontend/serve-static.cjs) on port 3000, so EC2 does not need to compile the frontend. The backend services still handle authentication, messages, and uploads.

To rebuild the deployment archive locally, start in the folder containing this README and run the following in PowerShell after installing the frontend dependencies.

```powershell
Set-Location frontend
$env:STATIC_EXPORT = "1"
npm run build
if ($LASTEXITCODE -ne 0) { throw "Frontend build failed" }
Remove-Item Env:STATIC_EXPORT
tar -czf ../frontend-static.tgz out serve-static.cjs
Set-Location ..
```

The [deployment script](./deploy-frontend.ps1) targets the current EC2 instance and replaces the PM2 frontend process. Only a maintainer with SSH access should run it. Keep the private key out of source control and deployment archives.

To check the running frontend over SSH, use `pm2 describe frontend` and `curl -I http://127.0.0.1:3000/login`. To restart the deployed static server, use `pm2 restart frontend`. Running `npm start` launches a different server that expects a standard Next.js production build.
