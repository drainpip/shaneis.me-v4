---
layout: ../layouts/PostLayout.astro
title: 'Say No to AI'
description: "Everyone seems to have a lot of thoughts about AI, I guess, so do I... It took me nearly a year to write this, not because it needed to be some sort of opus, but because I needed to get high on AI to understand it."
date: '2026-09-14'
tags: ['thoughts']
---

I was a child in the 80's, so that meant I was subjected to the D.A.R.E. program at school multiple times per year. Like most things started by the police, it was ineffective and in many ways counter-productive. I bring it up because I have a memory burned into my brain: during one of those assemblies where the cop and teenagers giving the talk opened things up for questions, one of the kids in my grade had this line of questioning:

"Have you ever tried drugs?"

"No, absolutely not. Always say no!"

"Then how do you know it's bad?"

This legitimately gave them a moment's pause before they remembered their script and tried to stick the landing. I don't at all remember what they said, but I do remember that kid regularly took drugs in the years after.

Toward the end of last year, I was especially curmudgeonly about using the current crop of AI tooling. "They don't *know* anything, it's all just statistical next word guessing... the companies building it suck... the more you know about a subject, they more wrong they are...blah, blah, blah..." I had zero interest in it, and was mostly antagonistic - always say no!

Then one day my company said, in what I imagine is a conspiratorial tone over Slack, "Hey, you wanna try some Claude?"

### Let's get high

As a manager of people that write software, at the beginning of 2026 I didn't feel like I needed AI stuff. At my company I was told gently that "it was noticed" I didn't have any usage within our organization. We don't have audits, or mandates, or credit burn leaderboards, but they were wondering why. I only had the grumpy curmudgeon answers, and I never like when I have those as a sole argument against something. I hadn't coded much in the recent years - simply had too much to do, but I promised that I'd give Claude Code a try and see what I thought.

I installed it, and went into some old code I'd written years before that was fairly obscure and took re-reading a few times to understand.

```
> Could you transition this code from Ramda into lodash for me?
```

About ten seconds later it was finished, working just as it had before. My eyebrow raised up. This, honestly, would have taken me at least a day to read all the Ramda documentation and understand what was going on and find the equivalent in lodash. That's... interesting.

```
> Could you improve the function's O-notation? This has always bothered me.
```

About ten seconds later, it was finished. Going from five loops down to one. OK, what else can it do? Replace Babel with modern tooling? Done. Update dozens of dependency major versions that we've been delaying due to complexity? Done. Convert thousands of files to TypeScript? Done.

OK, OK, I get it. In between meetings I was prompting, pushing things forward. Adding features I've wanted to add. Doing the refactoring that would take a human weeks in hours. Learned how to use it more, shared what I learned with others, we created company-specific skills repo, we created an automated factory to help close bugs and vulnerabilities.

All the things I hate about programming were gone, all that was left was the thinking. I accidentally did more than double the next IC's workload while still being a manager of multiple teams over six months. Granted the work I was doing was almost entirely refactoring, but it was all work that needed to be done to unlock future improvements. This was work that no one else had to do. This is efficiency porn, it's all the things that were promised.

I expanded into planning and architecture, here it needed much more hand-holding however impressive the results are. I wrote epics worth of plans down in Jira - everything with well-reasoned Gherkin-format acceptance criteria. I started using the desktop app, and scheduled a daily check on 1:1 notes to remind me what the last two weeks discussed so I didn't miss any action items. I created skills to look at all evidence during performance reviews, Jira, Confluence, Slack, GitHub, all the stuff that would take me hours to do and I'd still miss something and report out everything with links so I show the work in the review itself.

And honestly, it wasn't that much money all things considered. I mean, it was about $5,000 over six months, but in my opinion that's cheap for corporate expenditures given all that I did (almost 200 PRs). I was definitely careful with tokens and didn't do anything stupid, keeping an eye on things and never letting it go wild, but I didn't think about it much after the first couple months.

What was the other shoe that was about to drop here? Was my skillset atrophying, more than it had over five years of pure management? We had more code to review as a team, that seemed to be the new bottleneck, that's OK in my opinion. So what's the catch? Where do we crash out and tell our story in front of the support group?

### It wouldn't be so bad if they weren't so dead set on being evil

I think talking about the benefits of AI tooling require you to fill out the picture more clearly. I don't want to pretend to be an expert in AI in general, or LLMs specifically, but I've been around a while and know what happens when money does the stuff it's doing today. We have a new technology that no one fully understands, we throw all the money at it only to find out it doesn't have the market capitalization of the entire world, burn it down and then figure out what it can really do. This time, though, it comes with so little regulation and no enforcement of what little regulation exists that it might really break something.

At least we can make stupid images no one likes.

The startups have made the tech giants scamble and bend the rules that were barely holding them back. Sometimes with the explicit goal of "replacing workers" in some way. This is par for the course for tech, our whole thing is paying to make people more efficient while paying them the same their parents were paid thirty years ago. Why does this feel different? Because now they're coming after the people that built the revolution we're taking full advantage of.

LLMs need mountains of text to do what they do. The only play, we're told, that holds the keys to the training wheels is the massive public square that was cobbled together by goodwill and then greed over the course of forty years or so. They took full advantage of the free public internet and stole it all, they even stole things that weren't public, and kept right on stealing until they couldn't find anything else to steal. All of the collective works of human kind, downloaded into a database to make statistical models spit out affirmations and tell us we were right to correct them. The last sliver of goodwill on the internet is now gone, and potentially forever.

The people selling these tools are unashamedly saying we will no longer need people when they're done beating China to the finish line. What does that mean exactly? No one knows, but no one likes thinking about it. I'm sure capitalism will figure it all out, helped by the octogenarians that run the world's governments to fully understand the regulations the lawyers tell them to sign. In spite of all their effort, no one has figured out how to make any money at this, in fact it might turn out to be tremendously expensive to replace a human - who knew. At least I can smile at all the VC money being burned to ash.

It wouldn't be evil corporations without environmental impacts, and they have these in spades. So much so it's gone mainstream to hate on datacenters, even though the average person doesn't understand why except for something, something electricity prices, something, something water bills.

And RAM prices are what now?

### Ideas are cheap

Corporate leaders are looking to get rid of their expensive engineers, designers, anyone they can

Shoestring demos are "almost completed products ready for purchase"

All the things that make for good software engineers yesterday are the same today

### Windows are a-shiftin'

So these things ARE actually useful in specific places, what now?

Realistic crystal ball

Is this really intelligence?

I'll be happy to be tomorrow's COBOL expert

I actually tried to write this post BEFORE I used any of the tools, and my ideas around it changed significantly
it's always a few years away

Still a technologist, maybe not so much an optimist any more

I've been writing this one post off and on for almost a year. Part of the reason it's taking so long is because the landscape changes nearly daily, the other part is my mind keeps changing. 

Yes there are obvious benefits for very important use-cases, eg. programming. I do think there are dangers here, I have no idea how we're going to teach people how to write software any more, but I'm confident that we're going to figure that out. Learn by doing will still be a think, we'll just be doing a different thing.