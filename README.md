# email-system

Imagine you run a small business. You have a private inbox for your own correspondence, and you share a customer enquiries inbox with a colleague. You want to open both in one browser window, sign in once and reply to each customer from the address they used to reach you.

This project proposes a **self-hosted webmail client** for that situation. Webmail means you read and send email through a website. The client is the application you interact with. Self-hosted means you or your organisation operate the application on computers you manage. The proposed design uses a small computer on your private network and a rented computer in a data centre.

**Project status** — The repository contains a draft functional specification and a reference architecture for review. The first describes what people should be able to do. The second explains how the computers and software could work together. The deployment examples need to be adapted and tested before use.

## How email reaches your inbox

An email address such as `sales@example.com` has two parts. The part after the @ sign is the domain, which identifies where mail for that address should go. The part before it identifies a recipient within that domain.

When a customer sends a message, their email service looks up which mail server accepts messages for `example.com`. A mail server is a computer running software that handles email. The receiving server applies the organisation's delivery rules to decide where to store the message.

A **mailbox** is the collection of messages and folders you can access. The Inbox is one folder in that collection. Several addresses can deliver to the same mailbox. For example, a business might direct both `sales@example.com` and `orders@example.com` to a shared mailbox called Customer Enquiries.

The proposed webmail application connects to an existing mail service to show you those messages. Incoming mail can continue to arrive while your browser is closed.

## What happens when you sign in

Imagine Alex and Sam both work in Customer Enquiries. Each person has a separate login. Alex can open a personal mailbox and Customer Enquiries. Sam can open the shared mailbox and Sam's own personal mailbox.

The application checks two things. **Authentication** establishes who signed in. **Authorisation** determines what that person may do. For example, Sam might have permission to read customer messages but need a separate grant to send as `sales@example.com`.

The server checks these permissions whenever someone requests a message, searches a folder, downloads an attachment or sends a reply. This matters because someone can ask the server for a message directly, even if the website hides the link. If Sam tries to open a private message belonging to Alex, the server must refuse the request.

The proposed design keeps each person's drafts private by default. When someone sends a reply from the shared mailbox, colleagues with access to its Sent folder can see the reply. The application records which individual sent it so the team can trace actions taken under a shared address.

## Why the reply address matters

A **catch-all mailbox** receives messages addressed to names that have no individual delivery rule. Suppose a customer writes to `spring-offer@example.com` and the business has never set up that address. A catch-all rule could deliver the message to Customer Enquiries.

When Alex clicks Reply, the customer may expect to see `spring-offer@example.com` in the From field. The application needs to answer two questions before offering that address.

1. **Which address actually received the message?** The sender supplies the visible To line and can put a different address there. The receiving mail service needs to preserve trustworthy delivery information that the application can check.
2. **May Alex send from that address?** The organisation must explicitly permit this use. For example, it might reserve `payroll@example.com` for the payroll team even if a message addressed there reaches the catch-all mailbox.

If the application cannot establish the original address or verify permission, it must block that choice. Alex can choose another authorised address when the policy allows it. The team still needs to confirm how the existing mail service records original recipients before enabling this feature.

## How the application reads and sends mail

Two parts of the application work together. The **browser interface**, built with Vue.js, displays folders, messages and the reply editor. The **backend**, built with ASP.NET Core on .NET, runs on a computer controlled by the operator. It checks permissions and communicates with the mail service.

- **Reading mail** — The backend connects to Dovecot, the software that provides access to stored mail. It uses Internet Message Access Protocol (IMAP), a set of rules for listing folders, fetching messages and updating flags such as read or unread.
- **Sending mail** — The backend submits the message to Postfix using Simple Mail Transfer Protocol (SMTP), the set of rules mail systems use to transfer messages. Postfix takes responsibility for forwarding accepted messages. Acceptance by Postfix does not guarantee that the recipient has received the message.
- **Keeping a Sent copy** — Saving a copy in the Sent folder is a separate operation. If Postfix accepts the message but saving the copy fails, the application must report the filing problem. Sending the message again could give the recipient a duplicate.

## How a browser reaches the application

The proposed setup lets people use webmail away from home without opening a public connection directly into the home network.

1. **The browser connects to Cloudflare.** The user visits the webmail address using HTTPS, which encrypts the connection. Cloudflare receives the request, filters suspicious traffic and forwards it over a separate encrypted connection.
2. **A rented server forwards the request.** A virtual private server (VPS) is a rented computing environment with its own operating system. It runs Nginx as a reverse proxy, a service that receives web requests on behalf of another computer. Nginx checks that the connection comes from the approved Cloudflare configuration before forwarding it.
3. **A private tunnel connects the two computers.** A Raspberry Pi on the private network starts a connection to the VPS using WireGuard. WireGuard creates an encrypted tunnel between the computers. The VPS uses that tunnel to reach the web application. Starting the connection from inside the network avoids opening an incoming port on the home router.
4. **The application responds.** The Pi runs the application in a Docker container, an isolated environment with restricted access to the host computer. The backend checks the request, retrieves any authorised mail and returns the result through the same route.

Cloudflare and the VPS each process the web request in readable form before forwarding it. The operator needs to trust both services with that information. The route described here carries browser traffic. Mail servers delivering incoming email use the separate mail delivery route described above.

## How the application protects your account and messages

After you sign in, the browser needs a way to identify you on each request. The application gives it a **session cookie**, a small value that refers to a login session stored on the server. The server can end that session when you sign out or when access is revoked.

If the organisation uses an external sign-in service, OpenID Connect lets the application verify your identity. OAuth 2.0 provides a way to grant limited access to services. The proposed backend keeps the resulting tokens, which are digital credentials, on the server so browser scripts cannot read them.

Email itself can contain dangerous material. A message might include a picture that tells the sender when you opened it, a fake sign-in form or a harmful attachment. The proposed application blocks automatic loading of external images, prevents message content from running scripts and checks attachments before allowing access.

## Where to start

Both baselines are under review.

- [Functional specification](docs/web-mail-client-functional-specification.md) covers mailbox permissions, sender identities, accessibility, acceptance tests and open product decisions.
- [Infrastructure and security architecture](docs/architecture.md) describes trust boundaries, network flows, deployment templates and verification checks.

## Project standards

Use lowercase kebab-case for Markdown filenames, with exceptions for tool-required names such as README.md and AGENTS.md.

- [Markdown filename standard](docs/standards/markdown-file-naming.md)
- [Contributor and agent instructions](AGENTS.md)

Register each new coding or documentation standard here so contributors and agents can find it.
