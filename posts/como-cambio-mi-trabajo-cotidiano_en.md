# How my day-to-day work has changed since LLMs came into existence

Today I am going to try to talk about how I feel about the impact that the development of LLMs has had on my daily work, and perhaps hint at a few lines of analysis. I'll organize the text a bit between things I stopped doing and things I can no longer avoid doing.

In general, on this website I try not to rely on LLMs to write; in this case I'm going to be strict about it, though if you are reading this post in English, it is a translation.

The first thing was **stopping writing code**, like almost everyone else. Initially I started asking it to write methods or functions, or using autocomplete; later that turned into entire classes/files, and finally into modules of great size and complexity.

I liked this because I always felt that my strength was designing systems. However, nowadays it is hard to ignore a model's capabilities for that, and I have a point of friction there.

So far, in my story, I(we) lost two things: **algorithms** and **system design**, at least on some level.

This obviously leads to a "flattening" or "compression" of our responsibilities. Positions like *Forward Deployed Engineer* speak to that: someone who has so much speed coding thanks to AI that they can also take charge of the relationship with the end user and deploying the product.

I like both of these things: I like understanding who I'm building for and understanding where what I build lives. I also like human relationships and low-level problems. **Debugging, for me, became debugging infrastructure**: servers asking for credentials, misconfigured IPs, confusion between public IP and private IP, bad port mapping, etc.

Personally, I feel it does me good to get into those little problems, and that the emotional reward when something that wasn't working starts working again is bigger because we're dealing with larger systems.

I had been avoiding working on **frontend**. I don't like design much and I don't think I'm very good at it, but with things as they are it's unavoidable to get a bit involved, and I don't like not having enough background to judge my coding assistant's decisions. The good thing is that in recent years frontend contexts have narrowed down to web interfaces, and that shrinks the problem a bit. The bad thing is that in this area coding assistants are still very obvious, and all websites look the same.

Regarding the user interaction layer, I like to think that in the future protocols like MCP or A2A will grow and end up functioning as the interface between the backend and the end user.

Another thing I'm finding pleasure in is **QA** work, which used to feel terrible to me. Spending a little while testing flows, finding bugs, thinking about how to report them, or looking at code is something I'm enjoying. I also see that QA engineers have great opportunities; I wish I hadn't underestimated the area for so long and had more solid principles today.

Anyway, with a bit of a year-end tone: over these past years my day-to-day work has been transforming a lot. Some things I miss a lot, like algorithmic problems; many portions of my day have become somewhat monotonous (*"Claude, do this; Gemini, do that"*), and I struggle to have clear expectations about the results. But with other things I am very happy: I like being close to the client and to the infrastructure, and, finally, I like thoroughly testing everything I send to production.

Have a good 2027.
