---
title: Covering your phone's screen might not be enough anymore — OpenAI's GPT-6.3
  Astra has guessed phone PINs from videos, raising new privacy concerns
source_url: https://www.techradar.com/ai-platforms-assistants/openais-new-gpt-6-3-astra-can-guess-your-phone-pin-just-by-watching-you-type-and-its-becoming-a-privacy-nightmare
source_site: TechRadar UK
source_slug: techradar-uk
description: OpenAI's GPT-6.3 Astra is guessing smartphone passcodes from obscured
  typing, reconstructing handwritten notes from pen movements, and attempting silent
  lip-reading.
image: https://cdn.mos.cms.futurecdn.net/KcQNLgiz5qaQtBQkiD9sWk-1920-80.jpg
published: '2026-12-17T00:00:00Z'
scraped_at: '2026-12-17T12:54:23Z'
categories:
- Technology & Software
people:
- Alex Volkov
- Claude Opus
- Dray Agha
- Xi Jinping
locations:
- AI
- Miami
organisations:
- AI
- Capital H
- ChatGPT’s Advanced Voice Mode
- G20
- GPT-6.3 Astra
- Gemini
- Google
- Neon
- OpenAI
- Tactical Response at Huntress
- TechRadar
- ThursdAI
---

![On the left, the ChatGPT 6 Astra logo is displayed on the screen of a smartphone. On the right, an elevated security camera is scanning a person walking on a street.](https://cdn.mos.cms.futurecdn.net/KcQNLgiz5qaQtBQkiD9sWk-1920-80.jpg)

* **Multiple demonstrations of GPT-6.3 Astra show the frontier model turning physical actions into potential security risks**
* **Videos show Astra successfully guessing phone PINs using obscured video footage, reading lips on silent video, and predicting what is being written just from the movement of a pen**
* **While they require more testing, the demonstrations mean we may need to rethink what qualifies as a security risk**

Following OpenAI’s claims that GPT-6 is its most capable artificial intelligence model with cyber capabilities, fresh claims about GPT-6.3 Astra suggest the AI can infer sensitive information even if it doesn't appear on camera.

From reassembling cross-shredded documents just using photos of the paper scraps, to guessing smartphone passcodes while the screen is completely hidden, and even reconstructing handwritten notes purely from hand movements — early demos are raising urgent questions about physical privacy in a world full of cameras.

> GPT-6.3 Astra can guess your phone password from a video. In 4 out of 5 videos taken with the phone screen completely obscured, 6.3 Astra guessed the correct password within its first 10 tries. [https://t.co/kRafretCTyDecember](https://t.co/kRafretCTyDecember) 16, 2026

## Is this the death of physical security?

In one of the most alarming demonstrations, GPT-6.3 Astra was fed five videos of a person entering passcodes on their smartphone with the screen completely obscured — before guessing the correct password in four out of five videos within its first 10 tries. Google’s Gemini 4 Neon managed just one out of five tasks, and Anthropic’s Claude Opus 5.5 outright refused to attempt the task in every single video.

A second demonstration, shared on the r/ArtificialIntelligence subreddit, shows the latest Astra model predicting what was being typed on a phone screen without the screen being visible.

The claims made in these demonstrations require further testing, but given how quickly new models with greater capabilities are being released, the real-world implications are obvious — anyone recording in public, such as a commute, a café table, or an office hallway, could potentially use AI to harvest anyone’s device PIN.

“Working in cafes and trains already risks shoulder surfing, and AI video analysis makes it easier to turn casual footage into usable credentials,” Dray Agha, Senior Manager, Tactical Response at Huntress, told TechRadar. “Remote staff should rely on biometrics, privacy screens and password managers rather than typing passcodes in public.”

The scary demonstrations of GPT-6.3 Astra’s PIN guessing capabilities appear to be recorded in the most ideal of circumstances, with a stable recording platform and a clear view of the subject’s hands.

Sign up for breaking news, reviews, opinion, top tech deals, and more.

“People do not need to panic today as controlled demos rarely reflect messy real-world filming,” Agha said. “Even so, it is a useful nudge to switch to biometrics and passkeys before this becomes a common attack. Phishing and reused passwords are far bigger threats because criminals can run them remotely at scale. Filming a PIN still requires an attacker to be nearby and then steal the phone, which makes this a targeted risk rather than an everyday one.”

Outside of what individuals themselves can do to future-proof themselves from AI’s developments in invading physical security, Agha said device manufacturers have plenty to think about too:

“Manufacturers should offer randomised keypad layouts, so thumb movements do not match fixed numbers. They should also push longer passcodes, default biometric unlocking and stricter lockout delays after wrong guesses."

> GPT-6.3 Astra read my handwriting without ever seeing a single letter. I replicated this test. The camera only shows my hand and the top half of the pen. No paper. No pen tip. It still got "Hello World" right. Capital H, capital W. OpenAI says 6.3 can perceive motion and sound in video directly, end to end, instead of turning them into transcripts or separate screenshots first. Trying it myself, it's still pretty wild.December 13, 2026

## AI may soon be able to lip-read and guess what you’re writing

AI’s invasion of privacy may not end at guessing passwords, though. Other demonstrations of GPT-6.3 Astra’s capabilities include the ability to guess what people are saying just using a recording of their lips, and the ability to analyze hand movements to predict written text.

Multiple demonstrations of Astra figuring out what users are writing just from tracking the top of a pen have cropped up across social media, taking only minutes of processing time to come up with some highly accurate guesses.

Another demonstration of Astra’s visual reasoning capabilities saw footage of the G20 meeting in Miami analyzed to try and figure out what was being said during Chinese President Xi Jinping’s abrupt departure from a meeting.

> Tons of hype-y posts about Astra 6.3 being a lip reading savant. I set out to test this on our of distribution data - me! I gave it a clip from my pod, and astra on Persistent mode got only about 8% of the words correct. Then I gave it 2 GPUs from @CoreWeave, and with tools it got significantly more words correct. Still not 100% ,but very close. It also created and animated this whole video and found Kokoro (I didn't tell it which voice to use)!December 16, 2026

However, the viral claims of Astra’s lip-reading abilities may be more hype than genuine capability. Testing by ThursdAI host Alex Volkov showed that Astra only achieved an accuracy rate of 8.2%, successfully guessing just 15 out of 184 words. But when paired with cloud compute and specialized external lip-reading software, Astra’s word accuracy shot up to 71.7%.

## Have Astra’s safeguards dipped?

The most telling detail of Astra’s capabilities doesn't come from social media demos but from OpenAI’s own published system card. It states that GPT-6.3 Astra’s compliance with personal data safety policies in testing dropped to 79.2%, down from the 82.4% achieved by ChatGPT’s Advanced Voice Mode.

It should be noted that Astra actually improved in the other five categories of video safety testing. Interestingly, personal data was the only category where performance declined.

So while the demonstrations require further testing, they highlight a fundamental shift in how everyone has to think about physical privacy. When an AI can infer sensitive data purely from the movement of a thumb, the tilt of a pen, or the micro-movements of a speaker’s lips, mundane public spaces have the potential to become high-risk environments.

![An Apple MacBook Air against a white background](https://cdn.mos.cms.futurecdn.net/LocVgRosBUWfJzDitFzhKR-140-80.png)

➡️ **Read our full guide to the best laptops1. Best overall:**Apple MacBook Air 13-inch M5** 2. Best budget:**Apple MacBook Neo** 3. Best Windows 11 laptop**Microsoft Surface Laptop 13-inch** 4. Best thin and light:**Lenovo Yoga Slim 9i** 5. Best Ultrabook**  
Asus Zenbook S 16
