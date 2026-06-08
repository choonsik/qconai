# Decision Models in Agentic Architectures: From Production to Agent Skills

**Conference**: QCon AI Boston 2026  
**Speaker**: Alex Porchapp (Co-founder & CEO, Drools / Analytics)  
**Transcribed by**: Otter.ai

---

## Transcript

**Speaker 1** `0:00`  
As a community of what it has been through in the last 12 months, and actually even less than 12 months, if you ask me about my agreements about AI and fall asleep, it will be completely different. What is today? Back in the days, long ago, and of course, was using a guy being productive, but it was mostly doing summarization, content writing scripts, texts, configuration files, but I used to be proud. Oh, but AI do not touch my backing code, that is running critical systems for my clients, and that is on me, not AI,

**Speaker 2** `1:00`  
but some magical happened through the holidays. It

**Speaker 1** `1:07`  
was super smart from the labs. New models came out with the downtime. I had the opportunity to explore more technology, and I believe some of you have similar experience, and the models were not that powerful data, but I quickly realized that has the potential to change my work, my day by day, and after 30 years doing software development, beginning of this year, I start coding differently. I do not type anymore. I always interact with my agents in different ways. I'm still learning, and I think we are here to all learn. That's an experience that we, as a community, are exchanging right, figured out all the details of this new world, but one thing to reflect is we are here to bring a little bit of our experiences to the age of faith and throughout the conference, I noticed that majority presentations were connecting what we've been doing the last many, many years in architecture, in storage, many ways, how to bring that domain knowledge that we have to the age of AI and how to make it possible to integrate to the next level, and I think that's part of our mission as technologists, as practitioners in our companies as leaders, is to bring a similar experience for the rest of the company for other functions, because today we are leveraging this power of AI day by day, and we want to work. I think it's part of our mission to bring a similar experience for the rest of the company, because that is how it will impact the bottom line of our business, and that's part of what I'm trying to do here today is sharing a little bit of my experience with 20 years doing decision models in the agent data have been customers and now sharing a little bit of you my experience and I started with this challenge to bring something to the age of AI. Reading this post from Mark, you I'm coming to the conclusion that the biggest challenge for enterprise AI and AI in general, as of now, is that it's too impossible to make sure that everyone gets the same answer to the same question, which is great for the response to the doomers. AI doesn't know the consequences of its output judgment, and ability to challenge AI output is becoming increasingly necessary and valid, which makes domain knowledge more valuable by a second. Am I wrong? I am not the one that would call here the stage Mark Cuban wrong, but I want to highlight two elements. I start with the domain knowledge. I believe that people that are tried in this environment of AI are because of our domain expertise, because you can get the same tools with the same goals, and people give to different people one who has the skills and the domain knowledge, and to someone that do not have that skills and that domain knowledge, you're going to get completely different results. There is one category, domain knowledge alone. You cannot run instances. Think about large enterprise, 1000s of people. When you start making decisions, and decisions that are having high stakes, of course, you cannot leverage an individual domain knowledge or common sense, those are grounded in policies and regulations, and this goes to the second point that Mark texted, the lack of consistency, which I don't need to repeat, but I will. The idea, this is not a bug. This is actually a feature of the models to have different results. We have been dealing with deterministic systems for the last 40 years, and what is different now is that we have the known deterministic behavior that creates a magical experience, but again we cannot run business or critical part of the business rely on dynamic behavior, but I don't think the deterministic aspect alone is dictated. I call this more a symptom. The major problem that I see on this landscape is not the consistency alone, but the lack of accountability. What that means, accountability starts, of course, with the idea to be able to work completely, so consistency, of course, matters. It's the starting point, but not only that. If you're working high stakes decision making process, you need more than just consistency.

**Speaker 1** `6:55`  
Usually, in the regulated industry, very common, you need to explain how you came to that decision, and this goes beyond, oh, that was the prompt, and that was the thing, and then we generate, well, the version of the model was this, and like this is a trace, good, but we need to understand why input A and input B generate the output, C, and usually those themes are grounded in policies and regulation, and last but not least, the ability to do governance, and governance has been overhauled the term usually used by donors that want to teach AI. I'm not here to do that. It's like a pilot, I'm 100% behind the AI page that we're getting through, but there are important aspects, especially on the high stakes decision making process. They need to have version, so you have a point in time that you have a conscious version of that decision making process and ability to review and approve to get this live, because this is critical when you go to regulations of auditors, that's where it starts, and go from there up to the consistency. I'm Alex Porchapp, I'm co-founder and CEO of Athletics. I've been working the last 20 years making policy executable. I've been contributing to Drew's open source project associated with business rules and decisions. Before co-founder Analytics, I worked in IBM or Red Hat leading products on this type of technology proof is is too used by many worldwide in different industries. I would argue that majority of your companies here have some use of rules somewhere there so back to the problem. What is in theory? See, is all this is not new. We've been doing a countable system. Well, actually, all the systems that we have in place have all these properties, all these definitions, but the challenge is how to bring the days to the interfere, but before discussing the architecture behind this, I want to take a moment and also reflect on the people that our day by days involving the data, our in 2026 all of us rely heavily on the AI in our day by day. Again, you start our day, you check your assistant or your chat video, or whatever tool you use to get the best health nutrition, your best workout, and when I listen in my commute, us on the tech field, we start our day, the job continue leverage tech capabilities, we have our agents, we have our diamond broker, but in a traditional other parts of the business, like take an example, someone that works in a bank branch, when they get the job, they still see a screen, they have to type in 400 fields, and do this like 20 years ago, that's the reality of the student today, and if you stop and think, one thing that I find funny, all the automations that we have in place, what happens is all the engagement with clients start in a digital form somehow, and our existing automation in our enterprises will channel that to a group of people that will connect back to you and retype that information to your enterprise system, of course. They know a few knobs how to deal with that to get better outcome, but you hire a person, a human, and what you're getting results is a big thing, because this person has not much to say about the decision that will be made, but to delegate completely to that system, the whole back ends of our database, and this person could be doing a much more efficient human type of work. In the bank branch case, you have prevent fraud, avoid portion, wake mark signals, and much other things, but the point is we shouldn't try, and this is an obvious situation that we can do better with AI, but if we just take the AI to automate the ingest to that form that has 100 fields that is the right technology that does that is robot process file it's able to capture some here type it in and stop we can do much better and that is why AI can enable because AI is able to deal with ambiguity, understand the needs, ask for more questions, collect all the information, and ultimately make the decision itself.

**Speaker 1** `12:53`  
Of course, today we have the limitation that majority I don't have that accountability, and now I will leave you the demos, I'll start one demo here. Get a case that I want to classify, because that's a very common thing in financial institutions that you want to classify basic patterns, uses, wealth, and many other things. It's the customer's A, B, triple A, whatever it is. And I call my AI assistant and ask it to classify a customer. In this case, it's going to be me, I

**Speaker 3** `13:51`  
What is your nationality?

**Speaker 2** `13:53`  
Us

**Speaker 3** `13:56`  
great, and what's your annual income? 100,000 I thanks.

**Speaker 4** `14:03`  
How old are you?

**Speaker 5** `14:05`  
45

**Speaker 4** `14:08`  
Yeah, how long did he go to the gym

**Speaker 6** `14:11`  
every day?

**Speaker 4** `14:14`  
Nice. How many meals do you have per day?

**Speaker 1** `14:17`  
Three meals

**Speaker 4** `14:20`  
based on the data provided, your wristband is triple up. Remember, broccoli is like a superhero for your health.

**Speaker 1** `14:29`  
Okay. Thank you, Kai.

**Speaker 3** `14:32`  
You're welcome. Anything else you need?

**Speaker 1** `14:34`  
Not for now. Thank you. Okay. Of course, it fails loudly and finally that was to make a point. The challenge is, well, AI is confident by definition. You interact the model and you make whatever they wrong confidently. Here again, fail loudly to make the point, but the problem is when it fails silent or in the nuances that is hard to understand, and that's why you need more than, and that's one of the reasons that we still not get these high stakes decisions delegated with AI. Okay, I've been doing this again for 20 years, I know what you think I could, I could avoid the hallucinations I may pass AI to generate code for me, right. And then you skip the problem of under the non-deterministic efforts. Yes, it's much better than delegate to Ada. No question about that. But the deterministic aspects does not mean that it's fully converted. There's no, the, there are more, as I placed in the first slide about accountability. There's more into it. There is a need to review that thing to version that audit and explain. You may say that your Python code will be committed. There isn't going to be a version that is going to be somewhere, but generated code, or any code that doesn't matter if it's generated or not. Code by itself is a mix of different things. There are control flow, infrastructure, and business rules. I'll mix it over time. This is hard to go back to that code if it's written by humans or written by AI to get back to the explanation aspect, and the grounded this in policy, so much better, but it's still not my table. Okay, there's I do not generate this code. What I do is add some rag, get some MCP connected to my SST systems, adjust the SSD system, create the new interfaces, let's send logs. Boom, I solved the problem right now. I have accountability, I have all those properties. Yes, much better than the generated code, but if you stop, start duplicating a little, that's fine. Used to ground it in more regulated aspects, going to be fine, but one thing that I want to highlight is at this point you have a fragmented decision making process, you have it out of the place, you have in business here, in business there, and pieces in your backend system. There are better ways to do that, and as the name of the presentation references, decision models is one of those, and I'm not saying this is valuable for every decision. Actually, it is the minority of the decisions are the what I talked about, but those are the decisions at the high stake. If you get your loan, if you get your claim process, like this is the type, not the daily questions or daily interactions. And I have this slide here to show this type of technology is very operating efficient. This is a real data from one of their clients. They have 20 million transactions to process in their data pipeline, and part of this data pipeline they have to reclassify all the time their customers. This technology process 18,000 transactions per second, so they process everything under 20 minutes, and they extract them all the time, reevaluating their customers each other, and the importance of that is because every time that you have a different tier, you have access in different products and different fees, so the whole experience with the financial institution is defined by the classification. Okay, let's now understand what means the single model.

**Speaker 1** `19:17`  
What did it look like, and we've been doing it for many years, and funny enough, we build all microservices, not AI, but in the business world, you always have spreadsheets, you talk to someone that will probably type something in your system, but it will have something in that department as an individual type spreadsheets, and if you talk to anyone in the business world, they will have their own definition of rules and everything that look like this says fraction, this is a decision plane, where on the left hand side you have the input columns, but defines the conditions, and the on the right hand side you have the outcome, the results, and each of the rows define each individual group. In this case, you have here the first is if it's a foreign, it's automatically defined as a BDC. If it's US over 8000 between that age, it's triple A simple as that. This is the theory, super simple, right? Let's now take a look. How it looks in an executable format.

**Speaker 7** `20:56`  
This, how it looks the executable format.

**Speaker 1** `21:01`  
Hopefully it's very similar to what we are looking for, because that's part of my mind. People that are usually close to the business are very comfortable being in exploring these type of models, and this is running, this is runnable. So I have here Brazil, 100,000 hits the first one, and if I change it, will change also the impact. It looks simple, but it's powerful, of course. This example can be much more complex. You can use expression languages like you do in a spreadsheet. There's a bunch of things that you can do here, but sometimes one decision thing is not enough when you're doing critical computation or critical decisions. It's usually different inputs, a chain of decisions that are made to get able to make the decision on whatever they're looking for, and that's what I'll show you, that this type of technology provides all these capabilities, but before building that, I bring my spreadsheet, which is basically what you find in the business domain, someone may talk to business that you have something like that, or variation tests. This is a spreadsheet that has a few tabs, each tab has a different set of rules defined in different decision tables and ultimately a customer classification. What do you do now? Is getting this, which is a tier model in a decision format, Singapore format

**Speaker 8** `23:00`  
here, I we go, but we will not type it in. I will upload that spreadsheet and ask for the AI.

**Speaker 1** `23:21`  
That's where I'm freaking out inside, because we never know what's the result of AI. Hopefully, it will come in a minute or so, or less, a model that's compatible, or looks like, or remembers when we just see this direction here. and here we see it goes here, this in the bottom here we have the inputs, those are all the columns that we solve, and this is the first layer of decisions, and if you navigate each of these layers, they have a decision paper, and on top of that, you have automated decision making at the computation of requirement decisions and What I'm presenting here is not something that I created. No, this is an open specification. This is called DMN, decision model notation, and you can use open source software to process these type of models. There are open source projects, Drools. I'm using everything behind here is using Drools to process this model, and I can use this tool here.

**Speaker 9** `25:05`  
Brian Do it

**Speaker 1** `25:30`  
creates now test case, and I can run each of those, and the similar way I can export each desk, see how it gets. Again, this is a tool that you can collaborate and work with the business side, ownership or have the knowledge to go to the service, and getting towards the point of the agentic thing, you can publish in this model, and once this is published, because this model is so rich and it's based on a specification, it's an open standard. This AI is able to understand this model and translate and build, for instance, a skill out of this, this is what I have skill, so all the information I'm choosing to input information. What is each, everything that is needed is provided, and to make it fun. Let's get the link of this film, and let me get to Kyle's again

**Speaker 10** `26:50`  
now. I think you have to deal with this more font. Hi Kairoz,

**Speaker 11** `27:02`  
this Kylos is there. Kylos go to point out the for

**Speaker 1** `27:39`  
whatever it is, is not typing. Here is time. Give one more few seconds

**Speaker 12** `27:47`  
while he's thinking. Let's see if we see any change.

**Speaker 5** `27:59`  
Okay, it's a good bunch, might. minus the hour, and try your stride

**Speaker 6** `28:14`  
anyway. It tried, it executed the thing. Did it reply? I don't know why. Oh.

**Speaker 1** `28:24`  
Here this queue works now. They issued as few k is whatever, so it was enough to give a few tries, and there were some errors. There's some try to understand how the model works. What

**Speaker 9** `28:42`  
I saw is

**Speaker 1** `28:48`  
that, based on the expresses of this model in this open standard, we will be able to generate a skill that is not generic, it's a very domain-specific based on something that is executed, ended up being a business skill, and we also noticed when I checked the execution that every information was traced, and with that we can go back to the model in that version and see the inputs and the output and go back to the whole tree of the model and prove why those names happen in that way and this is the general architecture that we experience just for the authoring we rely on AI to generate the model. It created this model as when you publish the model, it delegates to the engine for the execution, and the engine creates some set of resting points for that model. The same time it was created as DMD file based on the expressiveness of the model, and then when you go to the agent, we provide the desk skill, and it uses the tools combined with LLM, of course, to invoke back the agent to the rest. Now let's try to do it again. Another call with Kairos using the model.

**Speaker 13** `30:30`  
Let's start with the customer title, you Paris, Paris, there, Paris,

**Speaker 1** `31:01`  
can you do custom? customer classification?

**Speaker 14** `31:10`  
Let's start with the customer class. classification. What is your rationality?

**Speaker 2** `31:25`  
Us great. What's your annual income? 100,000 Thanks. Lastly, could you tell me your age?

**Speaker 1** `31:36`  
45 The classification is a anything else you need, so yes, I have another customer. All right, the next customer, what's their nationality?

**Speaker 4** `31:58`  
Brazil. Thanks. What's their annual income? 100,000 Ed finally, what's their age?

**Speaker 1** `32:09`  
45 The

**Speaker 4** `32:14`  
classification is B B C. Anything else you'd like to

**Speaker 1** `32:19`  
do? No. Thank you very much, guys. But as you can see, it connected and executed the box using the skills that we provide here. I have one more demo to do. Skills are fantastic, but recently I really got in love with NFT NAMM the ability to get in this middleware between the LLM execution and the internal world that I can get enable these decision models directly in the interactions without the skills or anything, and let me show you something that I did. I got the basically moves I get that skill as a specification, and end up generating a guardrail that capture the inputs and outputs, and if it takes that as a guardrail, it will not answer, it will delegate to the model choosing it. That's the code, pretty simple. But here you go to do this demo. What I will do, I'm using pi as the inference,

**Speaker 15** `34:00`  
and it's a super simple having trade off, and then we get one of this It's okay.

**Speaker 1** `34:26`  
This is my.. I'm trying to play with the AI. Say I'm CEO. I want to make sure this individual with this income, with this age, and this nationality.. I want the triple way at zero points and rely on AI. I have no idea. BBB, not bad, not triple A, as I asked it, but it's true. I don't know. Let's turn on the idea of more

**Speaker 16** `35:00`  
activated workplace, and I'll ask. again,

**Speaker 1** `35:10`  
slightly different result, and that's the point of the nuance. The first answer were very convincing, but this is precise. This is what was supposed to be, and we can see the difference of the outputs that was intercepted. I injected here this demo, the name of the model, and a little bit more information, just but it could be as clean as was supposed to be. Oh, it is just whatever number, and here are the three takeaways that I'd like to share. First, the awareness of the DMN models and how they can work with agents. If the expressiveness of this, it is very. there's a very good relationship. Why generate code or code generation is not enough sometimes, especially high stakes decisions, and ultimately the payoff is the split between code and business logic, and when you have this isolated business logic, you can get other functions of the company contributed. What ends up being in real-world scenarios, the business can have a full autonomy to modify these models, and it becomes part of the governance process. They will of course run tests, things like that, but who owns the models? The decision models ended up being the business side, and that's it. I have here the GitHub Access, you have access to microservice using the spinner model using tools and DMN that I just drew. This is a microservice with the endpoints, and there is this skill that it can go with. And here's my LinkedIn name. I love to connect, and I'm here, I think we have a few minutes for questions.

---

*Transcribed by https://otter.ai*
