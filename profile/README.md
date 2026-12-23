# Scribo
 
Scribo is a blogging platform. You can write posts, comment on them, follow other people and message them directly or in groups.
 
**[Open Scribo](https://scribo.pp.ua)** · [API docs](https://scribo.pp.ua/api-docs) · [Service status](https://scribo.pp.ua/status)
 
[![Scribo](https://raw.githubusercontent.com/scribo-blog-org/frontend/master/public/og.png)](https://scribo.pp.ua)
 
## Repositories
 
| Repository | What's inside | Built with |
| --- | --- | --- |
| [frontend](https://github.com/scribo-blog-org/frontend) | The website, including the editor, messages and admin panel | Next.js, React, SCSS |
| [backend](https://github.com/scribo-blog-org/backend) | The HTTP API and all stored data | NestJS, MongoDB, Redis |
| [socket](https://github.com/scribo-blog-org/socket) | Live chat updates, typing and online status | Node.js, ws, Redis |
| [infra](https://github.com/scribo-blog-org/infra) | Server setup and deployment | Docker Compose, nginx |
 
## How it fits together
 
```mermaid
flowchart LR
    browser[Browser] --> nginx
    nginx --> frontend
    nginx -->|/api| backend
    nginx -->|/ws| socket
    backend --> mongo[(MongoDB)]
    backend --> redis[(Redis)]
    redis --> socket
    socket --> mongo
```
 
Messages are sent through the API and saved in MongoDB. The backend then tells the socket service about them through Redis, and the socket service updates everyone in the chat.
 
## Contact
 
Found a bug? [Open an issue](https://github.com/scribo-blog-org/frontend/issues). For anything else, write to [scribo.blog.dev@gmail.com](mailto:scribo.blog.dev@gmail.com).
 
Built by [@MaksimKosyanchuk](https://github.com/MaksimKosyanchuk).
 
