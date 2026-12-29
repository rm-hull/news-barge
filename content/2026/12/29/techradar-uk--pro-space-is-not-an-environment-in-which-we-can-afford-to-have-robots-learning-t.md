---
title: '''Space is not an environment in which we can afford to have robots learning
  through trial and error'': Saturn Dynamics CEO tells us why Europe will win the
  space race with robots, not rockets'
source_url: https://www.techradar.com/pro/space-is-not-an-environment-in-which-we-can-afford-to-have-robots-learning-through-trial-and-error-saturn-dynamics-ceo-tells-us-why-europe-will-win-the-space-race-with-robots-not-rockets
source_site: TechRadar UK
source_slug: techradar-uk
description: Next-gen robots have a crucial role to play in the future of space
image: https://cdn.mos.cms.futurecdn.net/CkqZWy9px2m8DL2kLPAZMT-1920-80.jpg
published: '2026-12-29T00:00:00Z'
scraped_at: '2026-12-29T17:13:55Z'
categories:
- Technology & Software
- Science
people:
- Elisa Seghetti
locations:
- China
- Europe
- Russia
- US
- USA
organisations:
- AI
- Arc
- European Union-led ESA
- Google
- Saturn Dynamics
- SpaceX
- TechRadar Pro
---

![spacecraft in orbit around earth](https://cdn.mos.cms.futurecdn.net/CkqZWy9px2m8DL2kLPAZMT-1920-80.jpg)

The race for space has longer been dominated by superpowers, with the USA, Russia and China taking the lead.

However the European Union-led ESA could soon change all of that, with ambitious plans to accelerate development of space technology. But (among other things) doing so will require autonomous robots that can build, maintain and operate that infrastructure without human intervention.

I spoke to Elisa Seghetti, co-founder and CEO of Saturn Dynamics, to find out more.

* **ESA recently announced plans to accelerate the development of autonomous robotic capabilities in space. Beyond space exploration, what role could autonomous robotics play in the industrialisation of space?**

Two of the most important roles for autonomous robotics in space will be the autonomous construction of critical infrastructure and the maintenance and repair of spacecraft.

Much of the world's ambitions in space are currently focused on getting there. But having the ability to put sophisticated infrastructure into orbit and having the capabilities to sustain a space economy are two very different things.

As space becomes increasingly commercialised, we risk investing billions in infrastructure that we have very limited means of maintaining once it is in orbit. Autonomous robotics could significantly extend the operational lifespan of these assets, reduce the need for costly replacement missions, and fundamentally change the economics of operating in space.

Our ability to develop these robotic capabilities needs to keep pace with our ambitions for space. Otherwise, we risk creating an economy that we have the technology to build but not the technology to sustain.

Sign up to the TechRadar Pro newsletter to get all the top news, opinion, features and guidance your business needs to succeed!

* **As the US and China continue to compete for dominance in space, where could Europe establish a competitive advantage, and how well positioned is it to become a leader in space robotics?**

Europe’s industrial heritage puts it in a strong position to compete in the physical AI race. While the US and China took the lead in the first wave of AI, largely confined to our screens, the emergence of physical AI presents an opportunity for Europe to build on its established manufacturing and engineering strengths.

Europe’s automotive, aerospace and advanced manufacturing industries have spent decades developing complex machinery and integrating robotics into production processes. This gives European physical AI companies access to both highly specialised engineering expertise and established production environments in which to train, test and deploy the next generation of robotic systems.

The US and China may be leading the space race in terms of launch capabilities, but Europe does not necessarily need to compete with them on the same terms. With every satellite or data centre launched into space comes a need for the technology to operate and maintain that infrastructure. Europe’s industrial expertise puts it in a strong position to lead in the development of that technology, regardless of who puts the infrastructure into orbit.

* **With companies like Google and SpaceX pursuing plans for orbital data centres, but in-orbit servicing capabilities still in their infancy, are we adequately preparing for how this infrastructure will be maintained? What would it take for robots to carry out complex repairs and upgrades in orbit?**

Robots will need to operate with a much greater degree of autonomy in space, where the scope for human intervention is limited. This means being able to operate in unfamiliar environments, adapt to unexpected situations and carry out complex maintenance and repair tasks independently.

In November, SpaceX received conditional regulatory approval to deploy up to one million satellites for orbital computing. Even if only a fraction of these ambitions materialise, we cannot realistically expect a human workforce to maintain infrastructure on that scale.

We need to train robots to anticipate the physical consequences of their actions, understand how their surroundings might respond and adapt their behaviour accordingly. This is particularly important in space, where the consequences of making a mistake can be far greater than on a factory floor. In both environments, a robot applying too much force when handling a component could damage a piece of equipment worth millions. However, in space, broken components do not simply fall to the floor. Fragments could become orbital debris, potentially triggering a cascade of damage across other valuable infrastructure.

Space is not an environment in which we can afford to have robots learning through trial and error.

* **How can we train robots to operate in unstructured environments where real-world training data is significantly less accessible? How do emerging approaches such as world models compare with existing methods like egocentric data collection and teleoperation?**

One of the biggest bottlenecks facing physical AI today is the scale and diversity of available training data.

Much of robotics training currently relies on visual simulations, egocentric data or teleoperation. These approaches are expensive and time-consuming to scale, and observation has its limitations. A robot can learn to recognise an object or attempt to mimic an action without necessarily understanding what will happen if it pushes it, picks it up or drops it.

Space adds another layer of complexity: training data is far less accessible, and data collected on Earth cannot simply be transferred to an environment with vastly different physical dynamics.

This is one of the reasons we decided to focus on physics-based world models at Saturn Dynamics. By allowing robots to explore different actions and their predicted physical consequences in simulated environments, world models can complement existing data collection methods and help address the scarcity of real-world training data. Making these simulations computationally efficient is key to generating diverse learning experiences at scale. This approach will be particularly valuable for space robotics, where collecting physical data and reproducing different scenarios is significantly more challenging.

* **There are a growing number of AI models capable of generating realistic virtual environments. What distinguishes a world model capable of effectively training robots to interact with the physical world?**

World models and simulations can serve very different purposes. The requirements of a model designed to generate video are fundamentally different from those of a model designed to simulate robotic interactions. A simulation can look incredibly realistic without accurately replicating how the physical world behaves.

For robotics, these models therefore need to be designed specifically for that purpose. Action conditioning, physical consistency, inference speed, and computational efficiency are essential.

For example, when a robot interacts with an object, the consequences of that interaction need to remain consistent over subsequent steps. If a simulation inaccurately predicts the outcome of one action, subsequent actions may be based on an inaccurate representation of the environment. This matters when developers use simulations to explore actions, evaluate behaviour or train controllers.

With Arc, we model how an environment changes in response to an action. Rather than working directly with pixels, Arc operates in a latent space – a compressed representation of the environment designed to preserve the relevant physical dynamics while significantly reducing computational requirements.

This is particularly important for reinforcement learning, where the ability to simulate a large number of interactions quickly and efficiently is fundamental. The less compute each simulation requires, the more experience a robot can acquire within a given computational budget.

* **How far away are we from seeing autonomous robots independently construct, operate and maintain complex infrastructure in orbit?**

We would expect robots to take on increasingly complex maintenance tasks over the coming years. However, moving from carefully planned robotic operations to robots capable of independently responding to unfamiliar situations will require advances in how we train and test these systems.

We don't expect progress to be linear. The first generation of autonomous robots deployed in space will help generate the training data needed to develop the next. As these robots become more capable, they will encounter an increasingly diverse range of physical scenarios, generating even more valuable data. Over time, this feedback loop could significantly shorten development cycles and accelerate the transition towards fully autonomous operations in space.
