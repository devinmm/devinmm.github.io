---
title: "Upgrading a system our engineers use every day"
date: 2027-01-05T08:00:00-06:00
draft: false
tags: ["Project Management", "Infrastructure", "IT Management", "Budgeting"]
categories: ["professional development"]
summary: "I ran an upgrade and migration at work that came in on time and on budget. This is how it went, as well as what I'd do differently next time."
ShowToc: false
---

In [my first post](/posts/one-person-to-ten/) I mentioned a project to modernize the platform our engineers use to manage their design files. I ran it from the first conversation through to go live, and it came in on time and on budget. Most of the work that kept it there happened before anyone touched a server. This is how it went, as well as what I'd do differently next time.

## Why we did it

The version of the software we were running was getting close to the end of its support, so an upgrade was coming either way. The server hardware it ran on was due to be replaced as well.

That made it an upgrade and a migration in one project, moving to a new server and a newer version of the software.

## Working out what we needed

I started by researching the software to see what server specifications were recommended. Those are a good starting point, but they are written for everyone who runs the software, so I also looked at our own memory and storage usage trends. That let me plan for growth as well as what we needed that day.

I did this before I asked anyone for a price. If the specification changes after the quotes come in, you end up doing the quotes again.

## Quotes first, then approval

There were two costs to pin down, the hardware and the work. I worked with our purchasing department to get quotes on servers, then went to an outside firm that specializes in the software for quotes on the upgrade and the migration.

With both of those in hand, I went to the people who hold the budget for approval. This was one of the two hardest parts of the project. Getting money for infrastructure isn't easy at most companies, and this one took some work. What got it approved was showing how critical the software is to the business, as well as how much it would affect people's ability to work if something were to happen once the hardware and software are out of support.

## Planning around the engineers

The last piece before the work started was the timeline, and I put that together with our engineering group. We went through how their work would be impacted during the migration as well as when it would happen. This was the other hard part.

The engineers had ongoing projects that couldn't have a server outage, so the migration had to fit around them. Even with a timeline we had all worked on, we needed to reschedule the vendor at the last moment. The project still finished on time.

## After go live

Once the new system was running, I went back to the engineers to make sure it met their needs and everything was working well. IT can see that a server is up, but the people using it are the ones who can tell you if something isn't right.

## What I'd do differently

I would have ordered more RAM when we built the server. I planned for the platform to grow, but a new server rarely stays dedicated to one job. Next time I'd leave more room for whatever else ends up running on it, since that is easier to do while you are still placing the order.

## If you have one of these coming up

1. Size it from your own usage trends as well as the recommended specifications, then add room for what you haven't planned yet.
2. Get quotes for the hardware and the work before you ask for the budget, and show what an outage would mean for people's work.
3. Set the timeline with the people whose work will be interrupted, and be ready for it to move.
4. Go back to them after go live, even if nobody has complained.

If you have run a project like this, I'd like to hear what helped you keep it on budget. You can reach me at [devin@mulrooney.me](mailto:devin@mulrooney.me).
