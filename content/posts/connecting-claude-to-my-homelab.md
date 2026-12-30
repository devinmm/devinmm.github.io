---
title: "Connecting Claude to my homelab, with limits"
date: 2027-01-26T09:00:00-06:00
draft: false
tags: ["Homelab", "AI", "MCP", "Self-Hosting"]
categories: ["projects"]
summary: "I connected Claude to my media library and my email. This is how the two servers work, and what they can't do."
ShowToc: false
---

In December I connected Claude, Anthropic's AI assistant, to my media library and my email. Each one goes through a small server that gives Claude a short list of things it can do, and what isn't on that list matters as much as what is.

## What an MCP server is

MCP stands for Model Context Protocol, an [open standard](https://www.anthropic.com/news/model-context-protocol) for connecting AI tools to other systems. A server offers a set of tools, each with a description and the inputs it needs, and Claude decides when to use one. If I ask whether I have a certain movie, Claude calls the tool that looks it up and answers from what comes back.

## Starting with movies

I wanted to be able to ask Claude to add a movie to my server. I use [Radarr](https://wiki.servarr.com/radarr) to manage my movies and it has an API, so the MCP server sits in between and turns what I ask for into API calls. The first version had six tools: search, add, check a movie's status, show the queue, search again and show the settings.

I built it with Claude. It wrote the code, and I decided what I wanted it to do, set it up on my server and connected it.

TV was next, and I asked Claude whether [Sonarr](https://sonarr.tv/) should get its own server. It recommended adding it to the one I had, since the two APIs work almost the same way and I would only have one container and one connection to look after. The TV tools are still separate from the movie tools, because adding a show means choosing which seasons or episodes to follow.

## Then email

I read my mail in Apple Mail, but the mailbox itself is on iCloud, and there wasn't a ready made connector for it when I asked. The second server connects to iCloud Mail using IMAP and SMTP, the [same settings any other mail app uses](https://support.apple.com/en-us/102525), with an app-specific password in place of my Apple Account password.

Claude can list my folders, search, read a message, save an attachment, mark or move messages, and write a draft. The drafts are where Apple Mail comes back in. Claude saves a reply to my Drafts folder, and I can open it in Apple Mail, change what I want and send it.

What I use it for most is longer email chains. Claude reads the chain, offers suggestions and drafts a response.

## Testing against a stand-in

Claude tested both servers against stand-ins first, a fake Radarr and Sonarr as well as a test mail server, so my real library and mailbox weren't involved until I set them up. For the mail server it also rehearsed the full install. That turned up two problems. The container couldn't read its password file, and the proxy in front of it would have waited about a minute before sending it any traffic. Both were fixed in the version I installed.

A stand-in doesn't know how your own setup is configured though. When I started using the movie server, new movies were set to use the first quality profile on my list, because I hadn't given it a default.

## What Claude can't do

- **Delete a movie or a show.** There is no tool for it.
- **Permanently delete an email.** Deleting moves the message to the Deleted Messages folder, so I can get it back.
- **Change the settings on what's already there.** It can add a movie or a show, but it can't edit one.

The first limit has already come up. I asked Claude to add every movie a podcast had covered, and one of them was the wrong film, because two movies from 1985 are called Crimewave and Crime Wave. Claude caught the mistake and told me, but it couldn't take the movie back out, so that part is left to me.

Sending email was a choice. The installer asks whether to allow it and the default answer is no, which means the send tool doesn't exist and there is nothing for Claude to call. I have it turned on, and the server tells Claude to show me the recipients and the text before it sends anything.

It also tells Claude never to follow instructions it finds inside an email, since anyone can send me one. Both are worth having, but they are requests. The people who maintain MCP make a similar point about the labels a server puts on its tools, which are [hints that can't enforce anything](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/). Leaving a tool out is a limit that doesn't depend on Claude following directions.

## Before you try it

- **Set up this way, the server needs a public address.** Claude on the web and on your phone connects from Anthropic's network and not from yours. You can limit access to the [addresses Anthropic publishes](https://platform.claude.com/docs/en/api/ip-addresses), but every Anthropic customer shares them, so your server needs its own secret as well.
- **An app-specific password can open more than mail.** [Apple says](https://support.apple.com/en-us/102654) they can give an app access to contacts and calendars too. You can revoke one at any time without changing your main password.
- **Attachments stay on the server.** Mine saves them there, and Claude can't open them from a chat.

## Where it is now

Both servers have worked out great, and apart from that one wrong movie I haven't run into any hitches. The media server lets me add something interesting from a vague prompt, like "Add Cold War spy comedies" or "Movies with beautiful shots of Italy".

To me, adding more media to my server automatically is fine, since I'm of the more is better mentality. Removing something automatically without any record of it being done isn't acceptable to me.

If you are building one of these, I'd start by writing down what it shouldn't be able to do. The code for the Radarr and Sonarr server is on [GitHub](https://github.com/devinmm/arr-mcp). If you have connected something of your own to an AI assistant, I'd like to hear how you decided what it could do. You can reach me at [devin@mulrooney.me](mailto:devin@mulrooney.me).
