# How I Got Into Counter-Drone Research

My interest in counter-drone research started with a fictional video. It showed how a small group using off-the-shelf drones could disrupt a much larger, better-equipped organization. I knew it was fiction, but what drew me in was the asymmetry. A small group with inexpensive drones could disrupt a much larger, better-equipped team. And even if the team stopped the drones, it could spend far more responding than the other side spent creating the problem. I've always been interested in that kind of imbalance. Here, it made me ask what a response would have to look like for a local agency to afford to use it more than once.

Then I came across [a case an FBI official described in 2018](https://www.c-uas.systems/incidents/fbi-hostage-operation-drone-swarm-2018). During a hostage operation, small drones were used to monitor and interfere with agents. What got my attention was that a team with substantial resources didn't have an obvious tool suited to the problem. The public account doesn't say the agents considered firing at the drones or how the disruption ended. But even if firing had been an option, I don't think shooting into the air without knowing where the rounds might land would have been a responsible response. The agents already had a difficult job. They needed a way to handle the drones without creating another hazard for the people they were there to protect.

That brought me back to [my work as a nuisance wildlife control operator](../design-and-prototyping/PUB-0016-wildlife-control-tool.md). I'd seen how a tool that could handle a problem in one setting could be a poor fit inside an occupied home. As part of that work, I'd researched the distinction between conventional firearms that use a powder charge and equipment powered by compressed air or gas. I'd mostly associated air-powered equipment with low power, so I was surprised to come across examples marketed for big-game hunting. That changed how I thought about the category. How something is powered tells you one thing. What it can do, what risks it creates, and whether you're allowed to use it in a particular setting are separate questions. I brought that same way of thinking to the drone research.

## From company profiles to a public catalog

I started with a basic website listing companies that offered counter-drone products, including Anduril. I also posted short company profiles on LinkedIn. I wrote about who founded the companies, what they built, and what problems they were trying to solve. I tagged the companies so they could see what I'd written. It was a way to learn the industry in public.

That led to a collaboration I hadn't expected. DroneSec, a drone security training company that started in Melbourne, saw what I was doing and reached out. They offered me access to their course at no charge in exchange for feedback as I went through it. I told them which explanations made sense, where I got stuck, and what could be clearer. That's how I got access to the training and went on to earn the Drone Security Operations Certificate.

A company list only told me what vendors were offering. I started adding documented incidents so I could put those offerings side by side with what responders had actually faced. Then I added the legal side. A system built for military use overseas wasn't necessarily something a police department or an FBI team could use in a domestic incident. I wasn't looking for another battlefield system. I wanted to understand what options made sense for a smaller incident here at home.

Australia's offshore security rules helped me see the distinction. An operator can be responsible for securing a facility without having authority to use every countermeasure sold for that purpose. I saw a version of that problem in the United States. When I began the research, local police didn't have general federal authority to disable drones. Federal law has since opened a limited path for eligible, trained and certified officers. The question I started with still matters: who can actually use the equipment, and under what conditions?

I couldn't find one place that put the companies, incidents, solutions, and rules together. So I built it. What started as a way for me to learn the industry became C-UAS Systems, a public catalog for anyone trying to make sense of it.

## What would make a response practical?

The catalog and my own concept were two parallel lines of research. The incidents showed me what responders were facing. The company research showed me what they might have available and how specialized equipment made its way into their hands.

I didn't think conventional firearms fit the situations I was studying. Radio jamming raised a different question about authority to interfere with communications. I looked at net-based capture because I could explore a concept that didn't depend on jamming. That didn't tell me who could lawfully use it. It gave me one less question to work through while I studied the idea.

OpenWorks Engineering's SkyWall100 showed me that net capture was already on the market. It also made me ask whether a local police department could justify buying and maintaining specialized equipment for an incident it might rarely encounter.

The turning point in my own research came from somewhere less obvious: T-shirt launchers. They clarified two distinct design requirements for me: **variable delivery** and **variable payload**. Variable delivery meant being able to adjust the force. Variable payload meant being able to change what was delivered. Treating those as separate decisions changed what I thought I'd have to build from scratch. It also changed the question: what had existing manufacturers already solved, and what would still need to be developed?

I'd seen the same cost problem at a very different scale. A U.S. Army general described an ally using a Patriot missile to bring down a quadcopter he valued at about two hundred dollars. The missile did its job. If lives are at stake, the expenditure may be justified. But if you have to respond that way repeatedly, the economics are upside down. You can win the interception and still be on the losing side of the cost equation.

## Where I landed

I briefly considered manufacturing something myself. The resources it would take made that unrealistic. As I researched the companies, I found a small group of manufacturers that already supplied custom equipment to law enforcement. If the concept ever moved beyond research, working with an established manufacturer made more sense to me than trying to build that capability myself.

By the end, I no longer thought the concept would require building an entire system from scratch. Existing commercial equipment appeared to cover part of what I needed, which narrowed the amount of custom development I'd have to take on. I hadn't found anyone offering the same solution, and I thought it was technically plausible with the right resources and backing. I didn't pursue a partnership, build or test a prototype, or establish whether agencies would buy it. I'm keeping the implementation details private because the research still has value, even though it never went to market.

I heard industry professionals talk in terms of being "left of the incident," meaning preparing and acting before something happens instead of reacting after. That stuck with me. People were already working through these tradeoffs years before a major incident might force them into public view. They didn't want the first serious conversation about cost, authority, or bystander risk to happen while someone was already trying to respond.

That's why I built the catalog. My own concept stayed at the research stage, but the questions that led me to it are useful to anyone looking at this field: What actually happened? What options were available? And could the people expected to respond afford and lawfully use them without creating another problem?

[Companion article: Developing a Counter-UAS Research Catalog](../research/PUB-0113-developing-a-counter-uas-research-catalog.md)
