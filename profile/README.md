# Scribo

Scribo is a blogging platform. People write posts, follow each other, talk in the comments and send messages, all in one place. Anyone can read without an account.

It started in 2024 as a small blog and has been growing since. New versions are announced in the [dev blog](https://scribo.pp.ua/users/Dev), which runs on Scribo too.

**Try it: [scribo.pp.ua](https://scribo.pp.ua)**

<a href="https://scribo.pp.ua/users/Dev">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/scribo-blog-org/.github/HEAD/profile/images/profile-dark.png">
    <img src="https://raw.githubusercontent.com/scribo-blog-org/.github/HEAD/profile/images/profile-light.png" alt="A Scribo profile with posts" width="100%">
  </picture>
</a>

## What's inside

**Posts.** The editor handles formatted text, hashtags, mentions and link previews. Images and videos go into a carousel that opens full screen.

**Comments.** Readers can reply to each other, like comments and mention people by name.

**Messages.** There are private chats and groups. Groups have their own photo, roles and invite links. You can react to messages, edit them and see who has read them.

**Search.** One search covers posts, people and hashtags.

**Notifications.** You hear about new followers, likes, replies and mentions, with push notifications if you turn them on.

**Accounts.** Sign up with email or Google. Settings show every active session, so you can sign out of a device you no longer use.

**Admin panel.** Admins get a dashboard, user management, support requests, logs and backups.

## API and design system

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://scribo.pp.ua/api-docs">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/scribo-blog-org/.github/HEAD/profile/images/api-dark.png">
          <img src="https://raw.githubusercontent.com/scribo-blog-org/.github/HEAD/profile/images/api-light.png" alt="Scribo API documentation" width="100%">
        </picture>
      </a>
      <br><br>
      <b><a href="https://scribo.pp.ua/api-docs">API docs</a></b>
      <br>
      Every endpoint the site uses, with its parameters. You can send requests right from the page.
      <br><br>
    </td>
    <td width="50%" valign="top">
      <a href="https://scribo.pp.ua/design-system">
        <picture>
          <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/scribo-blog-org/.github/HEAD/profile/images/design-dark.png">
          <img src="https://raw.githubusercontent.com/scribo-blog-org/.github/HEAD/profile/images/design-light.png" alt="Scribo design system" width="100%">
        </picture>
      </a>
      <br><br>
      <b><a href="https://scribo.pp.ua/design-system">Design system</a></b>
      <br>
      Colors, type, spacing and components in light and dark themes, rendered from the site's own code.
      <br><br>
    </td>
  </tr>
</table>

## Repositories

| Repository | What it does | Built with |
| --- | --- | --- |
| [frontend](https://github.com/scribo-blog-org/frontend) | The website: feed, editor, profiles, messages, admin panel | Next.js, React, TypeScript, SCSS |
| [backend](https://github.com/scribo-blog-org/backend) | The API: accounts, posts, comments, chats, search | NestJS, MongoDB, Redis |
| [socket](https://github.com/scribo-blog-org/socket) | Delivers new messages, typing and online status | Node.js, WebSocket, Redis |
| [infra](https://github.com/scribo-blog-org/infra) | Server setup, deployment and the [status page](https://scribo.pp.ua/status) | Docker Compose, nginx, GitHub Actions |

Each repository has its own README with setup steps and details.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/scribo-blog-org/frontend/issues) or write to [support](https://scribo.pp.ua/support). You don't need an account for support.
